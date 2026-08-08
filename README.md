# 🎯 AI Resume Analyzer & Cover Letter Generator | n8n + Gemini AI

> **Analyze your resume against any job description, get match score, and receive a personalized cover letter — all automated in minutes**  
> Built by [Ruban M](https://github.com/ruban5775)

---
![Workflow Page](Resume.png)
## 🚀 What This Does

Submit your resume (PDF) and a job description URL — the workflow automatically:

1. **Extracts** your resume content from PDF
2. **Scrapes** the job description from the URL
3. **Analyzes** both using Google Gemini AI
4. **Compares** your skills vs job requirements
5. **Generates** a match score with detailed feedback
6. **Writes** a personalized cover letter
7. **Saves** results to Google Sheets
8. **Emails** everything to your inbox instantly

**One form submission → Complete job application analysis in under 2 minutes.**

---

## ✨ Features

- 📄 **PDF Resume Parser** — Extracts text from any resume PDF
- 🌐 **JD Scraper** — Automatically scrapes job description from any URL
- 🤖 **AI Resume Analysis** — Google Gemini analyzes strengths and gaps
- 📊 **Match Score** — Percentage match between resume and JD
- ✉️ **Cover Letter Generator** — Personalized cover letter for each job
- 📧 **Auto Email Delivery** — Results sent directly to your email
- 📋 **Google Sheets Logging** — All applications tracked automatically
- 🔄 **Any Job Site** — Works with LinkedIn, Naukri, Indeed, company websites

---

## 📋 What You Get Per Analysis

| Output | Description |
|--------|-------------|
| Match Score | Percentage match between resume and job |
| Matching Skills | Skills you have that match the JD |
| Missing Skills | Skills in JD that you lack |
| Resume Strengths | What's strong in your resume |
| Resume Gaps | What needs improvement |
| Recommendations | Specific suggestions to improve match |
| Cover Letter | Full personalized cover letter |
| Email Delivery | All above sent to your email |
| Sheets Log | Application history tracked |

---

## 🛠️ Tools Used (All Free)

| Tool | Purpose | Cost |
|------|---------|------|
| [n8n](https://n8n.io) | Workflow automation | Free (self-host) |
| [Google Gemini AI](https://aistudio.google.com) | Resume & JD analysis | Free tier available |
| [Google Sheets](https://sheets.google.com) | Application tracking | Free |
| [Gmail](https://gmail.com) | Result delivery | Free |

**Total monthly cost: ₹0 for personal use**

---

## 🗺️ Workflow Architecture

```
Form Trigger (resume PDF + job URL + email)
         ↓
    ┌────┴────┐
    ↓         ↓
Extract     HTTP Request
from PDF    (scrape JD URL)
(resume)         ↓
    ↓       Code in JavaScript
    ↓       (clean HTML → text)
    ↓            ↓
    └────┬────────┘
         ↓
       Merge
    (resume + JD)
         ↓
   JD Analyzer
   (Gemini AI)
   Compare resume vs JD
   Generate match score
         ↓
   Resume Analyzer
   (Gemini AI)
   Detailed analysis
   Strengths & gaps
         ↓
   Cover Letter
   (Gemini AI)
   Personalized letter
         ↓
   ┌─────┴──────┐
   ↓            ↓
Google        Gmail
Sheets        (send results
(log)          to email)
```

---

## ⚡ Quick Start

### Prerequisites
- n8n installed (self-hosted or cloud)
- Google Gemini API key (free)
- Google account (for Sheets + Gmail)

### Step 1 — Get Google Gemini API Key

1. Go to [aistudio.google.com](https://aistudio.google.com)
2. Sign in with Google account
3. Click **Get API Key** → Create API Key
4. Copy the key

**Free tier limits:**
```
Gemini 1.5 Flash: 15 requests/minute, 1,500/day — Free
Gemini 1.5 Pro:   2 requests/minute, 50/day — Free
```

### Step 2 — Set Up Google Sheets

1. Create new Google Sheet
2. Name the tab: `Resume Analysis`
3. Add headers in Row 1:

```
Date | Job Title | Company | Job URL | Match Score | Matching Skills | Missing Skills | Resume Strengths | Gaps | Recommendations | Cover Letter Sent | Email
```

4. Copy Sheet ID from URL:
```
https://docs.google.com/spreadsheets/d/YOUR_SHEET_ID_HERE/edit
```

### Step 3 — Import Workflow to n8n

1. Download `Resume_Analyzer_Workflow.json` from this repo
2. Open n8n → New Workflow
3. Top right menu (⋯) → Import from file
4. Select the downloaded JSON

### Step 4 — Configure Credentials

**Google Gemini nodes (3 nodes):**
```
Each Gemini node → Credentials → Add Google Gemini API
Paste your API key
```

**Google Sheets node:**
```
Connect Google account via OAuth
Document ID → paste your Sheet ID
```

**Gmail node:**
```
Connect Gmail account via OAuth
From → your Gmail address
```

### Step 5 — Run Your First Analysis

1. Click Form Trigger → open form URL
2. Fill in:
   - **Upload Resume** → your PDF resume
   - **Job Description URL** → LinkedIn/Naukri/company job URL
   - **Your Email** → where to receive results
3. Submit → check your email in 2 minutes!

---

## 📧 Sample Email Output

```
Subject: Resume Analysis — [Job Title] at [Company] | Match Score: 78%

Hi [Your Name],

Here's your resume analysis for [Job Title] at [Company]:

━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📊 MATCH SCORE: 78%
━━━━━━━━━━━━━━━━━━━━━━━━━━━━

✅ MATCHING SKILLS:
• React Native, Spring Boot, REST APIs
• MySQL, Firebase
• Agile methodology

❌ MISSING SKILLS:
• Docker / Kubernetes
• AWS Cloud experience
• TypeScript

💪 RESUME STRENGTHS:
• Strong mobile development background
• Clear project descriptions with outcomes
• Good technical stack alignment

🔧 RECOMMENDATIONS:
• Add a Docker project to GitHub
• Mention any cloud deployment experience
• Add metrics to project descriptions

━━━━━━━━━━━━━━━━━━━━━━━━━━━━
✉️ COVER LETTER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Dear Hiring Manager,

I am writing to express my strong interest in the 
[Job Title] position at [Company]...

[Full personalized cover letter]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Powered by Pesyntra Solutions | AI Automation
```

---

## 🔧 Customization

### Change AI Model
In each Gemini node, change model:
```
gemini-1.5-flash   → faster, good quality (recommended)
gemini-1.5-pro     → slower, best quality
gemini-2.0-flash   → latest, best speed/quality balance
```

### Customize Cover Letter Style
In Cover Letter node, update the prompt to change:
- Formal vs casual tone
- Length (short/medium/long)
- Language (English/Tamil/Hindi)
- Template style

### Add More Analysis Points
In Resume Analyzer node, add to the prompt:
- Salary range estimation
- Interview preparation tips
- LinkedIn profile suggestions
- Portfolio recommendations

### Change Email Template
In Gmail node, update the HTML body to match your personal branding.

---

## 📁 Repository Structure

```
n8n-resume-analyzer/
│
├── Resume_Analyzer_Workflow.json    # Main n8n workflow
├── README.md                        # This file
├── .env.example                     # API keys template
├── .gitignore                       # Files to ignore
│
├── docs/
│   ├── setup-guide.md               # Detailed setup guide
│   ├── gemini-setup.md              # Gemini API setup
│   └── troubleshooting.md           # Common issues
│
└── screenshots/
    ├── workflow-overview.png         # n8n canvas screenshot
    ├── form-input.png                # Form screenshot
    ├── email-output.png              # Sample email output
    └── sheets-log.png               # Google Sheets log
```

---

## 🐛 Common Issues & Fixes

**Issue: "PDF extraction returning empty"**
```
Fix: Make sure resume is a text-based PDF, not scanned image.
     Scanned PDFs need OCR — use Adobe Acrobat to convert first.
```

**Issue: "JD scraping failing for some URLs"**
```
Fix: Some job sites block scraping (LinkedIn requires login).
     Workaround: Copy-paste JD text into a form text field
     instead of URL. Update form to accept text input.
```

**Issue: "Gemini API rate limit"**
```
Fix: Free tier = 15 requests/minute.
     Add Wait node (5 seconds) between Gemini calls.
     Or upgrade to paid tier for higher limits.
```

**Issue: "Email not sending"**
```
Fix: Gmail OAuth needs re-authorization.
     Go to Gmail node → Credentials → Re-connect account.
     Make sure "Less secure app access" or OAuth is enabled.
```

**Issue: "Cover letter too generic"**
```
Fix: Update the Cover Letter prompt to be more specific:
     Add company name, role, and candidate name extraction
     from the JD and resume before generating.
```

---

## 💡 Use Cases

**Job Seekers:**
- Quickly check if your resume matches before applying
- Get personalized cover letter for each application
- Track all applications in one Google Sheet
- Identify skill gaps to fill

**HR / Recruiters:**
- Batch analyze multiple resumes against one JD
- Generate candidate match reports automatically
- Save time on initial resume screening

**Career Coaches:**
- Analyze client resumes against target roles
- Generate improvement recommendations automatically
- Track client application progress

**Freelancers / Agencies:**
- Offer resume analysis as a paid service
- White-label this workflow for clients
- Build a resume analysis SaaS product

---

## 🚀 Scale This Into a Product

This workflow can be the backend for a full SaaS product:

```
Landing Page (React)
      ↓
User uploads resume + enters JD URL
      ↓
This n8n workflow runs
      ↓
Results displayed on dashboard
      ↓
Charge ₹99-299 per analysis
      ↓
Revenue 🎯
```

**Contact:**
- 📧 Email: ruban@pesyntra.com
- 📱 WhatsApp: [Chat with us](https://wa.me/919080363274)

---

## 📄 License

MIT License — free to use, modify, and distribute.  
If you build something cool with this, let us know! 🚀

---

## ⭐ Support

If this workflow helped you land a job or save time:
- ⭐ Star this repository
- 🍴 Fork and customize for your needs
- 📺 Subscribe to the YouTube channel
- 💬 Share your success story in Issues

---

*Built with ❤️ by Ruban M | Pesyntra Solutions*  
*AI Automation for Tamil Nadu & Beyond*
