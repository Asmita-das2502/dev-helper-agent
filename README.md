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

### kestra workflow

![Kestra Workflow](screenshots/01-kestra-workflow.png)

### Kestra Workflow topology

![Kestra Workflow topology](screenshots/04-topology.png)

### Real-Time Gmail Trigger Running log

![Gmail Trigger](screenshots/02-emails-logs.png)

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
```

## ⚙️ Setup Instructions

These steps are provided for reproducibility and transparency.  
Judges are not required to run the project locally.

---

### 1️⃣ Prerequisites

- Docker installed on your system
- Gmail account with IMAP enabled
- Google Gemini API key

---

### 2️⃣ Run Kestra Locally

```bash
docker run --pull=always --rm -it \
 -p 8080:8080 \
 --user=root \
 -v /var/run/docker.sock:/var/run/docker.sock \
 -v /tmp:/tmp \
 kestra/kestra:latest server local

```

### 3️⃣ Configure Secrets in Kestra

- Add the following secrets in Kestra UI:
  GMAIL_USERNAME
- GMAIL_PASSWORD (App password recommended)
- GIMINI (Google Gemini API key)

### 4️⃣ Import Workflow

- Upload the provided Kestra YAML workflow
- Enable the IMAP trigger

### ▶️ Usage

- This project helps organize emails based on priority and automatically converts long emails into short, meaningful summaries.
- It allows users to quickly understand the context of an email without reading the entire content, saving time and effort.
