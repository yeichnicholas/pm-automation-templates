# Make.com Build Guide — AP Invoice Extraction

Follow this in order inside a new Make scenario. Each numbered step is one module. Make numbers
modules automatically as you add them (`1.`, `2.`, ...) — those numbers are how later modules
reference earlier ones (`{{1.fieldName}}`). Exact field/button labels may drift slightly as Make
updates their UI; the module choice and data flow below is what matters.

**Free tier fit:** 7 modules, 1 operation per module per run = 7 operations/invoice. Free tier is
1,000 ops/month → ~140 invoices/month before hitting the ceiling. Fine for a demo and for most
small property managers' actual volume.

## Setup before building

1. A Google Drive folder named something like `Invoices - Incoming` — this is where invoices get
   dropped (by the PM, or by a future email-forwarding rule).
2. A Google Sheet with two tabs:
   - **Vendors**: columns `Name`, `Email`, `TypicalAmount` (TypicalAmount optional, leave blank if
     unknown)
   - **Invoices**: columns `Date`, `Vendor (as printed)`, `Vendor Matched`, `Invoice Number`,
     `Invoice Date`, `Total Amount`, `Line Items`, `Flags`, `Status`
3. A Gemini API key (free tier at [aistudio.google.com](https://aistudio.google.com) — separate
   from the Perplexity situation, Google's Gemini API has a real free tier with generous limits).

## Module 1 — Trigger: Google Drive → Watch Files in a Folder

- App: Google Drive
- Module: **Watch Files in a Folder**
- Folder: the `Invoices - Incoming` folder from setup
- Connect your Google account when prompted

## Module 2 — Google Drive → Download a File

- App: Google Drive
- Module: **Download a File**
- File ID: map from Module 1's output (`{{1.id}}`)
- This gives you the file's raw content, which Make represents internally as a file/binary bundle
  usable by the HTTP module next.

## Module 3 — HTTP → Make a Request

- App: HTTP
- Module: **Make a Request**
- URL: `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent`
- Method: `POST`
- Headers:
  - `Content-Type`: `application/json`
  - `x-goog-api-key`: your Gemini API key (paste directly, or store as a Make connection/keychain
    value if you want it reusable across scenarios)
- Body type: Raw / JSON
- Body (paste this, keeping the `{{2.data}}` reference to Module 2's downloaded file content —
  Make's file bundles expose base64-encodable content; use the `toBase64()` function around the
  file reference if the raw body editor doesn't base64-encode automatically):

```
{
  "contents": [{
    "parts": [
      { "text": "You are extracting structured data from a vendor invoice for a property management company. Read the attached invoice and return ONLY the fields defined in the schema. If a field is not present on the invoice, use null. Do not guess values that are not actually printed on the invoice." },
      { "inline_data": { "mime_type": "{{2.mimeType}}", "data": "{{toBase64(2.data)}}" } }
    ]
  }],
  "generationConfig": {
    "responseMimeType": "application/json",
    "responseSchema": {
      "type": "OBJECT",
      "properties": {
        "vendor_name": { "type": "STRING" },
        "invoice_number": { "type": "STRING", "nullable": true },
        "invoice_date": { "type": "STRING", "nullable": true },
        "total_amount": { "type": "NUMBER" },
        "line_items": {
          "type": "ARRAY",
          "items": {
            "type": "OBJECT",
            "properties": { "description": { "type": "STRING" }, "amount": { "type": "NUMBER" } },
            "required": ["description", "amount"]
          }
        }
      },
      "required": ["vendor_name", "total_amount", "line_items"]
    }
  }
}
```

## Module 4 — Tools → Parse JSON

- App: Tools (a.k.a. Flow Control / built-in tools)
- Module: **Parse JSON**
- JSON string: map from Module 3's response text field — this is nested inside Gemini's response
  shape, roughly `{{3.data.candidates[].content.parts[].text}}` (Module 3's exact field path
  depends on how Make parsed the HTTP response; open Module 3's output bundle after a test run and
  copy the actual field reference for `candidates[0].content.parts[0].text`)
- This module produces the real fields (`vendor_name`, `invoice_number`, etc.) as usable bundle
  data for everything downstream.

## Module 5 — Google Sheets → Search Rows

- App: Google Sheets
- Module: **Search Rows**
- Spreadsheet: your invoice-tracking sheet
- Sheet: `Vendors`
- Filter: `Name` equals `{{4.vendor_name}}` (case-insensitive — Make's default text comparison is
  case-insensitive for `equals`)
- Max results: 1
- This can return zero rows — that's expected, not an error. Don't add error handling here; a
  missing vendor is exactly what Module 6 is supposed to catch and flag.

## Module 6 — Tools → Set Multiple Variables

- App: Tools
- Module: **Set Multiple Variables**
- Set these variables using Make's formula functions (all reference Module 4's extraction and
  Module 5's lookup result):
  - `vendor_matched` = `{{if(length(5.Name) > 0; true; false)}}`
  - `flag_unknown_vendor` = `{{if(vendor_matched = false; "UNKNOWN_VENDOR"; "")}}`
  - `flag_missing_amount` = `{{if(or(empty(4.total_amount); 4.total_amount <= 0); "MISSING_OR_INVALID_AMOUNT"; "")}}`
  - `flag_missing_invoice_number` = `{{if(empty(4.invoice_number); "MISSING_INVOICE_NUMBER"; "")}}`
  - `flag_no_line_items` = `{{if(length(4.line_items) = 0; "NO_LINE_ITEMS"; "")}}`
  - `flag_amount_range` = `{{if(and(vendor_matched = true; not(empty(5.TypicalAmount)); 4.total_amount > 5.TypicalAmount * 3); "AMOUNT_OUTSIDE_TYPICAL_RANGE"; "")}}`
  - `all_flags` = `{{trim(replace(flag_unknown_vendor + " " + flag_missing_amount + " " + flag_missing_invoice_number + " " + flag_no_line_items + " " + flag_amount_range; "  "; " "))}}`
    (joins the non-empty flags with a space; if Make's formula bar rejects the nested `replace`,
    simplify by just concatenating with commas and accepting occasional blank entries — cosmetic
    only)
  - `status` = `{{if(length(all_flags) > 0; "needs_review"; "ready_for_approval")}}`

## Module 7 — Google Sheets → Add a Row

- App: Google Sheets
- Module: **Add a Row**
- Spreadsheet: same sheet as Module 5
- Sheet: `Invoices`
- Map columns:
  - `Date` → `{{now}}`
  - `Vendor (as printed)` → `{{4.vendor_name}}`
  - `Vendor Matched` → `{{6.vendor_matched}}`
  - `Invoice Number` → `{{4.invoice_number}}`
  - `Invoice Date` → `{{4.invoice_date}}`
  - `Total Amount` → `{{4.total_amount}}`
  - `Line Items` → `{{4.line_items}}` (Make will stringify the array automatically when writing to
    a text cell)
  - `Flags` → `{{6.all_flags}}`
  - `Status` → `{{6.status}}`

## Testing

1. Save the scenario, turn it on (or use "Run once" for manual testing).
2. Drop a sample invoice PDF/image into the `Invoices - Incoming` Drive folder.
3. Run once (or wait for the scheduled poll interval) and check the `Invoices` sheet for a new
   row.
4. If Module 3 or 4 errors, open that module's execution bundle and check the actual response
   shape against the field paths above — Gemini's response nesting is consistent, but Make's exact
   auto-generated field names for a raw HTTP JSON response can vary slightly by how you configured
   Module 3's "Parse response" setting.

## Known untested risk

This guide was written without a live Make account to test against. The overall module sequence
and Gemini API request shape are solid (verified against Gemini's documented API), but exact Make
field-path syntax (especially Module 3→4's nested JSON path, and Module 6's formula syntax) may
need small adjustments once you're actually building it. Budget 20-30 minutes for first-build
troubleshooting, not a straight copy-paste.
