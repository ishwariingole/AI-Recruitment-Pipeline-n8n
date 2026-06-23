# 🤖 AI Recruitment Pipeline — n8n Workflow

An end-to-end automated recruitment pipeline built on **n8n** that handles everything from job application intake to interview evaluation — powered by GPT-4o, Google Drive, and Airtable.

> Zero manual screening. Candidates apply, get interviewed by AI, and receive decisions — all without any HR intervention until the Managerial Round.

---

## 📸 Workflow Overview

```
Application Form
      │
      ▼
Set Candidate Data
      │
      ▼
Upload Resume → Google Drive
      │
      ▼
Extract Resume Text (PDF/DOCX → Plain Text)
      │
      ▼
Create Record → Airtable
      │
      ▼
AI Resume vs JD Analysis (GPT-4o)
      │
   ┌──┴──┐
MATCH    NO MATCH
  │         │
  ▼         ▼
Mark      Mark           ← Airtable updated
Shortlisted Rejected
  │         │
  ▼         ▼
Send      Send
Interview  Rejection
Invite     Email
  │
  ▼
AI Interview Tool
(camera + mic, auto Q&A)
  │
  ▼  [Webhook POST on completion]
AI Interview Evaluation (GPT-4o)
  │
 ┌┴┐
PASS  FAIL
 │      │
 ▼      ▼
Mark   Mark         ← Airtable updated
Pass   Fail
 │      │
 ▼      ▼
Send   Send
Managerial  Rejection
Round Link  Email
```

---

## ✨ Features

- **AI Resume Screening** — GPT-4o compares each resume against your job description and scores it 0–100
- **Google Drive Storage** — Every resume is automatically uploaded and stored; a direct link is saved to Airtable
- **Airtable Candidate Tracker** — Single source of truth for all candidates; status updated at every pipeline stage
- **Automated Email Communication** — Personalised HTML emails sent at every decision point (invitation, rejection, advancement)
- **AI Technical Interview** — Candidates take a camera + microphone AI interview; Q&A and transcript captured automatically
- **AI Interview Evaluation** — GPT-4o scores technical depth, communication, and problem-solving independently
- **Webhook-Driven Architecture** — Interview completion triggers the evaluation automatically via webhook
- **Full Audit Trail** — Every AI score, summary, strength, and gap is written back to Airtable

---

## 🧱 Tech Stack

| Tool | Purpose |
|---|---|
| **n8n** | Workflow automation engine |
| **OpenAI GPT-4o** | Resume analysis + interview evaluation |
| **Google Drive** | Resume file storage |
| **Airtable** | Candidate database and status tracking |
| **SMTP** | Automated email delivery |
| **AI Interview Tool** | Live technical interview (camera + mic) — plug in your own |

---

## 📋 Prerequisites

Before importing this workflow you need:

- A running **n8n instance** (self-hosted or n8n Cloud)
- An **OpenAI API key** with GPT-4o access
- A **Google Account** with Google Drive enabled
- An **Airtable account** with a base and table set up (see schema below)
- An **SMTP credential** (Gmail, SendGrid, Mailgun, etc.)
- An **AI Interview Tool** that can POST results to a webhook (e.g. Interviewer.AI, HireVue, or a custom solution)

---

## 🗄️ Airtable Table Schema

Create a table called `Candidates` with the following fields:

| Field Name | Airtable Type |
|---|---|
| `Name` | Single line text |
| `Email` | Email |
| `Phone` | Phone |
| `Position` | Single line text |
| `Years_Experience` | Number |
| `Cover_Letter` | Long text |
| `Application_Date` | Date |
| `Resume_Drive_Link` | URL |
| `Resume_File_Name` | Single line text |
| `Status` | Single select |
| `Match_Score` | Number |
| `AI_Resume_Summary` | Long text |
| `AI_Strengths` | Long text |
| `AI_Gaps` | Long text |
| `Interview_Result` | Single select |
| `Interview_Overall_Score` | Number |
| `Interview_Tech_Score` | Number |
| `Interview_Comm_Score` | Number |
| `Interview_Summary` | Long text |
| `Interview_Strengths` | Long text |
| `Interview_Improvements` | Long text |

**Recommended `Status` single-select values:**
`Applied` → `Shortlisted` → `Pass – Managerial Round` → `Rejected – Resume` → `Rejected – Interview`

---

## 🚀 Setup & Installation

### 1. Import the Workflow

1. Open your n8n instance
2. Go to **Workflows → Import from File**
3. Upload `ai_recruitment_workflow.json`

### 2. Configure Credentials

Go to **Settings → Credentials** and create the following:

| Credential | Type in n8n |
|---|---|
| OpenAI API Key | `OpenAI API` |
| Google Drive | `Google Drive OAuth2` |
| Airtable | `Airtable Token API` |
| Email | `SMTP` |

Then assign each credential to the corresponding node inside the workflow.

### 3. Replace All Placeholders

Search for and replace these values inside the workflow nodes:

