# Architecture — RCM Pre-Claim Scrubber

Dispatcher-Performer pattern with Orchestrator Queues:

1. **Dispatcher** loads claim records into a queue.
2. **Performer** validates each record: mandatory fields,
   identifier format, diagnosis-code presence, prior-approval
   presence and amount match, duplicate detection.
3. **Segregation** — clean records are separated from
   exceptions flagged for human review, with the reason
   recorded per record.

Design choices:
- Exceptions are flagged, never auto-corrected.
- Validation rules are isolated so payer-rule changes touch
  one place, not the whole workflow.

Workflow code is not published in this repo: it was built
against internal hospital files and naming. This document
describes the design only.
