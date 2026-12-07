# 📦 AI Customer Order Support (n8n)

![AI Customer Order Support banner](customer-support-banner.jpg)

An automated customer support system for an online store. When a customer submits a support form, the workflow figures out what they need, then either **emails them their order status** or **logs their issue as a ticket**, with each reply written by AI.

Built with **n8n**, a **Groq LLM**, **Google Sheets** and **Gmail**.

---

## ✨ What it does

- 📥 **Watches a support form** (Google Sheets) for new submissions
- 🔀 **Routes each request** by type: order status question or problem/complaint
- 🔎 **Order status:** looks up the order in the orders sheet, writes a friendly status email with AI, and sends it with Gmail
- 🎫 **Issue / complaint:** logs a ticket in the issues sheet, writes an acknowledgment email with AI, and sends it with Gmail
- ⚡ Customers get a personal reply in seconds, with no manual work for the store team

## 🔄 How it works

```
New form submission (Google Sheets trigger)
      │
      ▼
Route query type (IF)
  ├── Order status → Fetch order details → AI drafts status email → Send with Gmail
  └── Issue        → Log ticket in issue sheet → AI drafts acknowledgment → Send with Gmail
```

### 🧩 Workflow in n8n

![AI Customer Order Support n8n workflow](customer-support-workflow.png)

## 🛠️ Tech Stack

| Tool | Used for |
|---|---|
| n8n | Workflow automation |
| Groq (LLM) | Writing personalized emails |
| Google Sheets | Form responses, orders and support tickets |
| Gmail | Sending replies to customers |

## 🚀 How to use

1. Import `workflow.json` into n8n (**Workflows → Import from file**).
2. Add your own credentials: Google Sheets, Gmail, Groq.
3. Replace `YOUR_SHEET_ID` placeholders with your own form, orders and issues sheets.
4. Activate the workflow.

> 🔒 All credentials, sheet IDs and email addresses have been removed from this file.

---

Built by **[Zunaiba Sheikh](https://github.com/zunaibasultana567-stack)** · [Portfolio](https://zunaiba-portfolio-new.vercel.app) · [LinkedIn](https://www.linkedin.com/in/zunaiba-sheikh)
