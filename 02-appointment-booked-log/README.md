# 02 · GHL Appointment Booked → Google Sheets + Telegram Alert

Every time someone books a call in GoHighLevel, this workflow:

1. Logs the booking in a Google Sheet (calendar, time, status)
2. Sends you a Telegram message with the details

```
GHL workflow (Customer Booked Appointment)
        │  Webhook (POST) + Custom Data
        ▼
n8n: GHL Webhook → Clean Up ─┬─► Add Row to Google Sheet (tab: Appointments)
                             └─► Telegram Alert
```

## What you need

Same as template 01: n8n with a public HTTPS URL, Google Sheets, a Telegram bot and chat ID (see template 01, step 2), and a GHL sub-account with at least one calendar.

## Setup

### 1. Prepare the Google Sheet

Add a tab named exactly **Appointments**. Put these headers in row 1, A1 to K1:

| A | B | C | D | E | F | G | H | I | J | K |
|---|---|---|---|---|---|---|---|---|---|---|
| logged_at | name | email | phone | calendar | appointment_title | start_time | timezone | status | project | contact_id |

### 2. Import the workflow into n8n

1. **Workflows → Create Workflow → ⋯ → Import from File** → `workflow.json`.
2. **Add Row to Google Sheet:** choose your Google credential, paste the sheet URL, check the tab is **Appointments**.
3. **Telegram Alert:** choose your Telegram credential and paste your chat ID.
4. **⋯ → Settings → Timezone:** set yours.
5. **Save**, then copy the **Production URL** from **GHL Webhook** (ends in `/webhook/ghl-appointment-booked`) and turn the workflow **Active**.

### 3. Create the GHL workflow

1. **Automation → Workflows → Create Workflow → Start from Scratch**.
2. **Trigger:** **Customer Booked Appointment** (or **Appointment Status**, status *Confirmed*). Add a filter for the calendar if you only want one.
3. **Action: Webhook**
   - **Method:** POST, **URL:** the n8n Production URL
   - **Custom Data**: add each key below. For the value, click the **tag icon** in the value box and pick the field from the list. That inserts the correct merge field for your account.

     | Key | Value: pick from the tag list |
     |---|---|
     | `calendar` | Appointment → Calendar name (or type the calendar name) |
     | `appointment_title` | Appointment → Title |
     | `start_time` | Appointment → Start Date/Time |
     | `timezone` | Appointment → Timezone |
     | `status` | Appointment → Status |
     | `project` | type your project name, for example `J` |

4. **Save → Publish**.

> Why Custom Data: GHL's raw appointment data is nested and can differ between accounts. Sending the fields as Custom Data gives the workflow the same names every time.

### 4. Test it

1. Book a test appointment on that calendar.
2. n8n **Executions** shows a green run, the **Appointments** tab has a new row, and Telegram shows the booking.
3. Delete the test appointment in GHL afterwards.

## Troubleshooting

- **start_time or calendar is empty:** in the GHL Webhook action, re-pick that value from the tag list. Then check what arrived in n8n under **GHL Webhook → body → customData**.
- **Wrong column / new column:** fix the row 1 header spelling, then click **Refresh** on the columns in the sheet node.
- **Runs twice per booking:** you have two GHL workflows sending to the same URL, or both a booking and a status trigger. Keep one.

## License

MIT
