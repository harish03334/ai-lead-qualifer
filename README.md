# AI Lead Qualifier Agent (n8n)

An AI agent built in **n8n** that automatically qualifies incoming leads, scores them as **HOT, WARM or COLD** based on their budget, records everything in **Google Sheets**, and emails each lead a personalised plan through **Gmail**, all within about a minute of form submission.

---

## What It Does

1. A prospect fills in the **"Book a Free Consultation"** Google Form.
2. The response lands in Google Sheets and triggers the n8n workflow.
3. An **AI Agent** (Google Gemini chat model) reads the lead details and classifies the lead by budget.
4. A **Structured Output Parser** forces the AI to return clean JSON (lead score and reply text), so the result is predictable and easy to store.
5. The lead score and AI-written reply are saved back into the Google Sheet.
6. **Gmail** sends the lead a personalised plan based on their service need and budget.

---

## Workflow Overview

```
Google Form
    │
    ▼
Google Sheets (new row)
    │  Trigger: rowAdded
    ▼
AI Leads Qualifier (AI Agent)
    ├── Chat Model: Google Gemini
    └── Output Parser: Structured Output Parser (JSON)
    │
    ▼
Google Sheets (update row: Lead Score + AI Reply)
    │
    ▼
Gmail (send personalised plan)
```

---

## Lead Scoring Logic

Leads are categorised by their **Estimated Budget**:

| Category | Budget Range (example) | Meaning |
|----------|------------------------|---------|
| HOT  | 25,000 - 50,000 and above | High-value lead, follow up first |
| WARM | 5,000 - 25,000            | Promising lead, nurture |
| COLD | Below 5,000               | Low priority |

> Adjust these ranges in the AI Agent's system prompt to match your own pricing.

---

## Tech Stack

| Tool | Purpose |
|------|---------|
| **n8n** | Workflow automation platform |
| **Google Forms** | Lead capture |
| **Google Sheets** | Trigger, lead database and record keeping |
| **Google Gemini** (chat model) | Lead qualification and reply writing |
| **Structured Output Parser** | Enforces a JSON response format |
| **Gmail** | Sends the plan to each lead |

---

## Data Captured

**Form fields:** Full Name, Phone Number, Email, Service Needed, Estimated Budget, Business Name

**Added by the AI workflow:** Lead Score (HOT / WARM / COLD), AI Reply

---

## Example Output

| Full Name | Service Needed | Estimated Budget | Business | Lead Score |
|-----------|----------------|------------------|----------|------------|
| Lead A | Workflow Automation | 25000 - 50000 | Example Industries | HOT |
| Lead B | Workflow Automation | 5000 - 25000 | Sample Co. | WARM |

---

## Setup Guide

### 1. Google Form and Sheet
- Create a Google Form with the fields above.
- Link it to a Google Sheet (responses go into a `Form_Responses` tab).
- Add columns `Lead Score` and `AI Reply` for the workflow to fill in.

### 2. Import the workflow into n8n
- Open n8n, create a new workflow, then choose **Import from File** and select `workflow.json`.

### 3. Connect credentials
- **Google Sheets**: OAuth2 credential for the trigger and update nodes.
- **Google Gemini**: API key from Google AI Studio.
- **Gmail**: OAuth2 credential for sending emails.

### 4. Configure the nodes
- Set the Google Sheet and tab in the trigger node (event: *Row Added*).
- Paste your scoring rules into the AI Agent prompt.
- Define the JSON schema in the Structured Output Parser (for example `lead_score` and `reply`).
- Map the update node to match rows and write Lead Score and AI Reply.
- Map the Gmail node: *To* = lead email, *Subject* and *Message* = AI reply.

### 5. Publish
- Activate the workflow so it runs automatically on every new form submission.

---

## Project Structure

```
ai-lead-qualifier/
├── README.md
├── workflow.json
└── screenshots/
    ├── workflow.png
    ├── form.png
    └── leads-sheet.png
```

---

## Key Learnings

- Building AI agents in n8n with a chat model and output parser
- Using structured JSON output to make LLM responses reliable
- Connecting Google Sheets triggers to multi-step automations
- Automating lead follow-up end to end without writing code

---

## Future Improvements

- Prevent duplicate rows from triggering the workflow twice
- Send an instant WhatsApp or Slack alert for HOT leads
- Add a follow-up email sequence for WARM leads
- Build a dashboard of lead counts by category
- Add a booking link for consultation calls

---

## Author

**Hariesh Periya Prabhu E.**
AI Agent Developer (No-Code) | n8n | LLMs | Automation

---

*Note: Remove API keys and personal data from `workflow.json` and screenshots before publishing.*
