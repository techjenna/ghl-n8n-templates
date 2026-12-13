# 03 · GHL No-Show → Sheet + Telegram + Next-Day Reminder

When an appointment is marked **No Show** in GoHighLevel, this workflow:

1. Logs it in a **No-shows** tab, with a `followed_up` column you tick off
2. Sends you a Telegram alert right away with the rebook link
3. Waits one day and sends a Telegram reminder to follow up

```
GHL workflow (Appointment Status → No Show)
        │  Webhook (POST) + Custom Data
        ▼
n8n: GHL Webhook → Clean Up ─┬─► Add Row to Google Sheet (tab: No-shows)
                             └─► Telegram Alert → Wait 1 Day → Telegram Reminder
```

## What you need

Same as template 01. Your n8n must stay running for the 1-day wait. Self-hosted on a VPS or n8n Cloud is fine; a laptop that sleeps is not.

## Setup

### 1. Prepare the Google Sheet

Add a tab named exactly **No-shows**. Row 1 headers, A1 to J1:

| A | B | C | D | E | F | G | H | I | J |
|---|---|---|---|---|---|---|---|---|---|
| logged_at | name | email | phone | calendar | missed_time | rebook_link | project | contact_id | followed_up |

The workflow writes `no` in **followed_up**. Change it to `yes` when you've reached the person.
Tip: select column J → **Data → Data validation → Dropdown** with `no` and `yes` so it's one click.

### 2. Import the workflow into n8n

1. **Import from File** → `workflow.json`.
2. **Add Row to Google Sheet:** credential, sheet URL, tab **No-shows**.
3. **Telegram Alert** and **Telegram Reminder:** set the credential and chat ID in **both** nodes.
4. Want a different delay? Open **Wait 1 Day** and change the amount and unit (for example 4 hours).
5. **⋯ → Settings → Timezone:** set yours.
6. **Save**, copy the **Production URL** (ends in `/webhook/ghl-no-show`), and turn the workflow **Active**.

### 3. Create the GHL workflow

1. **Create Workflow → Start from Scratch**.
2. **Trigger:** **Appointment Status** → filter **Status is No Show**. Add a calendar filter if needed.
3. **Action: Webhook** → POST → n8n Production URL. **Custom Data**, using the tag icon to pick each value:

   | Key | Value: pick from the tag list |
   |---|---|
   | `calendar` | Appointment → Calendar name |
   | `start_time` | Appointment → Start Date/Time |
   | `rebook_link` | Appointment → Reschedule link (or paste your booking page URL) |
   | `project` | your project name |

4. **Save → Publish**.

### 4. Test it

1. Book a test appointment, then open it in GHL and set the status to **No Show**.
2. You get the Telegram alert now, and a row appears with `followed_up = no`.
3. To test the reminder without waiting a day, temporarily set **Wait 1 Day** to 1 minute, then set it back.

## Troubleshooting

- **No reminder the next day:** n8n must be running the whole time, and the workflow must stay **Active**. Waiting runs show under **Executions** with the status *Waiting*.
- **rebook_link is empty:** pick the reschedule link from the tag list, or type your booking page URL as the value.

## License

MIT
