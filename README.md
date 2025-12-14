# 📩 AI Email Summarizer using Kestra

## 🚀 Overview

This project is a **real-time AI-powered email summarizer** built using **Kestra** and its built-in **AI Agent**.  
It automatically monitors a Gmail inbox and, whenever a new email arrives, extracts structured information such as:

- Sender
- Task title
- Due date (if available)
- Priority (normal / high)
- A short 2–3 sentence summary

The goal is to reduce email overload and help users quickly identify actionable tasks from incoming emails.

---

## 🧠 Technologies Used

- **Kestra** – Workflow orchestration & automation
- **Kestra AI Agent** – Intelligent email understanding
- **Google Gemini (2.5 Flash)** – LLM for summarization
- **Gmail IMAP** – Real-time email trigger
- **Docker** – Running Kestra locally

---

## ⚙️ How It Works

1. Kestra continuously listens to a Gmail inbox using an **IMAP RealTimeTrigger**.
2. When a new email arrives:
   - Email metadata (sender, subject, date, body) is passed to the AI Agent.
3. The AI Agent:
   - Identifies the sender
   - Generates a concise task title
   - Extracts a due date if mentioned
   - Assigns priority based on urgency
   - Produces a short, clear summary
4. The structured JSON output is logged inside Kestra for inspection.

---

## 📸 Screenshots

### Kestra Workflow topology

![Kestra Workflow](screenshots/04-topology.png)

### Real-Time Gmail Trigger Running log

![Gmail Trigger](screenshots/02-email-logs.png)

---

## 📄 Sample Output

```json
{
  "from": "LinkedIn",
  "title": "People to Follow",
  "due_date": null,
  "priority": "normal",
  "summary": "This email suggests recommended professionals to follow on LinkedIn to improve the user's feed and networking opportunities."
}

##  🛠 Running the Workflow (High-Level)

This project runs as a Kestra workflow.

High-level steps:
1. Run Kestra locally using Docker.
2. Open the Kestra UI at `http://localhost:8080`.
3. Configure required secrets (Gmail IMAP credentials and Gemini API key).
4. Import the provided workflow YAML file.
5. Enable the trigger and send a test email to observe the AI-generated summary.

The demo video and screenshots show the workflow running successfully.


## ✨ Future Improvements

Store summaries in Google Sheets or a database

Add a simple frontend dashboard

Priority-based notifications

Multi-email batch processing
```
