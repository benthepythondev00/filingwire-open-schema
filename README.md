# FilingWire open schema: US business filings & sales-tax permits

Canonical open JSON Schema, a ready-to-import n8n workflow, and Clay mapping notes for daily US new-business registrations and NAICS-tagged sales-tax permits from 18 official public-record registries (TX, NY, CO, CT, OR, PA, FL Sunbiz, IA, DE, CA, WA, IL, LA, MO, VA, NJ, MA, OH).

State Secretary of State portals, Texas Comptroller sales-tax permit files, and Florida Sunbiz fixed-width drops (`yyyymmddc.txt`) all use incompatible column names, date formats, and entity codes. This starter kit normalizes them into one flat B2B schema ready for Clay waterfalls, HubSpot routing, and direct-mail fulfillment, with no guessed personal emails or residential consumer data.

## Contents

| File | What it is |
|---|---|
| `schema/filing.schema.json` | JSON Schema (draft 2020-12) for one normalized filing record |
| `examples/example-filing.json` | One valid record against the schema |
| `examples/webhook-envelope.json` | One complete daily-batch webhook payload |
| `n8n-workflow.json` | n8n workflow: verify the HMAC signature, then push each filing to Clay |

## Quickstart

1. Download an unredacted 25-row sample CSV (no credit card): <https://filings.listingrail.com/api/sample.csv?state=TX&naics=722511>
2. Import `n8n-workflow.json` into n8n and set the two environment variables below.
3. Point a FilingWire Pro webhook (see Pricing) at your n8n webhook URL, or paste the Clay webhook URL into the workflow's suspended node to skip n8n.

### n8n environment variables

| Variable | Value |
|---|---|
| `FILINGWIRE_WEBHOOK_SECRET` | The webhook secret from your FilingWire dashboard |
| `CLAY_WEBHOOK_URL` | Your Clay table's HTTP webhook URL |

### Clay without n8n

1. In Clay, create a table and add **HTTP API webhook** as the source. Clay gives you a webhook URL and creates one column per JSON key.
2. In the FilingWire dashboard (Pro plan and up), add that URL as a webhook and copy the generated secret into your verifier.
3. Map these Clay columns first: `entity_name`, `dba_name`, `state`, `city`, `naics_code`, `naics_description`, `filing_date`, `first_sales_date`, `entity_type`, `status`. Enrich from there (email waterfall, firmographic append) in Clay as usual.

## Webhook contract

Each delivery is one JSON envelope (`examples/webhook-envelope.json`):

```json
{ "event": "filings.daily_batch", "batch_date": "2026-12-11", "count": 1, "disclaimer": "...", "filings": [ { "...": "..." } ] }
```

Headers: `X-FilingWire-Timestamp` (unix seconds), `X-FilingWire-Signature` (`sha256=<hex>`), `X-FilingWire-Idempotency-Key`.

Signature scheme: `HMAC-SHA256(secret, "<timestamp>.<compact-json-body>")` over the exact bytes sent (compact JSON, non-ASCII escaped as `\uXXXX`). The bundled n8n node rebuilds those bytes, rejects timestamps older than 5 minutes, and compares signatures in constant time. Verify retries with the idempotency key before treating a batch as new.

## Schema fields

Required on every record: `state`, `filing_kind` (`sales_tax_permit`, `sos_entity`, or `business_license`), `entity_id`, `entity_name`, `entity_type`, `status`, `source_agency`, `source_dataset`. Optional: `dba_name`, `filing_date`, `first_sales_date`, `naics_code`, `naics_description`, `street_address`, `city`, `postal_code`, `county`, `registered_agent`. No additional properties are allowed, so a record can never smuggle consumer data past the schema.

## Compliance

Public-record B2B business filings only. FilingWire does not scrape, guess, or sell personal consumer data, SSNs, residential credit records, or unverified personal emails or phone numbers. Buyers are solely responsible for TCPA, Do-Not-Call, CAN-SPAM, and state marketing compliance.

## Pricing (FilingWire managed feed)

- Starter, $99/mo: one state, daily CSV, unlimited rows, month-to-month, 1-click cancel.
- Pro, $149/mo: all states, daily CSV plus up to 5 HMAC-signed webhooks for Clay, HubSpot, Zapier, and n8n.
- Agency, $249/mo: Pro plus REST API access and 25 webhooks.

Managed feed and live docs: <https://filings.listingrail.com> · Pricing: <https://filings.listingrail.com/pricing> · Docs: <https://filings.listingrail.com/docs>

## License

The schema, examples, and workflow in this repo are MIT licensed (see `LICENSE`). That license covers this starter kit only. It does not grant rights to FilingWire's managed feed data, which is delivered under a FilingWire subscription; source records remain official public records subject to each source agency's terms.
