Project: n8n + OpenAI + Gmail — Simple Email Generator and Sender

Overview This is a simple n8n workflow that uses OpenAI to generate email content and Gmail to send the email. Typical use cases: automated personalized messages, follow-ups, notifications, or any workflow that needs generated text delivered by email.

Features

Triggerable (webhook or schedule) workflow
Generates email subject and body via OpenAI
Sends email through Gmail (OAuth2)
Prerequisites

n8n (self-hosted, desktop app, or n8n cloud)
OpenAI API key
Google Cloud project with Gmail API enabled and OAuth credentials (Client ID & Secret)
Basic familiarity with n8n nodes and credentials management
Installation / Run

Install or access n8n:

n8n cloud: sign in and create a workflow
Self-hosted: follow n8n docs or run with Docker / Docker Compose
Desktop: download the n8n desktop app
(Optional) Docker Compose example for local n8n:

Create docker-compose.yml with n8n official image and start it. (See n8n docs for best practices and environment variables.)
Configure credentials in n8n

OpenAI

In n8n, go to Credentials > Create new > OpenAI
Add your OpenAI API key (from your OpenAI dashboard)
Save credential
Gmail (OAuth2)

In Google Cloud Console:
Create a project or select an existing one
Enable the Gmail API
Create OAuth 2.0 Client ID (Application type: Web application)
Add Authorized redirect URI:
https://<YOUR_N8N_HOST>/rest/oauth2-credential/callback
If running locally with desktop, follow n8n docs for the redirect callback
Note Client ID and Client Secret
In n8n, go to Credentials > Create new > Gmail OAuth2
Fill in Client ID and Client Secret and authenticate the account
Save credential
Workflow (high-level)

Trigger node

Webhook node (HTTP POST) or Schedule node to trigger automatically
OpenAI node

Use the OpenAI credential
Model: gpt-4 or gpt-3.5-turbo (depending on your access and needs)
Prompt template example:
Write a short, warm, slightly flirty email to {recipient_name}. Include a friendly subject line. Keep it natural and affectionate, about 4-6 short paragraphs.
Context: {context}
Map incoming data (e.g., recipient_name, context) from the trigger or set static values for testing
(Optional) HTML/Formatting node

Use Set or Function node to extract and format the subject and body from the OpenAI response
Gmail node

Use the Gmail OAuth2 credential
Action: Send Email
To: {{ $json["to"] }} (or static email for testing)
Subject: {{ $json["subject"] }}
Body: {{ $json["body"] }} (plain/text or HTML)
Example prompt (for OpenAI node)

Prompt: "Create a short, affectionate email to Gideon. Subject: keep it sweet and personal. Body: 3 short paragraphs, warm and slightly flirty, sign as Mimi."

Expected OpenAI output (subject + body separated or structured in JSON if you ask for JSON): Subject: You, and how much I love you Body: Hi Gideon, ... Always, Mimi

Importing / Exporting

Export your workflow from n8n as JSON to share or back up
Import the JSON in another n8n instance via "Import from File"
Testing

Trigger the webhook (if used) with a sample payload: { "to": "someone@example.com", "recipient_name": "Gideon", "context": "short loving message" }
Inspect the OpenAI node output and the Gmail node execution logs
Verify email delivery in the recipient inbox or Gmail Sent folder
Security & Best Practices

Never commit API keys, client IDs, or client secrets to source control
Use n8n credentials vault to store secrets
Use HTTPS for your n8n instance in production
Limit OAuth consent scope and verify the Gmail OAuth configuration in Google Cloud
Respect recipients’ privacy and anti-spam laws when sending emails
Troubleshooting

OpenAI errors: check API key, model access, and usage limits
Gmail OAuth errors: verify redirect URIs, consent screen, and that Gmail API is enabled
n8n errors: check node execution logs, credential permissions, and network connectivity
Extending the project

Add personalization via CRM or spreadsheet lookups (Google Sheets node)
Log sent emails to a database (MySQL / Postgres nodes)
Add attachments via Google Drive or local storage
Add retry/error-handling nodes and alerting
License

MIT (or choose whichever license you prefer)
Contact / Resources

n8n docs: https://docs.n8n.io
OpenAI docs: https://platform.openai.com/docs
Google Cloud / Gmail API docs: https://developers.google.com/gmail/api
