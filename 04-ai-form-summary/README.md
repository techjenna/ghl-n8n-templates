# 04 · GHL Form Submitted → AI Summary (free) → Google Sheets + Telegram

When someone submits an application or intake form in GoHighLevel, this workflow:

1. Sends their answers to Google Gemini (free tier) for a 2-sentence summary and a **High / Medium / Low** priority
2. Logs the summary in a **Form Summaries** tab
3. Sends you the summary on Telegram, so you know who to call first

```
GHL workflow (Form Submitted)
        │  Webhook (POST)
        ▼
n8n: GHL Webhook → Clean Up → AI Summary → Split Summary ─┬─► Add Row to Google Sheet (tab: Form Summaries)
                                                          └─► Telegram Alert
```

## What you need

- Everything from template 01
- A free **Google Gemini API key**: go to **aistudio.google.com** → **Get API key** → **Create API key**. No card needed. The free tier is far more than a small business's form volume.

## Setup

### 1. Prepare the Google Sheet

Add a tab named exactly **Form Summaries**. Row 1 headers, A1 to H1:

| A | B | C | D | E | F | G | H |
|---|---|---|---|---|---|---|---|
| date | name | email | phone | form | summary | priority | contact_id |

### 2. Import the workflow into n8n

1. **Import from File** → `workflow.json`.
2. Open **AI Summary**:
   - **Credential:** create a **Google Gemini (PaLM) API** credential. Paste your API key; leave the Host as it is.
   - **Model:** leave `models/gemini-3.5-flash-lite` (fast, free tier). Older models like `gemini-2.5-flash-lite` are not available to new API keys.
   - The instructions (prompt) are already written. You can edit the system message to match your business.
3. **Add Row to Google Sheet:** credential, sheet URL, tab **Form Summaries**.
4. **Telegram Alert:** credential and chat ID.
5. **⋯ → Settings → Timezone:** set yours.
6. **Save**, copy the **Production URL** (ends in `/webhook/ghl-form-summary`), and turn the workflow **Active**.

### 3. Create the GHL workflow

1. **Create Workflow → Start from Scratch**.
2. **Trigger:** **Form Submitted** → pick the form (or a **Survey Submitted** trigger for surveys).
3. **Action: Webhook** → POST → n8n Production URL.
4. **Custom Data** (recommended):

   | Key | Value |
   |---|---|
   | `form_name` | type the form's name, for example `Done-For-You Application` |
   | `answers` | type each question and insert its answer with the tag icon, one per line, for example: `What do you sell? {{contact.what_do_you_sell}}` |

   If you skip `answers`, the workflow sends everything GHL received to the AI instead. That works, but it's noisier.
5. **Save → Publish**.

### 4. Test it

1. Fill in the form with realistic test answers.
2. n8n **Executions** → green run. Click **AI Summary** to see the AI's reply.
3. The **Form Summaries** tab has the summary and priority, and Telegram shows the message.

## Troubleshooting

- **AI Summary error 400 / 403:** the API key is wrong, or was created in a project with the Gemini API turned off. Create a new key in AI Studio.
- **"Model is no longer available":** Google retired that model. Open **AI Summary** and change the Model ID to the one named in the error.
- **Error 429:** you hit the free tier's per-minute limit. It resets on its own; the run can be retried from **Executions**.
- **summary is empty but the AI replied:** the reply didn't follow the `SUMMARY:` / `PRIORITY:` format. Keep those two words in the system message.
- **Want OpenAI instead?** Replace **AI Summary** with the **OpenAI → Message a Model** node. **Split Summary** already reads its output too.

## Privacy note

Form answers are sent to Google for summarising. On Gemini's free tier, Google may use the content to improve its products. Mention AI processing in your privacy policy, and don't use this on forms that collect sensitive data (health, IDs, payment details).

## License

MIT
