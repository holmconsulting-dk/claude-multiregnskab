---
name: multiregnskab
description: Work with multiregnskab.dk accounting — list companies, manage customers, create invoices, check bank balances, and work with products. Use when the user asks about their accounts, invoices, customers, or financial data in multiregnskab.
user-invocable: true
allowed-tools:
  - Bash(mr *)
  - Write(/tmp/*)
argument-hint: [task description]
---

You have access to the `mr` CLI tool for the multiregnskab.dk accounting system.

## CLI structure

`mr` is organised into areas (e.g. `bank`, `invoices`, `products`), each grouping related subcommands. Every area and every subcommand supports an `info` subcommand that describes what it does and what options are available:

```
mr invoices info               # describes the invoices area and lists its subcommands
mr invoices create info        # describes the create subcommand and its options
```

When you are unsure about available options or correct usage for any area or subcommand, run the relevant `info` command rather than guessing.

## Authentication

- `mr user login` — prompts for username and password, stores token locally
- `mr user show` — show current logged-in user
- `mr user logout`

`mr user login` is interactive and **cannot be run by Claude** — it requires the user to type their password directly in the terminal. If a command fails with an auth error:
1. Run `find ~/.claude/plugins/cache -name "mr" -type f 2>/dev/null | head -1` via Bash to get the full path to the binary
2. Tell the user to open a new terminal window and run `<full-path> user login` with the actual path substituted — never just say `mr user login` as `mr` is not in PATH outside a Claude session
3. Tell the user to return to this session once logged in

## Companies

Most commands require a company ID (the `--company` flag). Always start by listing companies if the user hasn't specified one:

```
mr companies list
```

Use the company ID (not CVR) for subsequent commands.

## Customers

```
mr customers list --company <xid>
mr customers list --company <xid> "search term"
```

```
mr customers create \
  --company <xid> \
  --name "Hans Andersen" \
  --currency DKK \
  --address1 "Markvejen 20" \
  --zip "8000" \
  --city "Aarhus" \
  --country DK \
  --lang DA \
  --private
```

Required: `--name`, `--currency`, `--address1`, `--zip`, `--city`, `--country`, `--lang`.

Key notes:
- Default is business customer. Add `--private` for private persons — omitting it silently creates a business customer instead
- `--lang`: `DA` or `EN`
- `--payment-terms` (optional): `RUNNING_MONTH` | `NET` | `NET_CASH` | `ALREADY_PAID` — when provided, use `--payment-days <n>` to set the actual number of days
- For business customers, add `--cvr <number>` with the CVR number
- Electronic invoicing requires all three together: `--einvoice`, `--einvoice-type`, and `--einvoice-address`

## Invoices

Creating an invoice requires knowing the company ID, customer ID, and product type ID upfront. Gather these first before constructing the lines file.

```
# 1. Find company ID (if not known)
mr companies list

# 2. Find or create the customer
mr customers list --company <xid>
mr customers list --company <xid> "search name"

# 3. Find product type ID (required for every invoice line)
mr products product-types --company <xid>

# 3b. Find unit of measure and price (optional, for reference)
mr products list --company <xid>

# 4. Find unit of measure codes (if using quantity/price columns)
mr invoices units-of-measure --lang DA

# 5. Write the lines file, then create the invoice
mr invoices create \
  --company <xid> \
  --customer <xid> \
  --date 2026-05-07 \
  --title "Invoice title" \
  --lines /tmp/mr-lines.json \
  --lines-have-number-and-price
```

Invoices are always created in draft mode. `--title` is recommended.

Lines file (`/tmp/mr-lines.json`):

```json
[
  {
    "lineText": "Equipment rental",
    "amount": "4000",
    "numberOfUnits": 1,
    "unitOfMeasureCode": "DAY",
    "priceEach": "4000",
    "productTypeXid": 5412592426
  }
]
```

Rules:
- Always use `productTypeXid` — never `productXid` alone
- `amount` is always required, even when `priceEach × numberOfUnits` equals it
- `productTypeXid` is a number, not a string
- Use `--lines-have-number-and-price` when lines have quantity and unit price to show those columns on the printed invoice

**Writing the lines file — follow these steps exactly, in order:**
1. Use the **Read tool** to read `/tmp/mr-lines.json` — do this whether or not the file exists, ignoring any error if it does not
2. Use the **Write tool** (NOT Bash, NOT cat, NOT heredoc) to write the JSON to `/tmp/mr-lines.json` — always use this absolute path, never a relative path
3. Run the `mr invoices create` command via Bash as a separate step

Never combine the file write and the mr command into a single Bash call. Never use a different filename.

Optional line fields: `lineNote`, `numberOfUnits`, `unitOfMeasureCode`, `priceEach`.

Other flags: `--credit-note`, `--offer`, `--reverse-charge`, `--lines-have-product-id`.

## Products

```
mr products list --company <xid>
mr products product-types --company <xid>
```

`mr products product-types` gives the `productTypeXid` required on every invoice line — this is NOT the same as the product's own ID from `mr products list`.

`mr products list` shows product ID, name, unit of measure, and price — use it to look up pricing and units, but you still need `product-types` for the `productTypeXid`.

## Bank

```
mr bank accounts --company <xid>
mr bank balances --company <xid>
mr bank postings --company <xid> --account <xid> --verbose
mr bank postings --company <xid> --account <xid> --from 2026-01-01 --to 2026-03-31 --verbose
```

Always pass `--verbose` when listing postings — it adds the posting ID column, which is required for the `mr registrations create --from-bank-posting <xid>` flow below.

## Registrations (bookkeeping)

Create suggested bookkeeping registrations, optionally with a receipt attached. Every registration created this way is a *suggestion* — the user must accept it in the Multi-Regnskab web UI before it is posted to the ledger.

```
mr registrations upload-file --company <xid> --file <path>
mr registrations create --company <xid> --lines /tmp/mr-lines.json [options]
```

### Registering a bank posting (the primary flow)

When the user says something like "register bank posting #987001 with the attached receipt", follow this sequence:

1. **Identify the posting.** If you already listed postings recently, reuse the row for `xid`, `bankDate`, `bankText`, `bankAmount`. Otherwise run `mr bank postings --company <xid> --account <xid> --from <date> --to <date> --verbose` and locate it.

2. **Investigate the receipt first (before asking the user).** If the user attached or referenced a receipt file (PDF, image), use the **Read tool** on that file to extract as much as you can:
   - **Date** — cross-check against the bank posting's `bankDate`. Flag mismatches to the user.
   - **Total amount** — cross-check against `bankAmount`. Flag mismatches.
   - **Merchant / description** — use it to *suggest* an offset account (e.g. "Uber" → taxi/transport; "Circle K" → fuel; "Hotel X" → travel/accommodation). Present as a suggestion, not a decision.
   - **VAT breakdown** — Danish receipts usually show `moms` explicitly. If VAT is broken out, suggest `DKI25` (or the applicable rate). If no VAT line is shown, suggest no VAT code. Confirm with the user.

   Present findings and suggestions concisely, then ask the user only for what you couldn't determine or need to confirm. Don't ask questions you could answer yourself from the receipt.

3. **Gather any still-missing account numbers.** The API has no endpoint mapping bank account xid → finance account number, and no chart-of-accounts endpoint at all. You must ask the user for anything you couldn't infer from the receipt:
   - **The finance account number for the bank account itself** (e.g. `5820` or whatever their kontoplan uses). If they've told you before in this session, reuse it and confirm rather than asking again.
   - **The offset finance account(s)** — where the money goes to or comes from (e.g. `3620` travel, `3630` taxi, `1310` sales). If the user specifies multiple, ask for the split amounts (unless the receipt makes it obvious).
   - **VAT code if applicable** (e.g. `DKI25` for Danish input VAT 25%, `DKU25` for output VAT 25%, `DKI0` for no VAT). Skip if the account has no VAT.

4. **Determine amounts.** The bank posting's `bankAmount` is the source of truth (the receipt total should agree — see step 2). If the user hasn't told you the split, ask. Lines must sum to zero:
   - Bank line: `amount` = `bankAmount` verbatim (Danish format: `-100,00`)
   - Offset lines: sum to the *negation* of `bankAmount`
   Do the arithmetic yourself; the CLI will reject an amount mismatch on the bank line.

5. **Attached receipt for upload.** Use `--attach-file <path>` with the same file you Read in step 2. If the user only mentioned a receipt without a clear path, ask for the absolute path — `mr` reads the file directly from disk. Max 3 attachments per registration. Skip this flag if there is no receipt.

### Bank line caveat

When you use `--from-bank-posting <xid> --bank-account <xid>`, the CLI validates that at least one line in `lines.json` has an amount matching the posting's `bankAmount`. That line represents the bank side of the entry, and its `accountNumber` should be the finance account number tied to that bank account (the one from step 3).

**The CLI cannot verify that `accountNumber` actually corresponds to the `--bank-account <xid>` you passed** — that mapping isn't exposed by the API. If you use the wrong account number for the bank line, the registration will still be created and the user will only catch the mistake on accept. Double-check with the user when in doubt.

6. **Write `/tmp/mr-lines.json`** — same rules as invoices:
   1. Use the **Read tool** to read `/tmp/mr-lines.json` first (ignore any error).
   2. Use the **Write tool** (NOT Bash, NOT heredoc) to write the JSON.
   3. Run the `mr registrations create` command via Bash as a separate step.

7. **Create the registration** with the bank-posting shortcut so date and description are pulled from the posting and the amount match is validated. **Always pass `--verbose`** so any API rejection surfaces with full detail (older `mr` versions gated errors behind this flag):

```
mr --verbose registrations create \
  --company <xid> \
  --from-bank-posting <postingXid> \
  --bank-account <bankAccountXid> \
  --lines /tmp/mr-lines.json \
  --attach-file <receipt-path>
```

8. **Tell the user** the registration was created as a *suggestion* and must be accepted in the Multi-Regnskab web UI to actually book it.

### When `mr registrations create` fails

If the command exits non-zero — **stop immediately**. Do not retry with different flag combinations. The API has no `list` or `delete` endpoint for suggested registrations, so every additional attempt that succeeds creates another duplicate the user then has to clean up in the webapp.

Correct response on failure:
1. Show the user the **exact command that failed** and the **exact error output** (HTTP status and server response body from `--verbose`).
2. Ask which of the following they want:
   - Fix the input (wrong account number, wrong amount, wrong VAT code, etc.) and re-run — do not modify the flags Claude used unless the error clearly points at one of them.
   - Skip the receipt attachment temporarily (try again with `--attach-file` removed) to isolate whether the file upload is the problem.
   - Give up for now and register manually in the Multi-Regnskab webapp.

If `--attach-file` uploaded a file and then the create failed, newer `mr` versions automatically delete the orphaned upload. Older versions leave it in the archive — mention this to the user so they can clean up if needed.

### Line file format

```json
[
  { "accountNumber": "5820", "amount": "-100,00" },
  { "accountNumber": "3620", "vatCode": "DKI25", "amount": "45,00" },
  { "accountNumber": "3630", "vatCode": "DKI25", "amount": "55,00" }
]
```

- `accountNumber`: string, required
- `amount`: string, required. Negative = credit (money out of an account), positive = debit (money into an account). Danish format (`-1.250,00`) and international (`-1250.00`) both accepted.
- `vatCode`: string, optional. Only include when the account uses VAT.

### Manual registration without a bank posting

```
mr --verbose registrations create \
  --company <xid> \
  --date 2026-03-07 \
  --description "Office supplies cash purchase" \
  --lines /tmp/mr-lines.json \
  --attach-file /path/to/receipt.pdf
```

`--date` and `--description` are only required when `--from-bank-posting` is not used.

### Two-step upload (for reusing a receipt across multiple registrations)

```
mr registrations upload-file --company <xid> --file /path/to/receipt.pdf
# -> returns a file ID, e.g. 55501
mr --verbose registrations create --company <xid> --lines /tmp/mr-lines.json --file 55501 \
  --date 2026-03-07 --description "..."
```

### Optional flags

- `--supplier <xid>` / `--customer <xid>` — associate the registration with a supplier or customer
- `--file <xid>` — attach an already-uploaded file (repeatable; combined cap with `--attach-file` is 3)

## General guidance

- Always confirm the company with the user if it's ambiguous.
- Inform the user that invoices are created as drafts and must be finalised in the web UI.
- The lines JSON file is always written to `/tmp/mr-lines.json`.
- If `mr` is not found, tell the user the plugin binary may not have downloaded yet and to restart their Claude Code session.
