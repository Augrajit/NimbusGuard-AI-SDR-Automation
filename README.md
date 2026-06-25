<div align="center">

# 🛡️ NimbusGuard AI SDR Automation

**AI-Powered Sales Development Representative Workflow**

[![n8n](https://img.shields.io/badge/Built%20with-n8n-FF6D5A?style=for-the-badge&logo=n8n&logoColor=white)](https://n8n.io)
[![LLM](https://img.shields.io/badge/AI-LLM%20Powered-8B5CF6?style=for-the-badge&logo=openai&logoColor=white)](https://openrouter.ai)
[![CRM](https://img.shields.io/badge/CRM-Airtable-18BFFF?style=for-the-badge&logo=airtable&logoColor=white)](https://airtable.com)
[![Email](https://img.shields.io/badge/Email-Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](https://gmail.com)

*Automating lead qualification, personalized outreach, CRM synchronization, and follow-up management — end to end.*

[▶️ Watch Demo](https://youtu.be/ty-zARFiwYo?si=UzExnS7R4dGlB14F) · [📂 Workflow JSON](workflow/NimbusGuard_Workflow.json) · [📝 Prompt Templates](prompts/)

</div>

---

## 📌 Overview

This project was developed as a submission for the **NimbusGuard AI SDR Automation Challenge**.

The workflow automates the complete inbound sales pipeline — from lead intake to personalized outreach — using AI-driven enrichment, qualification, CRM updates, and email automation.

Instead of manually evaluating every prospect, the system automatically:

- ✅ Validates incoming leads
- ✅ Detects incomplete submissions
- ✅ Filters low-quality prospects
- ✅ Enriches company information
- ✅ Qualifies leads against NimbusGuard's ICP
- ✅ Generates personalized outreach scripts
- ✅ Simulates AI video generation
- ✅ Sends personalized emails
- ✅ Updates the CRM automatically

---

## 🏗️ Workflow Architecture

<p align="center">
  <img src="assets/workflow_part2.png" alt="Workflow — Part 1: Lead Intake to Qualification" width="100%">
</p>
<p align="center"><em>Part 1 — Lead Intake → Validation → Enrichment → Qualification → CRM</em></p>

<p align="center">
  <img src="assets/workflow_part1.png" alt="Workflow — Part 2: Outreach to Follow-up" width="100%">
</p>
<p align="center"><em>Part 2 — Script Generation → Video Webhook → Email → Follow-up Scheduling</em></p>

```
Google Sheets Trigger
        │
        ▼
  Lead Validation (Code Node)
        │
        ├── Missing Fields? ──► Yes ──► Clarification Email + CRM (Awaiting Info)
        │
        ▼
  Pain Point Validation (Code Node)
        │
        ├── Vague? ──► Yes ──► Clarification Email + CRM (Awaiting Info)
        │
        ▼
  Company Enrichment (LLM)
        │
        ▼
  Lead Qualification Agent (LLM)
        │
        ▼
  Airtable CRM — Create Record
        │
        ├── Cold Lead? ──► CRM Update (Cold) + Clarification Email
        │
        ▼
  Personalized Video Script (LLM)
        │
        ▼
  Video Generator (Mock Webhook)
        │
        ▼
  CRM Update — Video URL + Script
        │
        ▼
  Email Personalization Agent (LLM)
        │
        ▼
  Gmail — Send Personalized Email
        │
        ▼
  CRM Update — Email Sent + Timestamp
        │
        ▼
  Follow-Up Scheduler (Code Node)
        │
        ▼
  CRM Update — Follow-Up Date
```

---

## 🎯 Features

### Pillar 1 — Intelligent Lead Qualification

| Step                        | Implementation                                   |
| --------------------------- | ------------------------------------------------ |
| Lead Trigger                | Google Sheets (Form Responses)                   |
| Mandatory Field Validation  | Code Node — checks for missing fields            |
| Personal Email Detection    | Code Node — domain blocklist filter              |
| Vague Pain Point Detection  | Code Node — length & keyword analysis            |
| Company Enrichment          | LLM Agent — firmographic estimation              |
| ICP-Based Qualification     | LLM Agent — 100-point scoring framework          |
| CRM Integration             | Airtable — structured record creation            |

### Pillar 2 — Personalized Outreach

| Step                        | Implementation                                   |
| --------------------------- | ------------------------------------------------ |
| Outreach Script Generation  | LLM Agent — personalized 30-second video script  |
| Video Generation            | Mock Webhook — simulated video API               |
| CRM Synchronization         | Airtable — script + video URL update             |

### Pillar 3 — Email Engagement

| Step                        | Implementation                                   |
| --------------------------- | ------------------------------------------------ |
| Email Personalization       | LLM Agent — subject + body generation            |
| Email Delivery              | Gmail API — automated send                       |
| CRM Update                  | Airtable — engagement status + timestamp         |
| Follow-Up Scheduling        | Code Node — automated follow-up date calculation |

---

## 🛠️ Technology Stack

| Component         | Technology                                                                |
| ----------------- | ------------------------------------------------------------------------- |
| Workflow Engine    | [n8n](https://n8n.io)                                                     |
| Lead Source        | Google Sheets (Google Forms)                                              |
| CRM                | Airtable                                                                  |
| Email              | Gmail API                                                                 |
| AI / LLM           | OpenRouter (Company Enrichment, Lead Qualification, Script & Email Gen)   |
| Video              | Webhook (Mock Integration)                                                |

---

## 🧠 AI Agents

### Company Enrichment Agent
> [Prompt Template →](prompts/Company_Enrichment.md)

Estimates firmographic data from minimal lead input:
- Industry classification
- Company size (employee count)
- Geographic region
- ICP fit assessment
- Confidence score

### Lead Qualification Agent
> [Prompt Template →](prompts/Lead_Qualification.md)

Evaluates leads against a **100-point ICP scoring framework**:
- Company Size (25 pts) · Industry (20 pts) · Job Title (25 pts) · Pain Point (20 pts) · Geography (10 pts)
- Outputs: Qualification tier (Hot / Warm / Cold), Score, Confidence, Reasoning, Clarification flags

### Outreach Script Generation Agent
> [Prompt Template →](prompts/Outreach_Script.md)

Creates personalized 30-second outreach video scripts:
- Natural, conversational tone
- Company & pain-point specific
- Soft call-to-action

### Email Personalization Agent
> [Prompt Template →](prompts/Email_Generation.md)

Generates ready-to-send outreach emails:
- Personalized subject line
- 120-word max body
- Single CTA

---

## ⚠️ Edge Cases Handled

| Edge Case                    | Behavior                                              |
| ---------------------------- | ----------------------------------------------------- |
| Missing mandatory fields     | Clarification email sent; CRM set to "Awaiting Info"  |
| Personal email domains       | Detected and flagged; lead marked Cold                 |
| Generic / vague pain points  | Clarification email requesting specifics               |
| Low-confidence qualification | Flagged for review; confidence score reduced           |
| Enrichment-form conflicts    | Discrepancy noted in reasoning; confidence lowered     |
| Cold leads                   | Separate email path; CRM updated accordingly           |
| Mock video API               | Webhook response simulated with full flow preserved    |

---

## 📁 Repository Structure

```
NimbusGuard-AI-SDR-Automation/
│
├── README.md                           ← You are here
│
├── workflow/
│   └── NimbusGuard_Workflow.json       ← Complete n8n workflow (importable)
│
├── prompts/
│   ├── Company_Enrichment.md           ← Company enrichment LLM prompt
│   ├── Lead_Qualification.md           ← ICP scoring & qualification prompt
│   ├── Outreach_Script.md              ← Video script generation prompt
│   └── Email_Generation.md             ← Email personalization prompt
│
├── assets/
│   ├── workflow_part1.png              ← Workflow screenshot — intake to CRM
│   ├── workflow_part2.png              ← Workflow screenshot — outreach to follow-up
│   └── screenshots/                    ← Additional screenshots
│
├── demo/
│   └── demo_video_link.md              ← YouTube demo video link
│
└── docs/
    └── Architecture.md                 ← System architecture documentation
```

---

## 🎥 Demo

**[▶️ Watch the Full Demo on YouTube](https://youtu.be/ty-zARFiwYo?si=UzExnS7R4dGlB14F)**

The demo walkthrough covers:
1. Lead submission via Google Forms
2. Automated validation & enrichment
3. AI-powered ICP qualification
4. Personalized outreach script generation
5. Automated email delivery via Gmail
6. CRM synchronization across all stages

---

## 🚧 Known Limitations

- **Video Generation** — Uses a mocked webhook response for demonstration purposes while preserving the complete integration flow.
- **LLM Provider** — Free-tier LLM providers were used during development, which may occasionally produce inconsistent outputs compared to production models.

---

## 🔮 Future Improvements

- 🎬 Production AI video generation (Synthesia / Tavus / HeyGen)
- 📧 Multi-touch outreach campaigns
- 📅 Automatic meeting scheduling
- 📊 Lead scoring analytics dashboard
- 💬 Slack / Teams notifications
- 🔄 Production-grade retry queues

---

## 🚀 Getting Started

### Prerequisites

- [n8n](https://n8n.io) instance (self-hosted or cloud)
- Google Sheets + Google Forms
- Airtable account with a "Leads" table
- Gmail API credentials
- OpenRouter API key (or compatible LLM provider)

### Import the Workflow

1. Open your n8n instance
2. Go to **Workflows → Import from File**
3. Select [`workflow/NimbusGuard_Workflow.json`](workflow/NimbusGuard_Workflow.json)
4. Configure credentials for Google Sheets, Gmail, Airtable, and OpenRouter
5. Activate the workflow

---

## 📄 License

This project is submitted as part of the **NimbusGuard AI SDR Automation Challenge**.

---

<div align="center">

## 👨‍💻 Author

**Augrajit Chatterjee**

Mechatronics and Industrial Engineering Undergraduate, CUET

*Submission for the NimbusGuard AI SDR Automation Challenge*

---

Built with ❤️ using n8n, LLMs, and automation

</div>
