# AI Lead Qualifier Agent (n8n)

An AI agent built in **n8n** that qualifies incoming leads automatically, scores them as **HOT, WARM or COLD** by budget, records everything in **Google Sheets**, and emails each lead a personalised plan through **Gmail**, all within about a minute of form submission.

## The Problem

Small businesses lose leads because replies are slow and manual. Someone has to read each enquiry, judge how serious it is, and write a reply by hand. This workflow does all of that automatically, 24/7.

## Results

| | Manual process | With this workflow |
|---|---|---|
| Time per lead | ~5-10 minutes (read, judge, write reply) | Under 1 minute, no human effort |
| Lead priority | Judged by hand, inconsistent | Consistent HOT / WARM / COLD score |
| Record keeping | Copied into a sheet by hand | Updated automatically |
| Estimated saving | | ~4-8 hours per month at 50 leads |

> The manual time is my estimate for one lead handled by hand. The workflow time is what I observed in test runs.

## Workflow Screenshots

![Workflow](Screenshots/workflow_automation.png)

![Form](Screenshots/form.png)

![Leads Sheet](Screenshots/leads-sheet.png)

> Update these file names to match the images in the `Screenshots` folder.

## How It Works

1. A prospect fills in the **"Book a Free Consultation"** Google Form.
2. The response lands in Google Sheets, which **triggers** the n8n workflow (Google Sheets trigger, event: row added).
3. An **AI Agent** using the **Google Gemini** chat model reads the lead's details. A role-based prompt with clear rules classifies the lead by budget.
4. A **Structured Output Parser** forces the model to return clean **JSON** (lead score and reply text), so the output is predictable and easy to store.
5. The lead score and AI-written reply are written back to the Google Sheet.
6. **Gmail** sends the lead a personalised plan based on their service need and budget.

```
Google Form
    |
    v
Google Sheets (new row)    <- Trigger: rowAdded
    |
    v
AI Leads Qualifier (AI Agent)
    |-- Chat Model: Google Gemini
    |-- Output Parser: Structured Output Parser (JSON)
    |
    v
Google Sheets (update row: Lead Score + AI Reply)
    |
    v
Gmail (send personalised plan)
```

## Lead Scoring Logic

| Category | Estimated Budget (example) | Meaning |
|----------|----------------------------|---------|
| HOT  | 25,000 - 50,000 and above | High value, follow up first |
| WARM | 5,000 - 25,000 | Promising, nurture |
| COLD | Below 5,000 | Low priority |

The ranges are defined in the AI Agent's system prompt and can be changed to match any business's pricing.

## Skills Demonstrated

- Event-driven automation with **triggers** (Google Sheets trigger)
- **AI agents** in n8n with a chat model and structured output
- **Prompt engineering**: role-based rules, delimiters, structured output, few-shot examples
- Reliable LLM output using a **JSON schema**
- Data flow across Google Forms, Sheets and Gmail

## Tech Stack

| Tool | Purpose |
|------|---------|
| n8n | Workflow automation |
| Google Forms | Lead capture |
| Google Sheets | Trigger, lead database, records |
| Google Gemini | Lead qualification and reply writing |
| Structured Output Parser | JSON response format |
| Gmail | Sends the plan to each lead |

## Data Captured

**From the form:** Full Name, Phone Number, Email, Service Needed, Estimated Budget, Business Name

**Added by the workflow:** Lead Score (HOT / WARM / COLD), AI Reply

## Setup

1. Create the Google Form and link it to a Google Sheet. Add `Lead Score` and `AI Reply` columns.
2. In n8n, import `AI Lead generation.json` (**Workflows > Import from File**).
3. Connect your credentials: Google Sheets (OAuth2), Google Gemini (API key), Gmail (OAuth2).
4. Set your Sheet and tab in the trigger and update nodes, and map the Gmail node (To = lead email, Message = AI reply).
5. Activate the workflow.

## Repository Contents

```
AI Lead generation.json    exported n8n workflow
Screenshots/               workflow, form and sheet screenshots
README.md
```

## Future Improvements

- Prevent duplicate rows from triggering the workflow twice
- Add an Error Trigger that alerts me when a run fails
- Instant WhatsApp or Slack alert for HOT leads
- Follow-up email sequence for WARM leads
- Dashboard of lead counts by category

## Author

**Hariesh Periya Prabhu E.**
AI Agent & Automation Developer | n8n | LLM Integration | RAG | Pinecone | Voice AI | No-Code Automation
