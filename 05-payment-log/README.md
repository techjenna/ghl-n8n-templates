# 05 · GHL Payment Received → Google Sheets + Telegram Alert

Every time a payment comes through GoHighLevel (order forms, payment links, invoices), this workflow:

1. Logs it in a **Payments** tab: product, amount, currency, status
2. Sends you a Telegram "💸 Payment received" message

```
GHL workflow (Payment Received / Order Submitted)
        │  Webhook (POST) + Custom Data
        ▼
n8n: GHL Webhook → Clean Up ─┬─► Add Row to Google Sheet (tab: Payments)
                             └─► Telegram Alert
```

Works with any payment provider connected to GHL (Stripe, PayPal, Whop, etc.), because the trigger comes from GHL.

## What you need

Same as template 01.

## Setup

### 1. Prepare the Google Sheet

Add a tab named exactly **Payments**. Row 1 headers, A1 to J1:

| A | B | C | D | E | F | G | H | I | J |
|---|---|---|---|---|---|---|---|---|---|
| date | name | email | product | amount | currency | payment_status | transaction_id | project | contact_id |

Tip: format column E as **Number** so you can total it with `=SUM(E:E)`.

### 2. Import the workflow into n8n

1. **Import from File** → `workflow.json`.
2. **Add Row to Google Sheet:** credential, sheet URL, tab **Payments**.
3. **Telegram Alert:** credential and chat ID.
4. **⋯ → Settings → Timezone:** set yours.
5. **Save**, copy the **Production URL** (ends in `/webhook/ghl-payment`), and turn the workflow **Active**.

### 3. Create the GHL workflow

1. **Create Workflow → Start from Scratch**.
2. **Trigger:** **Payment Received** (or **Order Submitted** for funnel order forms). Add a product filter if you only want some products.
3. **Action: Webhook** → POST → n8n Production URL. **Custom Data**, using the tag icon to pick each value:

   | Key | Value: pick from the tag list |
   |---|---|
   | `product` | Payment / Order → Product name |
   | `amount` | Payment / Order → Total amount |
   | `currency` | Payment / Order → Currency (or type `PHP` / `USD`) |
   | `payment_status` | Payment → Status |
   | `transaction_id` | Payment → Transaction / Order ID |
   | `project` | your project name |

4. **Save → Publish**.

### 4. Test it

GHL test-mode payments still fire the trigger, so use test mode if your provider has it. If it doesn't, make a very cheap real purchase, then refund it.
Check n8n **Executions**, the **Payments** tab and Telegram.

## Troubleshooting

- **amount or product is empty:** the merge field names differ by trigger. Re-pick them from the tag list for the trigger you used, then check **GHL Webhook → body → customData** in the n8n run.
- **Two rows per sale:** you have both a Payment Received and an Order Submitted workflow sending here. Keep one.

## License

MIT
