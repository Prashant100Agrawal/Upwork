# Banking, Financial Services, Investment & Insurance — draft only
**Title (field after You will get):** a finance pipeline that matches transactions and flags exceptions
**Category (suggested):** Development & IT > Data Engineering (confirm exact taxonomy).
**Tags:** Data Engineering, Python, SQL, ETL, Data Validation

## Project description
I will create a small repeatable data pipeline to compare two financial data sources. The solution checks record keys, missing records and agreed amounts or dates, then exports an exception report for your team to review. It can support ledger transactions, investment operations or insurance claim/payment reconciliation. This is a data-engineering service, not investment or claims advice.

## Packages (proposed, not yet approved)
| Package | Price | Delivery | Revisions | Scope |
|---|---:|---:|---:|---|
| Starter | $199 | 7 days | 1 | Two CSVs, up to 1,000 rows each; one matching key and two field checks, CSV exceptions |
| Standard | $499 | 14 days | 1 | Two sources (CSV or JSON), up to 10,000 rows each; schema mapping, up to 5 checks, duplicate/missing records, summary report and local tests |
| Advanced | $899 | 21 days | 1 | Up to 3 CSV/JSON sources and 50,000 rows each; up to 8 agreed checks, incremental run prototype, simple SQL storage, rerun instructions, tests and exception dashboard/export |

Synthetic or safely anonymized inputs only. No live bank, insurer, custodian, market-data, payment or trading integrations; no investment recommendations, claims adjudication, regulatory accounting/audit sign-off, fraud determinations or production hosting. Cloud software and managed service costs excluded. One scoped revision; one order at a time.

## Requirements
- Blank schema or synthetic sample files and unique record keys.
- Matching rules, currency/date conventions, tolerances and expected exceptions.
- Desired output/report, sample sizes and local environment.

## Steps
1. Review source schemas and agree matching rules/expected output.
2. Build input validation, transformation and matching workflow.
3. Test missing records, duplicate keys, amount and date differences, and reruns if included.
4. Hand over code, output samples, and local run/test instructions; review one scoped revision.

## FAQ
**Can this be used for insurance claims?** Yes, for data reconciliation and exception reporting using safe sample files, not claim approval or clinical decisions.
**Can it connect to production systems?** Separate scope after security and access review.
**Can you provide investment advice?** No. The deliverable is a data pipeline and reconciliation report.
**What about larger datasets or Databricks?** Discuss separately after confirming data volume, platform and performance needs.
