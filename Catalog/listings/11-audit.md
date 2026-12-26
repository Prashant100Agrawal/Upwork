# Audit Evidence & Review Copilot

**Private draft — prices proposed, not approved or submitted.**

**Title (field after You will get):** an AI audit assistant with cited evidence and review workflows

**Category:** Development & IT → AI Applications (or nearest available AI/RAG category)

**Tags:** Python, Retrieval Augmented Generation, FastAPI, Generative AI, Information Retrieval

**Overview**
- Search a small set of permitted evidence documents and draft answers grounded in retrieved text.
- Return source references with each draft answer.
- Demonstrate document-level access filtering, a review queue and human approval where included.
- Use synthetic or redacted documents only. This tool supports reviewers, not independent audit conclusions.

| Tier | Price | Delivery | Revisions | Deliverables |
|---|---:|---:|---:|---|
| Starter | $149 | 5 days | 1 | Retrieval proof of concept over up to 5 clean sample text/PDF documents; answer with citations, local demo. |
| Standard | $399 | 10 days | 1 | Up to 15 sample documents, simple FastAPI endpoint, citation output, basic metadata-based document filtering and 5 agreed sample questions. |
| Advanced | $749 | 15 days | 1 | Up to 30 sample documents, two example access roles, one review queue, citation/evidence display, answer evaluation against up to 10 agreed questions, setup guide. |

**Exclusions:** Professional audit opinions, assurance or autonomous approval; enterprise access-control certification; handwritten/OCR-heavy documents; live sensitive data, paid APIs, production infrastructure, continuous monitoring or guarantees of answer correctness.

**Requirements**
- Share permitted synthetic/redacted sample documents, expected question types and desired citation format.
- Identify example document access groups, intended review process and acceptance test.
- Confirm preferred model/runtime; use an agreed mock or local substitute if paid credentials are unavailable. No secrets in messages.

**Steps**
1. Confirm permitted source formats and access boundaries.
2. Build retrieval, source citations and sample answer workflow.
3. Implement and test agreed access/review features for chosen tier.
4. Share code, setup guide and evaluation notes.

**FAQ**
- Will it perform or sign off an audit? No; it helps find evidence and draft a response for a qualified human.
- Are answers guaranteed correct? No; the source references and evaluation examples help a reviewer identify weaknesses.
- Can it use confidential data? Start with synthetic or redacted samples. Real confidential data requires separately agreed safeguards.
