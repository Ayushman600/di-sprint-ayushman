# Sri Lakshmi Fabricators — Automated Order-to-Cash Pipeline (n8n + AI)

An end-to-end AI automation workflow built for **Sri Lakshmi Fabricators** (a 12-person sheet-metal workshop in Mysuru) to eliminate manual order re-entry, speed up quotations, and compress a **9.0-day order-to-cash cycle** down to **under 2 days**.

## Live Links & Deliverables
* **Live Order Intake Form (n8n Production):** https://di-sprint-ayushman.app.n8n.cloud/form/f68ab6bc-219e-4a00-a9f9-5eedcd7140d9
* **Live Order & Invoice Tracker (Google Sheets):** https://docs.google.com/spreadsheets/d/120dA_NFTeDPxlrzkLpe5TAEK7KKjRTK64mF09rAdTJ4/edit?gid=0#gid=0
* **Workflow Export JSON:** [`sri-lakshmi-order-to-cash.json`](./sri-lakshmi-order-to-cash.json)
* **Pitch Deck PDF:** [`pitch.pdf`](./pitch.pdf)
* **5-Minute Loom Walkthrough:** https://www.loom.com/share/82bb7820405d4b34beced264d41948f9

## Client Impact & ROI Calculation (Before vs. After)
* **Order-to-Cash Cycle Time:** **9.0 days $\rightarrow$ 1.8 days** (**7.2 days saved per order**, an **80% reduction** in cash collection delay).
  * *Breakdown:* Order logging & quoting drops from `1.5 days` to `< 1 minute` (instant AI extraction + price lookup); invoice generation & payment reminder drops from `2.5 days post-dispatch` to `instant + 24-hr auto-reminder`.
* **Owner & Staff Time Saved:** **~40 hours/month saved** (**~10 hours/week**).
  * *Calculation:* `100 orders/month` $\times$ `25 minutes/order` spent manually reading WhatsApp chats, calculating quotes, writing invoices, and chasing payments = `2,500 minutes/month` (**41.7 hours/month**) before automation vs. `~2 minutes` exception review only on flagged (`NEEDS_REVIEW`) orders (`~3.3 hours/month` after).
* **Working Capital Unlocked:** Faster collection across `~100 orders/month` (avg. order value `₹12,000` = `₹12,00,000/month` revenue) frees up **~₹2.88 Lakhs** in cash flow previously locked in the 7.2-day delay (`₹12,00,000 × 7.2 / 30 days`).

## How the Workflow Works (12 Nodes)
1. **Order Intake Form (`Order Intake Form`):** Captures unstructured WhatsApp or phone order messages.
2. **AI Order Extractor (`AI Order Extractor (Groq)`):** Uses Groq (`openai/gpt-oss-20b`) with strict JSON schema extraction to parse `customer_name`, `item`, `quantity`, `delivery_date`, and `is_clear`.
3. **Quote & Guardrail Engine (`Calculate Quote & Validate`):** Matches items against the `Price_Master` catalog (MS brackets, SS sheets, MS angles, etc.) and flags vague or incomplete requests (`NEEDS_REVIEW`) instead of hallucinating values.
4. **Smart Routing (`Is Order Clear?`):**
   * **Confirmed Path:** Logs the quoted order into the `orders` tab with `Status = Confirmed`.
   * **Review Path:** Flags ambiguous orders (e.g., *"same as last month"* or missing client names) in the `orders` tab with `Status = NEEDS_REVIEW` for Ramesh's verification.
5. **Dispatch-to-Invoice Automation (`Watch Order Status Updates`):** Polls the `orders` sheet every minute; when a row status changes to `Dispatched`, it automatically generates an invoice ID (`INV-SLF-...`), logs it to the `Invoices` tab, and schedules a 24-hour payment reminder.

## Setup Instructions
1. Import [`sri-lakshmi-order-to-cash.json`](./sri-lakshmi-order-to-cash.json) into n8n Cloud.
2. Replace `YOUR_GROQ_API_KEY` in the **AI Order Extractor (Groq)** HTTP Request header with your Groq API key.
3. Connect your Google Sheets OAuth2 credential to all four Google Sheets nodes pointing to `Sri_Lakshmi_Orders` (`orders` and `Invoices` tabs).
4. Click **Publish** to activate the production form and status watcher.
