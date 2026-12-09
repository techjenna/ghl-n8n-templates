# Contributing

Thanks for helping make GoHighLevel automation easier for everyone.

## Ways to help

- **Report a problem:** open an Issue with what you expected, what happened, and screenshots of the n8n execution (hide any personal data).
- **Suggest a template:** open an Issue describing the GHL trigger and what should happen.
- **Add or fix a template:** open a Pull Request.

## Adding a template

1. Create a folder named `NN-short-name` (for example `02-booking-calendar-alert`).
2. Add:
   - `workflow.json`, exported from n8n
   - `README.md` with what it does, what you need, setup steps, and troubleshooting (copy the layout from template 01)
3. **Before you export, remove all private data:** API keys, credentials, webhook URLs, location IDs, client names, emails and phone numbers.
4. Add your template to the table in the main README.
5. Open a Pull Request with a short description and a screenshot of the workflow.

## Style

- Name nodes clearly (for example "Add Row to Google Sheet", not "Google Sheets1").
- Write setup steps for beginners, with exact menu paths.
