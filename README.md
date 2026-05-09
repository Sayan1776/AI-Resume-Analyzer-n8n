# 🧠 AI Resume Analyzer — n8n Workflow

An automated resume analysis pipeline built with n8n that accepts a PDF resume, analyzes it using Groq's LLaMA model, generates a structured PDF report, and emails it directly to you.

---

## ✨ Features

- 📄 Upload resume via a web form (PDF only)
- 🤖 AI-powered ATS analysis using `llama-3.1-8b-instant` via Groq
- 📊 Returns ATS score, strengths, weaknesses, missing skills, improvements, and best-fit job roles
- 🖨️ Converts analysis into a styled PDF report via Gotenberg
- 📧 Sends the PDF directly to your email via SMTP

---

## 🧱 Workflow Architecture

```
Form Trigger → Extract PDF Text → Groq API (LLaMA) → Parse Response → Build HTML → Gotenberg (HTML→PDF) → Send Email
```

### Nodes

| Node | Type | Purpose |
|------|------|---------|
| On form submission | Form Trigger | Accepts PDF upload from user |
| Extract from File | Extract from File | Extracts raw text from PDF |
| HTTP Request | HTTP Request | Sends text to Groq API for analysis |
| Code in JavaScript | Code | Parses Groq response |
| Code in JavaScript1 | Code | Converts analysis to styled HTML + binary |
| HTTP Request1 | HTTP Request | Sends HTML to Gotenberg, receives PDF |
| Send an Email | Email Send (SMTP) | Emails the PDF report to recipient |

---

## 🛠️ Prerequisites

- [n8n](https://n8n.io/) (self-hosted)
- [Groq API key](https://console.groq.com) (free tier works)
- [Gotenberg](https://gotenberg.dev/) running locally via Docker
- Gmail account with App Password enabled (for SMTP)

---

## 🚀 Setup

### 1. Start Gotenberg
```powershell
docker run -d --name gotenberg -p 3000:3000 gotenberg/gotenberg:8
```

### 2. Import the Workflow

The workflow is stored as a JSON file. To load it into n8n:

1. Open your n8n instance (usually `http://localhost:5678`)
2. On the **Workflows** page, click the **+** button to add a new workflow
3. In the new workflow canvas, click the **⋮ (three dots)** menu in the top right corner
4. Select **Import from file**
5. Choose `AI Resume Analyzer.json` from this repo
6. The full workflow loads instantly with all nodes and connections intact
7. Hit **Save**

> To export again later: open the workflow → ⋮ menu → **Download** → push the updated JSON to this repo.

### 3. Configure Credentials

**Groq API Key**
- In the `HTTP Request` node → Headers → set `Authorization` to `Bearer YOUR_GROQ_API_KEY`

**SMTP (Gmail)**
- Go to [myaccount.google.com/security](https://myaccount.google.com/security)
- Enable 2-Step Verification → generate an **App Password**
- In n8n → Credentials → SMTP account:
  - Host: `smtp.gmail.com`
  - Port: `465`
  - SSL/TLS: On
  - User: your Gmail address
  - Password: your 16-char App Password

### 4. Update Email Address
In the `Send an Email` node, update `fromEmail` and `toEmail` to your address.

### 5. Activate & Test
- Hit **Execute workflow** or open the form URL
- Upload a PDF resume
- Check your inbox for the analysis report

---

## 📁 Project Structure

```
AI-Resume-Analyzer-n8n/
└── AI Resume Analyzer.json   # n8n workflow export
└── README.md
```

---

## ⚠️ Important Notes

- **Never commit your Groq API key.** Use a placeholder in the JSON before pushing.
- Gotenberg must be running locally for PDF generation to work. Restart it after system reboots:
  ```powershell
  docker start gotenberg
  ```
- The SMTP App Password is separate from your Google account password.

---

## 🧑‍💻 Built By

[Sayan Paul](https://github.com/Sayan1776) — ECE undergrad, ML/AI enthusiast, builder of things that probably shouldn't work but do.