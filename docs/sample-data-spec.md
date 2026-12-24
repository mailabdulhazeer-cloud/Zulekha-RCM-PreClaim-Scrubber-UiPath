# Synthetic sample data spec

No real claim data belongs in this repo. A synthetic demo
dataset should use invented identifiers only and cover:

| Case | Fields varied | Expected outcome |
|---|---|---|
| Clean claim | All mandatory fields present, approval matches | Passes validation |
| Missing mandatory field | One required field blank | Flagged for review |
| Identifier format error | Malformed identifier | Flagged for review |
| Missing prior approval | Approval reference blank | Flagged for review |
| Approval amount mismatch | Approved amount differs from claim | Flagged for review |
| Duplicate claim | Same claim submitted twice | Second occurrence flagged |

Use clearly synthetic values (for example `SYN-001`) for every
identifier, name, and reference number.
