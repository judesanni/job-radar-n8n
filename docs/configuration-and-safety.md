# Configuration and safety

## Required configuration
- Reconnect Groq, Gmail, Google Drive and Telegram credentials as needed.
- Recreate the n8n Data Tables referenced by the workflows.
- Review source URLs, ATS board watchlists and polling intervals.
- Configure the alert destination and any email-alert labels/filters.
- Configure CV storage and file selection for the sender workflow.

## Approval boundary
The qualification workflow prepares outreach drafts and places eligible records in a queue. The separate sender workflow is intended to process approved queue entries.

Before enabling sending:
- verify the approval state is required by the queue selection logic;
- keep sender_enabled set to false during testing;
- keep sending_paused set to true until the test is complete;
- test with a controlled recipient and a synthetic CV;
- confirm deduplication and suppression rules;
- verify the correct attachment is selected.

## Privacy and public sharing
The public exports have credential references removed. The Google Drive folder ID in the sender workflow has been replaced with YOUR_GOOGLE_DRIVE_FOLDER_ID. Configure your own folder after import. Never commit real CVs, job applicant data, contact records, tokens or private email content.

## Known boundaries
- The system does not submit applications through job portals.
- Email sending is a separate, gated workflow.
- Source coverage and role relevance depend on configured feeds and filters.
- A listing in the system is not proof that a role is still open.