| Placeholder | Replace With |
|---|---|
| `YOUR_GOOGLE_DRIVE_FOLDER_ID` | Folder ID from the Drive URL — `drive.google.com/drive/folders/YOUR_ID` |
| `YOUR_AIRTABLE_BASE_ID` | From Airtable URL — `airtable.com/YOUR_BASE_ID/...` |
| `YOUR_AIRTABLE_CANDIDATES_TABLE_ID` | From Airtable API docs for your base |
| `YOUR_AI_INTERVIEW_TOOL_LINK` | Your interview platform's candidate link |
| `YOUR_MANAGERIAL_ROUND_SCHEDULING_LINK` | Calendly / Cal.com link for the managerial round |
| `[REPLACE THIS WITH YOUR JOB DESCRIPTION]` | Paste your JD inside the AI Resume Analysis node |

### 4. Configure the Interview Webhook

Your AI interview tool must POST a JSON payload to the **Interview Complete Webhook** node URL once a candidate finishes their interview.

**Webhook URL format:**
```
https://YOUR_N8N_INSTANCE/webhook/interview-complete
```

**Required POST body:**
```json
{
  "airtableRecordId": "recXXXXXXXXXXXXXX",
  "candidateEmail": "candidate@example.com",
  "candidateName": "John Doe",
  "positionApplied": "Frontend Developer",
  "questionsAndAnswers": [
    { "question": "Explain the difference between var, let, and const.", "answer": "..." },
    { "question": "What is a closure in JavaScript?", "answer": "..." }
  ],
  "rawTranscript": "Full interview transcript as plain text..."
}
```

> **Tip:** Pass the `airtableRecordId` via a URL query parameter in the interview link — `?record=recXXXX` — so the interview tool can include it in the webhook payload to link back to the right candidate.

### 5. Add Your Job Description

Open the **AI Resume vs JD Analysis** node and replace the placeholder text with your actual job description. For dynamic JD loading (multiple roles), connect a Google Sheets or Airtable node above it that fetches the JD based on `positionApplied`.

### 6. Activate the Workflow

Toggle the workflow to **Active**. The form URL will be live and ready to share with applicants.

---

## 🔄 How It Works — Stage by Stage

### Stage 1 — Application Intake
Candidate fills out the n8n Form with their details and uploads a PDF or DOCX resume. Data is structured and the resume is immediately uploaded to a designated Google Drive folder.

### Stage 2 — Resume Storage & Text Extraction
The uploaded file is converted to plain text by Google Drive's built-in document conversion, making the content readable by the AI without any external OCR service.

### Stage 3 — Airtable Record Creation
A new candidate record is created in Airtable with all submitted info and the Google Drive resume link. The Airtable Record ID is captured and carried through the entire workflow for all subsequent updates.

### Stage 4 — AI Resume Screening
GPT-4o compares the extracted resume text against the job description and returns a structured JSON score including match status, score (0–100), strengths, skill gaps, and a recommendation.

### Stage 5 — Decision: Resume Match
- ✅ **Match** → Airtable updated to `Shortlisted`, interview invitation email sent with a link to the AI interview tool
- ❌ **No Match** → Airtable updated to `Rejected – Resume`, polite rejection email sent

### Stage 6 — AI Technical Interview
The candidate clicks the interview link and completes a live technical interview (camera + microphone) on your chosen AI interview platform. Questions are generated based on their resume and the role.

### Stage 7 — Interview Evaluation
When the interview ends, the tool POSTs the Q&A and transcript to the n8n webhook. GPT-4o evaluates the performance across technical score, communication score, and overall score.

### Stage 8 — Decision: Interview Result
- ✅ **Pass** → Airtable updated to `Pass – Managerial Round`, email sent with scheduling link for the human managerial round
- ❌ **Fail** → Airtable updated to `Rejected – Interview`, respectful rejection email sent

---

## 📬 Email Templates Included

| Email | Trigger |
|---|---|
| Interview Invitation | Resume matches JD |
| Resume Rejection | Resume does not match JD |
| Managerial Round Invitation | Candidate passes AI interview |
| Interview Rejection | Candidate fails AI interview |

All emails are fully HTML with personalised candidate name, position, and scores.

---

## 🔧 Customisation Tips

**Dynamic Job Descriptions** — Add a Google Sheets or Airtable node before the AI analysis node that looks up the JD by `positionApplied` field. This lets you manage multiple open roles from a single sheet.

**Notification to HR** — Add an email or Slack node after each status update to notify your HR team in real time.

**Resume Scoring Threshold** — The AI returns a `matchScore` (0–100). You can replace the boolean `match` check with a number threshold node (e.g. only proceed if score ≥ 65).

**Multiple Interview Rounds** — Duplicate the interview webhook + evaluation section to add a second AI round before the managerial invite.

---

## 📁 Repository Structure

```
📦 ai-recruitment-n8n/
├── ai_recruitment_workflow.json   ← Import this into n8n
└── README.md                      ← You are here
```

---

## 🤝 Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you'd like to change.

---


*Built with n8n · GPT-4o · Google Drive · Airtable*
