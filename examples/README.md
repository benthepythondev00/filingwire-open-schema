# Why filtering 25 Texas registrations missed two restaurant permits

A CSV importer that filters the first page by industry can return zero rows even when the source has matching records. We compared two exports on December 12, 2026 using the same state and a 25-row sample limit.

| Request | Rows | Record type | Rows with a NAICS code |
| --- | ---: | --- | ---: |
| [Texas](https://filings.listingrail.com/api/sample.csv?state=TX) | 25 | `sos_entity` | 0 |
| [Texas, full-service restaurants](https://filings.listingrail.com/api/sample.csv?state=TX&naics=722511) | 2 | `sales_tax_permit` | 2 |

The links return current samples. The counts describe those two downloads. The [original field guide](https://filings.listingrail.com/guides/texas-business-filings-csv) explains how registration records differ from permits.

## Reproduce the comparison

Save the files as `tx.csv` and `restaurants.csv`. The two lines before each header identify the export and carry a compliance notice. Keep the remaining stream intact so the CSV reader can handle quoted fields with embedded line breaks.

```python
import csv
from collections import Counter


def summarize(path):
    with open(path, newline="", encoding="utf-8") as source:
        for _ in range(2):
            if not source.readline().startswith("#"):
                raise ValueError(f"{path} lacks the FilingWire CSV preamble")
        rows = list(csv.DictReader(source))
    return {
        "rows": len(rows),
        "kinds": dict(Counter(r["filing_kind"] for r in rows)),
        "coded": sum(bool(r["naics_code"].strip()) for r in rows),
        "restaurant_matches": sum(r["naics_code"].strip() == "722511" for r in rows),
    }


for filename in ("tx.csv", "restaurants.csv"):
    print(filename, summarize(filename))
```

The first file had no usable industry values. Filtering those rows in Python cannot recover the two permits. Applying the same filter before the source limits the result changes which records can appear in the sample.

## Import rule

Keep an empty industry value as unknown. Preserve the source dataset, record type and entity ID as strings. If a location gets another permit, flag it for matching against existing accounts before counting a new business. A permit alone cannot establish an opening date.

For field names and types, see the [JSON schema](../schema/filing.schema.json), [example filing](example-filing.json) and [batch envelope](webhook-envelope.json).
