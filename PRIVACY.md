# Privacy Policy

Last updated: 2026-12-18

This policy covers **Prozorro Tender Radar**, an automation workflow run by its operator (Stas Kaidash) in n8n. It explains what the workflow's Google OAuth client accesses and why.

## What data is processed

- **Public procurement data** from the Prozorro public API: tender descriptions, buyers, budgets, deadlines and tender documents. This data is published by the Ukrainian government and is public.
- **The company profile** that the operator writes into their own Google Sheet (company description, keywords, budget range).

The workflow does not collect personal data from end users and has no sign-up, tracking or analytics.

## Google user data

The workflow uses Google APIs only on the operator's own Google account:

- **Google Drive, scope `drive.file`**: the workflow uploads a tender document, has Google convert it to a Google Doc, exports it as text and then deletes the temporary file in the same run. With this scope the workflow can only access files it created itself; it cannot see or change any other file in the Drive.
- **Google Sheets**: the workflow reads the profile and writes results to one spreadsheet chosen by the operator.

Google user data is not sold, not shared with third parties for advertising, and not used for anything other than the functions described here. Use of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

## Third-party services

- **Anthropic (Claude API)** receives the tender data, the extracted document text and the company profile to produce relevance scores and analyses. See [Anthropic's privacy policy](https://www.anthropic.com/legal/privacy).
- **Telegram** delivers short alerts to the operator's own chat.
- **n8n** runs the workflow and keeps execution logs according to the operator's n8n settings.

## Data retention

- Temporary Google Drive files: deleted within the same run.
- Results: kept in the operator's Google Sheet until the operator deletes them.

## Revoking access

The operator can revoke the workflow's Google access at any time at [myaccount.google.com/permissions](https://myaccount.google.com/permissions).

## Contact

Questions about this policy: open an issue in this repository or contact the author via [GitHub](https://github.com/StasKaidash).
