# AP Invoice Extraction

**Status:** Make.com build guide ready (untested live). N8N workflow JSON drafted (untested live —
no local N8N instance running while this was built). Zapier mapping documented below, not built
(free tier doesn't support a workflow this size).

Built platform-agnostic on purpose — a property manager's existing automation tool (N8N, Make,
Zapier, whatever they already run) is the deployment target, not a tool imposed on them.

## What it does

A property manager (or their staff) uploads a vendor invoice (PDF or photo). The workflow:

1. Extracts structured data from it using AI (vendor name, invoice number, date, total amount,
   line items) — no manual data entry.
2. Matches the vendor against a known-vendors list.
3. Flags anything that needs a human to look at it before approval — never auto-approves, never
   pays anything. This is a triage/data-entry automation, not a payment automation.
4. Logs the result to a spreadsheet (Google Sheets) the PM's team already knows how to read.

## The logic (platform-agnostic — this is the actual spec)

### Step 1: Extraction (AI call)

Send the uploaded file + this prompt to an AI model that supports file input and structured JSON
output (Gemini and Claude both do this):

> "You are extracting structured data from a vendor invoice for a property management company.
> Read the attached invoice and return ONLY the fields defined in the schema. If a field is not
> present on the invoice, use null. Do not guess values that are not actually printed on the
> invoice."

Required output schema:

```json
{
  "vendor_name": "string",
  "invoice_number": "string | null",
  "invoice_date": "string (ISO 8601) | null",
  "total_amount": "number",
  "line_items": [{ "description": "string", "amount": "number" }]
}
```

### Step 2: Vendor lookup

Look up `vendor_name` (case-insensitive) against a "Vendors" list with columns `Name`, `Email`,
`TypicalAmount` (optional — a vendor's usual invoice amount, for the range check below). No match
found is an expected, common outcome — not an error.

### Step 3: Flag rules (deterministic, no AI)

- `UNKNOWN_VENDOR` — no vendor match found
- `MISSING_OR_INVALID_AMOUNT` — `total_amount` is null, zero, or negative
- `MISSING_INVOICE_NUMBER` — `invoice_number` is null
- `NO_LINE_ITEMS` — `line_items` is empty
- `AMOUNT_OUTSIDE_TYPICAL_RANGE` — vendor matched, has a `TypicalAmount`, and `total_amount` is
  more than 3x that

`status` = `needs_review` if any flags are present, else `ready_for_approval`. Neither status
triggers a payment or any write to a PM system — this only produces a record for a human to act
on.

### Step 4: Log the result

Append one row per invoice to an "Invoices" sheet/table: date processed, vendor (as printed),
vendor matched (bool), invoice number, invoice date, total amount, line items (as text/JSON),
flags (comma-separated), status.

## Setup data needed (any platform)

A "Vendors" sheet/table with at minimum `Name` and `Email` columns (add `TypicalAmount` to enable
the range-check flag). This is the only client-specific setup data required — everything else is
the workflow logic itself.

## Platform support

| Platform | Status                          | Notes                                                                                                                                                  |
| -------- | ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Make.com | Build guide ready               | `make/BUILD_GUIDE.md` — free tier supports this workflow's step count                                                                                  |
| N8N      | Workflow JSON drafted, untested | `n8n/ap-invoice-extraction.json` — import and verify once a live instance is available; best fit for a client already running N8N, or once self-hosted |
| Zapier   | Mapped, not built               | See below — free tier doesn't support a 7-step Zap; would need a paid plan (~$20-70/mo depending on volume)                                            |

### Zapier mapping (for reference — build this only if a specific client already pays for Zapier)

1. Trigger: "New File in Folder" (Google Drive/Dropbox) or a Zapier Interface form upload
2. Action: "Custom Request" (Webhooks by Zapier) → Gemini's `generateContent` endpoint, same body
   as the spec above
3. Action: "Formatter by Zapier" or "Code by Zapier" (JS) → parse the JSON response
4. Action: "Lookup Row" (Google Sheets) → vendor match
5. Action: "Code by Zapier" (JS) → flag logic (same rules as above)
6. Action: "Create Spreadsheet Row" (Google Sheets) → log result

Zapier's free tier caps at single-step Zaps for most account types — this needs the Professional
tier or above to run all 6 steps in one Zap.
