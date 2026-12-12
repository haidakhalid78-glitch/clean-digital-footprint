# Clean Footprint — Privacy Request Drafting Assistant

A small privacy-rights helper that prepares draft personal-data deletion requests and stores a local/GitHub Actions report for review.

## What the current code does

- Generates a draft deletion request for a small, hard-coded list of services.
- Uses Gemini when `GEMINI_API_KEY` is configured; otherwise it can generate a basic template.
- Saves the generated drafts and status information in `state/cleaning_report.json`.
- The web page is a landing/demo page; it is not a verified data broker search engine and does not prove that any data has been deleted.

## Safety changes

- Scheduled runs are disabled; the workflow is manual-only.
- Sending is disabled unless `CONFIRM_SEND_REQUESTS=YES` is explicitly configured.
- A real `USER_EMAIL` must be provided; no placeholder address is treated as the user's account.
- Unknown privacy contacts are not guessed. They are marked for manual verification.
- Review every generated letter, recipient, legal basis, and account identifier before sending.

## Important legal and privacy limits

This is a drafting aid, not legal advice. GDPR Article 17 does not automatically require every organization to delete every record; exemptions and other legal bases may apply. The tool currently targets a limited list and does not verify the identity of the account holder or track whether a company has complied.

Do not commit personal account data, exported inbox content, passwords, or private identifiers. Store any necessary values as GitHub Actions secrets. Do not enable automated sending unless the request has been reviewed and the recipient has been verified.

## Manual run

1. Open Actions → Privacy Request Drafting Assistant → Run workflow.
2. Add only the secrets needed for the intended run: `GEMINI_API_KEY`, `USER_NAME`, and `USER_EMAIL`.
3. Review `state/cleaning_report.json`.
4. Send requests yourself after verifying the correct privacy contact, or separately enable the explicit sending gate only after review.

SMTP secrets are optional and must never be placed in source files.

## Monetization direction

The realistic zero-upfront-cost offer is a **privacy request preparation service**: help a customer identify relevant services, prepare draft requests, and provide a follow-up tracker. The customer must review and send each request. Do not promise deletion, guaranteed legal outcomes, or automatic compliance.

This repository currently has no payment checkout and no verified sales.
