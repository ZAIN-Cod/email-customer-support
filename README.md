# Email Customer Support (AI Draft + Owner Approval)

An n8n workflow that reads incoming customer emails, uses an LLM to draft a reply automatically, and lets the business owner review/approve the draft in Google Sheets before it's actually sent — keeping a human in the loop while removing the manual drafting work.

## What it does

**Part 1 — New Email Handling**
1. **Gmail Trigger** — polls the inbox every minute for new customer emails.
2. **Draft AI Reply (Groq — Llama 3.3 70B)** — reads the customer's message and generates a polite, professional reply draft.
3. **Log to Sheet (Pending Review)** — saves the customer email, message, AI-generated draft reply, and message/thread IDs to Google Sheets with `Status = "Pending Review"`.

**Part 2 — Owner Approval & Sending**
4. **Check Every 5 Minutes (Schedule Trigger)** — polls the sheet for new approvals.
5. **Get Approved Rows** — fetches rows where `Status = "Approved"` (owner manually edits this in the sheet after reviewing/editing the draft).
6. **Send Approved Reply (Gmail)** — replies to the original customer email thread using the (possibly edited) draft text.
7. **Mark Row as Sent** — updates the row's `Status` to `"Sent"` so it isn't sent twice.

## Tech Stack

- **n8n** (workflow orchestration)
- **Groq API** (Llama 3.3 70B Versatile) — AI reply drafting
- **Gmail API** (OAuth2) — reading incoming mail + sending replies
- **Google Sheets API** (OAuth2) — acts as the review queue / approval dashboard

## Use Case

Built for small business owners who want AI to handle the first draft of customer support replies, but still want final control before anything is sent — the owner simply reviews the AI's draft in a spreadsheet, edits it if needed, and changes the status to "Approved" to trigger sending.

## Setup

1. Import `email-customer-support.json` into your n8n instance.
2. Configure credentials for:
   - **Gmail OAuth2** (read + send/reply access)
   - **Groq API**
   - **Google Sheets OAuth2**
3. Replace `REPLACE_WITH_YOUR_SPREADSHEET_ID` in both Google Sheets nodes with your own spreadsheet ID.
4. Create a sheet with these columns: `CustomerEmail`, `Subject`, `MessageId`, `ThreadId`, `CustomerMessage`, `AIDraftReply`, `Status`.
5. Activate both triggers (Gmail Trigger + Schedule Trigger).

## How the Owner Uses It

1. New customer email arrives → AI draft appears in the sheet with `Status = Pending Review`.
2. Owner reads the `AIDraftReply` column, edits the text directly in the sheet if needed.
3. Owner changes `Status` to `Approved`.
4. Within 5 minutes, the workflow sends the (edited) reply back to the customer and marks the row `Sent`.

## Notes

- Using `MessageId` to match rows for the send/update steps prevents duplicate sends.
- The AI prompt asks for plain reply text only (no markdown) to keep the sheet clean and the email format simple.
- The 5-minute polling interval can be shortened for faster response times, depending on API rate limits.
