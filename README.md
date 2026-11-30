# Call-Insights AI

An n8n prototype that analyzes simulated Slovak customer-support calls with Gemini and delivers an HTML summary of newly processed recordings by email.

## Features

- Manual execution and a daily schedule at 18:00 (Europe/Bratislava).
- Google Drive audio retrieval and duplicate prevention using Drive file IDs.
- Direct Gemini audio analysis with structured JSON output, including estimated customer sentiment, satisfaction, vocal cues, issue resolution and follow-up recommendations.
- Google Sheets storage with upsert by `fileId`.
- JavaScript aggregation and an HTML email report delivered via Gmail.

## Workflow

```mermaid
flowchart TD
  A[Manual Trigger] --> C[Search Google Drive]
  B[Schedule Trigger] --> C
  C --> D[Read Google Sheets]
  D --> E[Filter processed file IDs]
  E --> F[Download new recordings]
  F --> G[Gemini audio analysis]
  G --> H[Parse JSON and attach metadata]
  H --> I[Upsert Google Sheets rows]
  I --> J[Aggregate current batch]
  J --> K[Generate HTML report]
  K --> L[Send Gmail message]
```

## Setup

1. Set up an n8n instance with the Google Drive, Google Sheets, Google Gemini and Gmail nodes available. The original workflow was built on n8n Cloud.
2. Import `workflow.json` into n8n. The public template is intentionally inactive and contains placeholders instead of private settings.
3. Create a Google Drive folder and upload synthetic WAV recordings. Select this folder in **Search files and folders**.
4. Create a Google spreadsheet. Paste the following tab-separated header row into cell A1, with each field in a separate column:

```tsv
fileId	fileName	analyzedAt	sentiment	dominantEmotion	initialEmotion	finalEmotion	emotionIntensity	satisfactionScore	emotionTrend	category	issueResolved	requiresFollowUp	priority	summary	recommendation	audioEvidence	confidence
```

5. In both Google Sheets nodes, select the same spreadsheet and sheet. Keep automatic mapping and `fileId` as the matching column in the append/update node.
6. Configure your own Google Drive, Google Sheets, Gemini and Gmail credentials in n8n. In **Analyze audio**, select an audio-capable model available to your API project (the exported prototype uses `gemini-3.5-flash-lite`). Use binary input `data`. Check current pricing and quota before running.
7. In **Send a message**, replace `recipient@example.com` with your test email address and verify HTML email mode.
8. Execute manually with one new synthetic recording, then with several. Verify the correct file IDs, rows and email. Repeat without adding files to test duplicate prevention.
9. After checking configuration, publish or activate the workflow to enable the daily schedule. Verify an actual scheduled execution in the execution history.

## Output

The email contains the number of newly analyzed calls, estimated average satisfaction, sentiment distribution, resolved and unresolved cases, follow-up counts, and summaries and recommendations for high-priority cases.

## Scope and limitations

- This is a demonstration prototype, not a production-ready monitoring or emotion recognition system. AI estimates are not actual survey ratings or verified emotional states. Accuracy has not been validated on real customer calls.
- The report covers the newly processed batch, not a guaranteed calendar-day window. If no new recordings are found, no report is sent.
- Duplicate detection uses file IDs, not audio hashes. A copied file with a new ID is treated as new; replacing a recording under the same ID is not detected.
- Use a folder containing only supported audio files. Invalid AI JSON, API outages and rate limits can interrupt the run. If data has already been saved when email delivery fails, the current filter can exclude those calls from a subsequent report. Production use would need stronger validation, retry and delivery tracking.
- Credentials and private settings must be configured separately. Cloud trial expiry and API quota/pricing may affect ongoing operation.
- Use synthetic recordings for the demo. Real recordings require appropriate authorization, privacy safeguards and review of applicable rules before external AI processing or emotion inference; do not use the system to infer employees' emotions or evaluate their performance.

## Repository contents

- `workflow.json` — portable, sanitized n8n workflow template.
- `README.md` — setup and project overview.

Optional: add redacted screenshots of the workflow, spreadsheet and email report. Never commit API keys, OAuth credentials, private exports or real customer recordings.
