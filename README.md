# Job Radar

**A multi-workflow system for discovering, qualifying and preparing remote-job outreach.**

Job Radar separates discovery, qualification and approved outreach into distinct n8n workflows. It combines public job feeds, ATS board discovery and email alerts, then normalises and deduplicates listings before AI-assisted classification and drafting.

> Portfolio demo: sanitised workflow snapshots from 10 December 2026. Credentials and account-specific metadata have been removed. Every workflow is set inactive. These files are not a hosted service or a guarantee of current job availability.

## System at a glance

| Workflow | Nodes | Responsibility |
|---|---:|---|
| Public Job Discovery | 55 | Collect public listings, normalise and deduplicate records, apply initial relevance checks and route alerts |
| ATS Discovery | 8 | Probe configured Greenhouse, Lever and Ashby boards and save newly discovered listings |
| Email Alerts & Remote Boards | 11 | Process Gmail job-alert messages and remote-board feeds |
| Qualification, Contact Discovery & Drafting | 23 | Score listings, identify company contacts and prepare tailored outreach drafts |
| Approved Email Sending | 12 | Process the approved queue and send approved emails with a relevant CV attachment |
| **Total** | **109** | **Five workflows** |

## Discovery sources represented in the exports

Jobicy, Jobgether, Remotive, RemoteOK, We Work Remotely RSS, Himalayas, Working Nomads, configured Greenhouse / Lever / Ashby boards, and Gmail job-alert messages.

The email-alert route can process alerts originating from job platforms. It does not automate LinkedIn or job-portal applications.

## Operating principles

- Normalise and deduplicate before expensive AI processing.
- Use deterministic eligibility rules for hard constraints.
- Use AI to classify, summarise and draft, not to invent job requirements or outcomes.
- Keep discovery, qualification and sending as separate workflows.
- Require a reviewed/approved outreach queue before email sending.
- Keep the sender guard off until configuration and tests are complete.
- No automatic job-portal application submission.

## Repository map

- workflows/: five sanitised n8n exports.
- docs/architecture.md: system flow and workflow boundaries.
- docs/configuration-and-safety.md: setup, approval and sender guard guidance.

## Stack

n8n, Groq GPT-OSS 20B / 120B, Gmail, Google Drive and Telegram. External job feeds and ATS endpoints are accessed through configured HTTP/RSS nodes.

## Import and configuration

Import each JSON separately into a non-production n8n workspace. Reconnect credentials, rebuild required Data Tables, configure job sources and alert destinations, then test discovery and qualification independently.

Do not enable the sender workflow until the queue approval logic, sender_enabled and sending_paused settings, CV selection and recipient handling have been reviewed. The public sender export has no credentials and is inactive, but the guard settings must still be checked in the destination workspace.

## Walkthrough

[Watch the Job Radar walkthrough on Vimeo](https://vimeo.com/1254098093).

## Snapshot note

The repository contains the five workflow exports identified in the project archive. Live activation status and current execution counts have not been verified. Job sources, ATS boards and remote-role availability can change over time.
