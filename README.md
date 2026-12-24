# RCM Pre-Claim Scrubber — UiPath

**Abdul Hazeer** · IT Support & RPA Developer Intern, Zulekha Hospital (Sharjah, UAE)
**Stack:** UiPath Studio · Orchestrator Queues · REFramework · Excel automation

## Problem
Revenue-cycle teams manually reviewed claim data before submission, checking for missing details, unapproved services and coding errors across daily exports.

## How it works
Dispatcher-Performer architecture with Orchestrator Queues:
1. **Dispatcher** loads claim records into a queue.
2. **Performer** validates each record: mandatory fields, identifier format, diagnosis-code presence, prior-approval presence and amount match, duplicate detection.
3. **Segregation** — clean records are separated from exceptions flagged for human review, with the reason recorded per record.

## Design choices
- Exceptions are flagged, never auto-corrected — a human decides on held claims.
- Validation rules are isolated so payer-rule changes touch one place, not the whole workflow.

## Status
Workflow code is not published here: it was built against internal hospital files and naming. This page documents the design; happy to walk through the architecture in an interview.

## About me
RPA & AI Automation Engineer based in Sharjah, available immediately for onsite roles in Dubai/Sharjah/Abu Dhabi. UiPath Academic Alliance certified (Advanced RPA Design & Development, AI-Powered Automation).
LinkedIn: https://www.linkedin.com/in/abdul-hazeer-rpa
