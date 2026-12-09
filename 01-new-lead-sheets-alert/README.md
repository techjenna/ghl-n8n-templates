# GHL New Lead → Google Sheets + Slack Alert

Every time a new lead comes into GoHighLevel, this n8n workflow:

1. Adds the lead as a new row in a Google Sheet (a backup outside GHL)
2. Sends an instant alert to a Slack channel

No GHL API key needed. It uses the standard **Webhook** action that's available in GHL workflows.

```
GHL workflow (Contact Created / Form Submitted)
        │  Webhook (POST)
        ▼
n8n: GHL Webhook → Clean Up Lead ─┬─► Add Row to Google Sheet
                                  └─► Slack Alert
```

## What you need

- An n8n instance with a public HTTPS URL (n8n Cloud or self-hosted)
- A Google account (for Google Sheets)
- A Slack workspace (or swap Slack for Telegram, Gmail, Discord, etc.)
- A GoHighLevel sub-account where you can create workflows

## Setup

### 1. Prepare the Google Sheet
1. Create a new Google Sheet and name the first tab **Leads**.
2. In row 1, add these headers exactly:
   `date | name | email | phone | source | tags | contact_id`

### 2. Import the workflow into n8n
1. In n8n, go to **Workflows → Create Workflow**.
2. Click the **⋯** menu (top right) → **Import from File** and choose `workflow.json`.
3. Open **Add Row to Google Sheet**: connect your Google account, paste your sheet's URL into **Document**, and pick the **Leads** tab.
4. Open **Slack Alert**: connect your Slack account and choose your channel (default is `#leads`).
5. Click **Save**.

### 3. Copy your webhook URL
1. Open the **GHL Webhook** node.
2. Copy the **Production URL** (it ends in `/webhook/ghl-new-lead`).
3. Turn the workflow **Active** (top right toggle). The Production URL only works when the workflow is active.

### 4. Create the GHL workflow
1. In GoHighLevel go to **Automation → Workflows → Create Workflow → Start from Scratch**.
2. **Add Trigger:** choose **Contact Created** (or **Form Submitted** for one form).
3. **Add Action:** choose **Webhook**.
   - Method: **POST**
   - URL: paste your n8n Production URL
4. **Save** and **Publish** the workflow.

### 5. Test it
1. Submit a test lead in GHL (use a form, or create a contact by hand).
2. In n8n, open **Executions**: you should see a successful run.
3. Check that your Google Sheet has a new row and that Slack shows the alert.

## Field mapping

The **Clean Up Lead** node reads GHL's standard webhook fields:

| Sheet column | GHL webhook field |
|---|---|
| name | `full_name` (or `first_name` + `last_name`) |
| email | `email` |
| phone | `phone` |
| source | `contact_source` or `source` |
| tags | `tags` |
| contact_id | `contact_id` |

GHL's payload can differ slightly between accounts. If a column comes through empty, open the execution in n8n, look at the **GHL Webhook** output, and update the matching field in **Clean Up Lead**.

## Customize it

- **Different alert:** delete **Slack Alert** and connect a Telegram, Gmail, Discord or Microsoft Teams node instead.
- **More fields:** add a field in **Clean Up Lead** and a matching column header in your sheet.
- **Only some leads:** add an **IF** node after **Clean Up Lead** (for example, only leads with a certain tag).

## Troubleshooting

- **Nothing arrives in n8n:** make sure the workflow is **Active** and you used the **Production URL**, not the Test URL.
- **Google Sheets error:** check the tab is named **Leads** and row 1 has the headers.
- **Empty columns:** see *Field mapping* above.

## License

MIT. Free to use, change and share.
