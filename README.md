# di-sprint-ayushman
AI-powered order-to-cash automation agent.
# Sri Lakshmi Fabricators — Automated Order-to-Cash Pipeline

**Track:** Automation & Agents (n8n)  
**Author:** Ayushman Singh  
**Live Demo Link:** `[Insert your n8n Form URL or View-Only Google Sheet URL here]`

---

## 1. The Client Problem
Sri Lakshmi Fabricators is a 12-person sheet-metal workshop in Mysuru handling ~25 orders/week (~100 orders/month) from 40 regular B2B customers via phone and WhatsApp. Currently, manual handoffs create a **9.0-day order-to-cash cycle**:
- Orders are written in a paper notebook and typed into Excel the next day (**1.5 days**).
- Quotations and confirmations go out manually a day later (**1.0 day**).
- Post-production invoices wait until the accountant has free time (**1.5 days**).
- Payment follow-ups only happen after invoices become overdue (**2.0 days**).

---

## 2. What I Built
An end-to-end **n8n automation workflow** backed by **Google Sheets** and an **LLM extraction agent**:
1. **Order Intake (Webhook / n8n Form):** Captures incoming customer order messages (mimicking WhatsApp/phone intake).
2. **AI Parsing & Confidence Gate:** Extracts `customer_name`, `item`, `quantity`, `delivery_date`, and `missing_fields`.
   - **Clear Orders:** Automatically logs to the `Orders` tab in Google Sheets, calculates estimated quote total from a `Price_Master` tab, and sends an instant confirmation message.
   - **Unclear / Ambiguous Orders (Human-in-the-Loop):** Messages missing critical info (e.g., *"Pls send same as last month order, 50 nos."* with no item name, or *"Need quote for 10 SS sheets 2mm, urgent"* with no customer name) are flagged `NEEDS_REVIEW` and routed to Ramesh instead of guessing.
3. **Dispatch-to-Invoice Trigger:** When an order's status in Google Sheets is updated to `Dispatched`, n8n automatically generates an itemized invoice record and triggers a payment reminder sequence.

---

## 3. Before & After Impact (Numbers & Working)

### Order-to-Cash Cycle Time (Per Order)
| Process Step | Before (Days) | After (Days) | Days Saved | How |
| :--- | :---: | :---: | :---: | :--- |
| Order capture & logging | 1.5 | 0.05 (~1 hr) | **1.45** | Instant AI parsing into Google Sheets |
| Quotation & confirmation | 1.0 | 0.05 (~1 hr) | **0.95** | Automated quote lookup & reply |
| Production *(out of scope)* | 3.0 | 3.00 | **0.00** | Unchanged workshop fabrication |
| Invoice sent after dispatch | 1.5 | 0.10 (~2 hrs) | **1.40** | Auto-triggered on `Dispatched` status |
| Payment received after invoice | 2.0 | 1.00 | **1.00** | Instant invoice + automated reminders |
| **Total Order-to-Cash** | **9.0 days** | **4.20 days** | **4.80 days** | **53.3% faster cash conversion** |

### Monthly Admin Hours Saved (at 100 orders/month)
- **Before:** ~25 mins/order across notebook entry, Excel re-entry, manual WhatsApp quote, invoice typing, and payment chasing = $100 \times 25\text{ mins} = 2,500\text{ mins}$ (**41.7 hours/month**).
- **After:** ~3 mins/order for exception review (`NEEDS_REVIEW`) and marking `Dispatched` = $100 \times 3\text{ mins} = 300\text{ mins}$ (**5.0 hours/month**).
- **Net Savings:** **36.7 hours/month** freed up for Ramesh and the accountant.

---

## 4. How to Use & Test
1. Open the **Live Form / Webhook Link** above.
2. Submit a standard order (e.g., `"Ramesh sir, 20 MS brackets 4 inch, need by Friday. Venkatesh Traders"`) and check the **Google Sheet**—it logs under `Confirmed` with an auto-generated quote.
3. Submit an incomplete order (e.g., `"Need quote for 10 SS sheets 2mm, urgent"`)—it routes to `NEEDS_REVIEW` for Ramesh without guessing missing details.
4. Change any confirmed order's status to `Dispatched` in the Google Sheet to trigger invoice generation and payment reminder logging.

---

## 5. Repository Contents
- `README.md` — Project overview, ROI math, and setup guide
- `sri_lakshmi_n8n_workflow.json` — Exported n8n workflow (ready to import)
- `pitch.pdf` — 3-slide client pitch deck

## 6. AI Tools Used
- **n8n AI Agent / LLM Node:** Structured entity extraction and ambiguity detection on incoming order text.
- **Gemini:** Architecture planning, ROI calculation verification, and documentation drafting.
