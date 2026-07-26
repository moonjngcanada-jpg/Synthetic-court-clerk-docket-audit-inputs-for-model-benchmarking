# Court Clerk Docket Audit Input Packet

This repository contains a fully synthetic court-clerk benchmark packet for testing whether models can audit fictional docket records, e-filing receipts, fee/payment evidence, hearing-notice compliance, sealed-record controls, duplicate case handling, source hierarchy, and CSV-integrity issues.

All records are fictional. No real people, cases, parties, courts, judges, or docket numbers are represented. The files are intended only for model-evaluation and benchmark use.

## Files

- `case_register.csv` — intake/planning case register with active and duplicate cases.
- `clerk_docket_entries.csv` — clerk docket entries, including accepted, draft-only, and duplicate-only records.
- `efiling_receipt_log.csv` — portal filing receipts and filing-acceptance records.
- `payment_ledger.csv` — filing-fee payments, waivers, credits, refunds, and one malformed row.
- `hearing_calendar.csv` — hearing dates, hearing types, courtroom assignments, and calendar status.
- `service_notice_log.csv` — notice-sent records with one intentionally malformed extra-delimiter row.
- `sealing_order_index.csv` — sealing orders and access-level controls.
- `party_confidentiality_flags.json` — JSON confidentiality and redaction flags.
- `judge_minutes_extract.txt` — fictional judge minutes and disposition notes.
- `court_rules_extract.txt` — fictional controlling rules for this benchmark.
- `filing_correction_queue.csv` — open/closed clerk correction tasks.
- `revision_history.csv` — revision log with one valid quoted comma row and one duplicate-only row.

## License

MIT License.
