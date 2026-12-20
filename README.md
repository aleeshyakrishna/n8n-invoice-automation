# Invoice Extraction & Approval Automation

**n8n + Google Gemini**: supplier invoice PDFs become validated, structured data, approved by a person and logged, without manual data entry.

Finance teams often type supplier invoice details into spreadsheets by hand. It is slow, error-prone, and duplicate invoices slip through. These n8n workflows read the invoice with an LLM, check it against UAE invoice rules, flag duplicates, and ask a person to approve or reject before anything is saved.

> All invoices in [`sample-invoices/`](sample-invoices) are fictional test data.

## How it works

```mermaid
flowchart LR
    A[Invoice PDF<br/>upload form or Gmail] --> B[Extract text<br/>from PDF]
    B --> C[Gemini: structured<br/>JSON extraction]
    C --> D[Validate<br/>TRN, VAT, totals]
    D --> E[Duplicate check<br/>invoice log]
    E --> F{Human review<br/>approve / reject}
    F -->|Approved| G[(Invoice log<br/>data table + Google Sheets)]
    F -->|Rejected| G
    G --> H[Weekly AI summary]
    X[Any failed run] --> Y[(Error log)]
```

## Screenshots

**Gmail workflow (v2)**: from the incoming invoice email to the approved / rejected log.

![Invoice Automation – Gmail workflow in n8n](docs/images/01-gmail-workflow.png)

**Approval email**: the reviewer approves or declines with one click (human in the loop).

![Approval email with Approve and Decline buttons](docs/images/02-approval-email.png)

**Invoice log**: every decision is saved to Google Sheets (and an n8n data table).

![Invoice Log in Google Sheets](docs/images/03-invoice-log.png)

## Workflows

| File | Workflow | What it does |
|---|---|---|
| [`01-invoice-extraction-approval.json`](workflows/01-invoice-extraction-approval.json) | Invoice Extraction & Approval | Upload form → PDF text → Gemini extraction (structured output parser) → validation → duplicate check → review form → saved as approved or rejected. 14 nodes. |
| [`02-invoice-automation-gmail.json`](workflows/02-invoice-automation-gmail.json) | Invoice Automation – Gmail | Watches Gmail for unread emails with an invoice PDF, runs the same extraction and checks, sends an approve / reject email, logs the result to an n8n data table and Google Sheets, and marks the email as read. 16 nodes. |
| [`03-error-handler.json`](workflows/03-error-handler.json) | Error handler | Error trigger for the other workflows: logs the workflow, failed node, error message, time and execution link. |
| [`04-weekly-summary.json`](workflows/04-weekly-summary.json) | Weekly Summary | Scheduled: counts the week's approved, rejected and flagged invoices and failed runs, totals by supplier, and has Gemini write a 3-line summary for the finance team. |

## What gets checked

The extraction prompt asks Gemini for exactly these fields, returning `null` when a field is missing instead of guessing:

`supplier_name`, `supplier_trn`, `invoice_number`, `invoice_date` (YYYY-MM-DD), `currency`, `subtotal`, `vat_amount`, `total`

Each invoice is then flagged when:

- the supplier **TRN** (UAE tax registration number) is missing
- there is **no VAT** on the invoice
- **subtotal + VAT ≠ total** (more than 0.05 apart)
- the **invoice number** is missing
- the invoice number is **already in the log** (duplicate)

Flagged invoices are shown to the reviewer with the list of issues; nothing is saved until a person approves or rejects it.

## Sample invoices

| File | Expected result |
|---|---|
| `01_bluewave_INV-1001.pdf` | Clean, passes all checks |
| `02_falcon_INV-2087.pdf` | Clean, passes all checks |
| `03_desertbloom_SR-554.pdf` | Clean, passes all checks |
| `04_sunrise_missing_TRN_and_VAT.pdf` | Flagged: missing TRN, no VAT |
| `05_bluewave_DUPLICATE_INV-1001.pdf` | Flagged: duplicate of INV-1001 (once 01 has been logged) |

## Run it locally

You need Docker Desktop and a free Gemini API key from [Google AI Studio](https://aistudio.google.com).

1. Start n8n (the sample invoices are mounted read-only at `/files/sample-invoices`):
   ```bash
   docker compose up -d
   ```
2. Open http://localhost:5678 and create your local owner account.
3. Add a **Google Gemini (PaLM) API** credential with your key.
4. Create two **Data tables** in n8n:
   - `invoices`: `invoice_number`, `supplier_name`, `supplier_trn`, `invoice_date`, `vat_amount`, `total`, `status`, `issues`, `comment`
   - `workflow_errors`: `workflow`, `node`, `message`, `execution_url`, `time`
5. Import the files in [`workflows/`](workflows) (**Workflows → Import from file**). In each data table, Gemini and Google node, pick your own table or credential.
6. In workflow settings, set **Error workflow** to *Invoice – Error handler*.
7. Run workflow 01, open its form URL and upload the sample invoices one by one.

For the Gmail version (02), also add Gmail and Google Sheets credentials, replace `YOUR_GOOGLE_SHEET_ID` with your own sheet, and change the approver address (`finance-approver@example.com`).

## Built with

n8n (form trigger, Gmail trigger, schedule and error triggers, data tables, send-and-wait approval) · Google Gemini via the LangChain LLM chain with a structured output parser · JavaScript Code nodes · Google Sheets · Docker
