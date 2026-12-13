# GoHighLevel × n8n Templates

Free, ready-to-import **n8n workflow templates for GoHighLevel**: connect GHL to the tools your business already uses, without paid integrations.

Each template comes with an importable `workflow.json` and step-by-step setup instructions.

## Templates

| # | Template | What it does |
|---|---|---|
| 01 | [New Lead → Google Sheets + Telegram](01-new-lead-sheets-alert/) | Logs every new GHL lead to a Google Sheet and sends an instant Telegram alert |
| 02 | [Appointment Booked → Google Sheets + Telegram](02-appointment-booked-log/) | Logs every booking (calendar, time, status) and alerts you |
| 03 | [No-Show → Sheet + Telegram + Next-Day Reminder](03-no-show-follow-up/) | Logs no-shows with a follow-up checkbox and reminds you the next day |
| 04 | [Form Submitted → AI Summary (free)](04-ai-form-summary/) | Free Google Gemini AI writes a 2-sentence summary and a priority for each application |
| 05 | [Payment Received → Google Sheets + Telegram](05-payment-log/) | Logs every payment from any GHL payment provider |

All five can write to **one Google Sheet** with a tab per template: **Leads**, **Appointments**, **No-shows**, **Form Summaries** and **Payments**.

## How to use a template

1. Open the template's folder and download `workflow.json`.
2. In n8n: **Workflows → Create Workflow → ⋯ → Import from File**.
3. Follow the setup steps in that folder's README.

## Requirements

- n8n (Cloud or self-hosted) with a public HTTPS URL
- A GoHighLevel sub-account
- Google Sheets and a Telegram bot (setup steps in template 01)
- Template 04 only: a free Google Gemini API key

## How the data gets from GHL to n8n

Every template uses GHL's built-in **Webhook** workflow action, so no API key or paid connector is needed. Where GHL's raw data is nested (appointments, payments), the template asks you to send the fields as **Custom Data** in the Webhook action. That way the workflow gets the same field names in every account.

## Contributing

Templates, fixes and ideas are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## About

Made by **Jenna Castro**, Automation & CRM Specialist. [jennacastro.com](https://jennacastro.com)

## License

[MIT](LICENSE)
