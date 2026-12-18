# Architecture

Public job feeds, ATS board discovery and Gmail alerts / remote boards feed into normalisation and deduplication. New listings pass deterministic eligibility checks, then enter qualification. The qualification workflow classifies jobs, researches the company, finds contact details where possible and prepares outreach drafts. Drafts are placed in a queue for human review. A separate sender workflow handles approved emails and relevant CV attachments. Telegram is used for job alerts.

## Workflow boundaries

1. Discovery workflows collect and standardise listings.
2. Qualification applies deterministic checks before AI-assisted classification.
3. Contact discovery and draft generation are separate from sending.
4. The sender consumes an approved queue and is protected by configuration guards.

## Source families

Public job feeds, ATS boards (Greenhouse, Lever and Ashby), and email alerts. A source can fail or change format; each integration should be tested independently.
