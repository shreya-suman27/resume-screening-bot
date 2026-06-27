# 🤖 AI Resume Screening Bot

An intelligent, fully automated resume screening system built with **n8n**, **Telegram Bot API**, **Google Gemini LLM**, **Google Sheets**, and **Gmail** — designed to eliminate manual resume screening for small companies.

---

## 📌 Problem Statement

HR teams at small companies manually read hundreds of resumes for every job opening — taking 3–5 hours of repetitive work per role. This bot reduces that to **zero manual effort**.

---

## ⚡ How It Works

1. HR sends a resume PDF to a Telegram bot
2. Bot automatically extracts text from the PDF
3. Extracted text + active Job Description are sent to Google Gemini LLM
4. Gemini scores the candidate and returns structured JSON
5. Bot instantly replies to HR on Telegram with full screening result
6. Result is logged to Google Sheets automatically
7. Based on score, candidate receives an interview invitation or rejection email via Gmail
8. Every evening at 8 PM, a ranked daily summary is sent to HR on Telegram

---

## 🏗️ System Architecture

```
HR uploads PDF via Telegram Bot
            ↓
     n8n Workflow Engine
            ↓
  Extract from File (PDF → Text)
            ↓
  Google Sheets (fetch active JD)
            ↓
  Google Gemini LLM (AI Scoring)
            ↓
  ┌─────────────────────────────┐
  │      Score Based Routing    │
  └─────────────────────────────┘
  Score 70+   →   Interview Email (Gmail)
  Score < 70  →   Rejection Email (Gmail)
            ↓
  Google Sheets (log result)
            ↓
  Daily Summary at 8 PM (Telegram)
```

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| n8n | Workflow orchestration and automation |
| Telegram Bot API | Conversational interface for HR |
| Google Gemini LLM | AI-powered resume scoring |
| Google Sheets | Lightweight database for logging |
| Gmail API | Automated email communication to candidates |

---

## ✨ Features

- ✅ **Instant Screening** — Resume scored in seconds using Gemini AI
- ✅ **Dynamic JD** — HR can update job description anytime by typing `JD:` in Telegram
- ✅ **AI Scoring** — Returns score out of 100, matched skills, missing skills, recommendation
- ✅ **Auto Email Routing** — Interview or rejection email sent automatically to candidate
- ✅ **Google Sheets Logging** — Every screening result permanently stored with metadata
- ✅ **Daily Summary** — Ranked candidate list sent every evening at 8 PM
- ✅ **Zero Manual Work** — End to end automation, no human intervention needed

---

## 📊 Google Sheets Schema

### Sheet 1 — Resume Screening Log

| Column | Description |
|---|---|
| Timestamp | When resume was screened |
| Candidate Name | Extracted by Gemini from resume |
| Email | Extracted by Gemini from resume |
| Score | 0–100 match score |
| Recommendation | Strong Match / Reject |
| Reason | Plain English explanation from Gemini |

### Sheet 2 — Job Description

| Column | Description |
|---|---|
| Timestamp | When JD was set |
| JD Text | Active job description used for screening |

---

## 📁 Repository Structure

```
resume-screening-bot/
│
├── workflows/
│   ├── workflow1_resume_screener.json
│   └── workflow2_daily_summary.json
│
└── README.md
```

---

## 🚀 Setup Guide

### Prerequisites

- n8n Cloud account — [n8n.cloud](https://n8n.cloud)
- Telegram Bot token — via [@BotFather](https://t.me/BotFather)
- Google Gemini API key — [aistudio.google.com](https://aistudio.google.com/apikey)
- Gmail account connected via OAuth2
- Google Sheets account

---

### Step 1 — Create Telegram Bot

1. Open Telegram and search `@BotFather`
2. Send `/newbot`
3. Follow prompts and copy the API token

### Step 2 — Get Gemini API Key

1. Go to [aistudio.google.com/apikey](https://aistudio.google.com/apikey)
2. Click **Create API Key**
3. Copy the generated key

### Step 3 — Set Up Google Sheets

Create a new Google Spreadsheet with two sheets:

**Sheet 1:** `Resume Screening Log`
Headers: `Timestamp | Candidate Name | Email | Score | Recommendation | Reason`

**Sheet 2:** `Job Description`
Headers: `Timestamp | JD Text`

### Step 4 — Import Workflows in n8n

1. Open your n8n Cloud dashboard
2. Click **New Workflow**
3. Click `...` → **Import from file**
4. Import `workflow1_resume_screener.json`
5. Repeat for `workflow2_daily_summary.json`

### Step 5 — Add Credentials in n8n

| Credential | Where to add |
|---|---|
| Telegram API Token | Telegram Trigger node |
| Google Gemini API Key | Google Gemini node |
| Google Sheets OAuth2 | Google Sheets nodes |
| Gmail OAuth2 | Gmail nodes |

### Step 6 — Set Active Job Description

Send this to your Telegram bot to set the JD:
```
JD: We are hiring a Java Backend Developer with Spring Boot, MySQL, and REST API experience. Freshers welcome.
```

Bot will confirm: `✅ Job Description updated successfully!`

### Step 7 — Activate Workflows

Toggle both workflows to **Active** in n8n dashboard.

---

## 💬 Telegram Bot Commands

| Command | Action |
|---|---|
| Send PDF file | Triggers resume screening |
| `JD: <description>` | Updates active job description |
| Any other text | Bot replies with usage instructions |

---

## 📧 Automated Emails

### Interview Invitation (Score 70+)
```
Subject: Interview Invitation

Dear [Candidate Name],

We reviewed your profile and are pleased to invite you for an interview.

📅 Date: 15 July 2026
⏰ Time: 11:00 AM IST
💻 Mode: Online (Google Meet)
🔗 Link: meet.google.com/abc-defg-hij

Best regards,
HR Team
```

### Rejection Email (Score below 70)
```
Subject: Application Update

Dear [Candidate Name],

Thank you for applying. After careful consideration, we regret
to inform you that we will not be moving forward at this time.

We wish you the best in your future endeavors.

Best regards,
HR Team
```

---

## 🔒 Security Notes

- Never commit API keys or credentials to GitHub
- n8n workflow JSON files do not contain any credentials
- All credentials are stored securely in n8n's credential manager
- Gemini API key should be kept private

---

## 💡 Business Value

- Saves 3–5 hours of manual screening per job opening
- Eliminates inconsistency in initial resume evaluation
- Creates a permanent audit trail of all hiring decisions
- Scales to handle unlimited resumes simultaneously
- Free to run — no paid tools required

---

## 🎓 Built By

**Shreya Suman**
Final Year B.Tech — Artificial Intelligence & Machine Learning (2027)

This project was built as a portfolio project demonstrating practical skills in:
- AI integration (Google Gemini LLM)
- Workflow automation (n8n)
- API integration (Telegram, Gmail, Google Sheets)
- Real-world problem solving

---

## 📬 Connect

- GitHub: [your-github-username](https://github.com/your-github-username)
- LinkedIn: [your-linkedin-url](https://linkedin.com/in/your-linkedin)
