# Automated Lead Management with Make.com

An AI-powered automation system built in **Make.com**. It collects calendar events, emails and leads into a **Supabase** database, then lets anyone ask plain-English questions like *"What meetings do I have?"* or *"Show me my latest leads"* and get a clear answer written by an AI model.

> **Built by Zayan, VA and Make.com Automation**
> Portfolio: [zayan-assist.netlify.app](https://zayan-assist.netlify.app)

---

## Demo

| Orchestrator (answers questions) | Integration (collects data) |
|---|---|
| ![Orchestrator scenario](screenshots/make-head.png) | ![Integration scenario](screenshots/integration.png) |

**Video walkthrough:** [Watch the explanation](https://youtu.be/YOUR_VIDEO_LINK)

---

## The problem

Business information is scattered. Meetings live in Google Calendar, messages in Gmail, and leads in a spreadsheet. Finding one answer means opening three tools.

## The solution

Two connected Make.com scenarios:

1. **Integration scenario** collects data from Google Calendar, Gmail and Google Sheets and stores it in Supabase.
2. **Orchestrator scenario (`make (head)`)** receives a question through a webhook, works out which data it needs, fetches it from Supabase, and has an AI model reply in plain language.

---

## Architecture

```mermaid
flowchart LR
    subgraph Collect["Scenario 1: Integration"]
        GC[Google Calendar] --> DB[(Supabase)]
        GM[Gmail] --> DB
        GS[Google Sheets] --> DB
    end

    subgraph Answer["Scenario 2: Orchestrator (make head)"]
        W[Webhook<br/>receives question] --> R{Router<br/>keyword check}
        R -->|meeting| C[Search calendar_events]
        R -->|mail| E[Search emails]
        R -->|lead| L[Search leads]
        C --> A[Text Aggregator]
        E --> A
        L --> A
        A --> AI[Groq AI model]
        AI --> RES[Webhook Response]
    end

    DB -.-> C
    DB -.-> E
    DB -.-> L
```

### Scenario 1: Integration (`integration-calendar-supabase-gmail.json`)

| Source | Destination table | Fields stored |
|---|---|---|
| Google Calendar (watch new events) | `calendar_events` | title, start time, end time |
| Gmail (inbox search) | `emails` | sender, subject, urgent flag |
| Google Sheets (lead list) | `leads` | name, status, last contact |

> **Note:** The Calendar to Supabase route is fully linked. The Gmail and Google Sheets modules are included in the blueprint but may need to be linked to a trigger in the Make editor before they run.

### Scenario 2: Orchestrator (`make-head.json`)

1. **Webhook** receives a JSON request containing a `question`.
2. **Router** checks the question for a keyword and picks a route:
   - contains `meeting` → search `calendar_events`
   - contains `mail` → search `emails`
   - contains `lead` → search `leads`
3. **Supabase** returns up to 10 matching rows.
4. **Text Aggregator** merges the rows into one text block.
5. **Groq (Qwen model)** turns that text into a readable answer.
6. **Webhook Response** returns the answer to the caller, with CORS enabled so a website can call it.

---

## Tech stack

| Tool | Purpose |
|---|---|
| [Make.com](https://www.make.com) | Workflow automation |
| [Supabase](https://supabase.com) | Database |
| [Groq](https://groq.com) | AI model (Qwen) |
| Google Calendar, Gmail, Google Sheets | Data sources |
| Webhooks | Connecting the automation to a website or app |

---

## Repository contents

```
.
├── make-head.json                              # Orchestrator blueprint
├── integration-calendar-supabase-gmail.json    # Integration blueprint
├── screenshots/
│   ├── make-head.png
│   └── integration.png
└── README.md
```

---

## Setup

### 1. Create the Supabase tables

| Table | Columns |
|---|---|
| `calendar_events` | `id`, `created_at`, `title`, `Naam: start_time`, `end_time` |
| `emails` | `id`, `created_at`, `sender`, `subject`, `is_urgent` (boolean) |
| `leads` | `id`, `created_at`, `name`, `status`, `last_contact` |

All text columns use the `text` type. The start time column is called `Naam: start_time` in the blueprints. If you rename it to `start_time` in Supabase, update the mapping in both scenarios to match.

### 2. Import the blueprints

1. In Make, create a new scenario.
2. Click the **...** menu at the bottom, then **Import Blueprint**.
3. Select a `.json` file from this repo.
4. Repeat for the second blueprint.

### 3. Reconnect your accounts

Blueprints do not contain credentials. After importing, open each module and connect your own accounts:

- Supabase
- Groq (create an API key in the Groq console)
- Google Calendar, Gmail and Google Sheets
- Replace the placeholders `YOUR_CALENDAR_EMAIL` and `YOUR_SPREADSHEET_ID` with your own values

### 4. Create the webhook

In the orchestrator scenario, open the Webhook module, click **Add**, and copy the webhook URL it generates.

---

## Usage

Send a POST request to your webhook URL:

```bash
curl -X POST "YOUR_WEBHOOK_URL" \
  -H "Content-Type: application/json" \
  -d '{"question": "show me my latest leads"}'
```

Example questions:

| Question | Route used |
|---|---|
| "What meetings do I have?" | Calendar |
| "Any new mail?" | Email |
| "Show me my leads" | Leads |

The response is a plain-language answer written by the AI model.

---

## Security notes

- Credentials are **not** stored in the blueprints. Connection IDs, emails and sheet IDs were removed before publishing.
- Keep your **webhook URL private**. Anyone who has it can trigger the scenario.
- The response header uses `Access-Control-Allow-Origin: *`. For production, restrict it to your own domain and add a secret token check in the router.
- Never commit API keys or the Supabase service role key to this repo. Use only the public anon key on the frontend.

---

## Possible improvements

- Replace keyword routing with an AI classifier so questions do not need exact words
- Add a fallback route for questions that match no keyword
- Add authentication to the webhook
- Build a small chat page on the portfolio site that calls the webhook

---

## Author

**Zayan**, VA and Make.com Automation
Portfolio: [zayan-assist.netlify.app](https://zayan-assist.netlify.app)
GitHub: [@zayan123ahm](https://github.com/zayan123ahm)
