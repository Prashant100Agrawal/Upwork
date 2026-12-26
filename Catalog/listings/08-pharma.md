# Pharma & Life Sciences AI — draft only
**Title (field after You will get):** a pharma AI assistant for safety case intake and human review
**Category (suggested):** Development & IT > AI & Machine Learning / AI Applications (confirm exact taxonomy).
**Tags:** Python, LangGraph, Generative AI, FastAPI, Data Extraction

## Project description
I will build a small proof of concept to extract agreed fields from fictional safety intake reports, flag missing fields and possible duplicates, and present the draft record for human safety reviewer validation. The workflow never makes a clinical decision or submits a regulatory report. It is for testing the design and review process, not a validated safety system.

## Packages (proposed, not yet approved)
| Package | Price | Delivery | Revisions | Scope |
|---|---:|---:|---:|---|
| Starter | $249 | 7 days | 1 | Local script for one text format, up to 5 agreed fields and 10 synthetic reports; JSON output and missing-field flags |
| Standard | $599 | 14 days | 1 | One text format, up to 10 fields and 30 synthetic reports; possible duplicate flag using agreed identifiers, simple local review UI and export |
| Advanced | $999 | 21 days | 1 | Up to 2 text formats, 15 fields and 50 synthetic reports; extraction pipeline, evidence snippets, reviewer-editable records, duplicate flag, up to 3 API endpoints and documented test cases |

No causality/seriousness/clinical classification, medical advice, autonomous case acceptance or reporting, regulatory validation, GxP certification, production deployment or integration with regulated systems; no actual patient or safety case data. Cloud/LLM credentials and costs excluded; client must approve model choice and never send sensitive data. One scoped revision; one order at a time.

## Requirements
- Blank reporting template and desired schema with field definitions.
- Synthetic test cases and examples of missing and possible duplicate fields.
- Preferred output format and human review workflow; client-approved LLM access if applicable (no secrets in chat).

## Steps
1. Confirm schema, human review boundaries and synthetic acceptance tests.
2. Build extraction and validation stages; implement agreed outputs.
3. Test using synthetic reports, including missing and duplicate examples.
4. Review prototype results and deliver source, run instructions and test summary.

## FAQ
**Does this replace a safety specialist?** No. Human validation is always required.
**Will it submit reports to regulators?** No.
**Can I upload actual safety reports?** Not under these packages; use synthetic data only.
**Is extraction accuracy guaranteed?** No. We will agree test cases and report observed results on the sample data.
