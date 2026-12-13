# 01 · GHL New Lead → Google Sheets + Telegram Alert

Every time a new lead comes into GoHighLevel, this n8n workflow:

1. Adds the lead as a new row in a Google Sheet (your backup outside GHL)
2. Sends you an instant Telegram message

No GHL API key needed. It uses the standard **Webhook** action in GHL workflows.

```
GHL workflow (Contact Created / Form Submitted)
        │  Webhook (POST)
        ▼
n8n: GHL Webhook → Clean Up ─┬─► Add Row to Google Sheet (tab: Leads)
                             └─► Telegram Alert
```

## What you need

- n8n with a public HTTPS URL (n8n Cloud or self-hosted)
- A Google account (Google Sheets)
- A Telegram account
- A GoHighLevel sub-account where you can create workflows

## Setup

### 1. Prepare the Google Sheet

1. Create a Google Sheet (or use the shared one from the main guide).
2. Name a tab exactly **Leads**.
3. Type these headers in row 1, one per cell, from A1 to J1, spelled exactly like this (lowercase, no spaces):

   | A | B | C | D | E | F | G | H | I | J |
   |---|---|---|---|---|---|---|---|---|---|
   | date | name | email | phone | source | tags | project | type | asset_name | contact_id |

4. Leave row 2 and below empty.

> Why exact headers matter: the workflow writes each value into the column whose header matches its name. A typo or an extra space puts data in the wrong place or adds a new column.

### 2. Create your Telegram bot (one time, reused by every template)

1. In Telegram, open **@BotFather** → send `/newbot` → give it a name and a username ending in `bot`.
2. Copy the **bot token** it gives you (looks like `123456789:AA...`). Keep it private.
3. Open your new bot and press **Start** (send it any message, for example `hi`).
4. Get your **chat ID**: open **@userinfobot** in Telegram and press Start. It replies with your ID (a number like `512345678`).
   - For a group instead: add the bot to the group, send a message in the group, then open
     `https://api.telegram.org/bot<YOUR_TOKEN>/getUpdates` in your browser and copy the `chat.id` (group IDs start with `-`).

### 3. Import the workflow into n8n

1. In n8n: **Workflows → Create Workflow**.
2. Click **⋯** (top right) → **Import from File** → choose `workflow.json` from this folder.
3. Open **Add Row to Google Sheet**:
   - **Credential:** choose your Google Sheets account (or create one).
   - **Document:** paste your Google Sheet's URL.
   - **Sheet:** check it says **Leads**.
   - **Columns:** you'll see the 10 columns already mapped. Don't change the mapping mode.
4. Open **Telegram Alert**:
   - **Credential:** create one, paste your bot token.
   - **Chat ID:** paste your chat ID.
5. Open the **⋯** menu → **Settings** → set **Timezone** to yours (for example `Asia/Manila`) so the `date` column shows your local time.
6. Click **Save**.

### 4. Copy your webhook URL

1. Open the **GHL Webhook** node.
2. Click **Production URL** and copy it (ends in `/webhook/ghl-new-lead`).
3. Turn the workflow **Active** (toggle at the top). The Production URL only works when active.

### 5. Create the GHL workflow

1. In GoHighLevel: **Automation → Workflows → Create Workflow → Start from Scratch**.
2. **Add Trigger:** **Contact Created**, or **Form Submitted** (pick the form) if you only want one form.
3. **Add Action:** **Webhook**.
   - **Method:** POST
   - **URL:** paste the n8n Production URL
   - **Custom Data** (optional, recommended if you have several funnels). Add these keys and type the values:

     | Key | Value (example) |
     |---|---|
     | `project` | `Evergreen` |
     | `type` | `form` |
     | `asset_name` | `Register page` |

4. **Save** → **Publish**.

### 6. Test it

1. Submit a test lead in GHL (fill in the form, or add a contact by hand).
2. In n8n, open **Executions** → you should see a green run.
3. Check the **Leads** tab has a new row with every value under the right header, and your Telegram message arrived.

## Field mapping

| Sheet column | Where it comes from in the GHL webhook |
|---|---|
| date | time n8n received it |
| name | `full_name` (or `first_name` + `last_name`) |
| email | `email` |
| phone | `phone` |
| source | `source` or `contact_source` |
| tags | `tags` (joined with commas) |
| project / type / asset_name | your **Custom Data** keys (`asset name` with a space also works) |
| contact_id | `contact_id` |

## Troubleshooting

- **Data lands in the wrong column, or a new column appears:** the header in row 1 doesn't match exactly. Fix the header spelling (lowercase, underscore in `asset_name` and `contact_id`, no spaces at the end). Then open **Add Row to Google Sheet** and click **Refresh** on the column list.
- **Nothing arrives in n8n:** the workflow must be **Active**, and GHL must use the **Production URL**, not the Test URL.
- **Telegram error "chat not found":** press **Start** in your bot first, and check the chat ID.
- **A column is empty:** open the run in **Executions**, click **GHL Webhook**, and see what GHL actually sent. Then adjust that field in **Clean Up**, or send it through **Custom Data**.

## Customize it

- **Different alert:** replace **Telegram Alert** with Gmail, Slack, Discord or Microsoft Teams.
- **More fields:** add a field in **Clean Up**, add the same header in the sheet, then refresh the columns in the sheet node.
- **Only some leads:** add an **IF** node after **Clean Up** (for example, only leads with a certain tag).

## License

MIT. Free to use, change and share.
