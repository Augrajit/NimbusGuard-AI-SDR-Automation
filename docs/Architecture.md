# 🏛️ System Architecture

## NimbusGuard AI SDR Automation — Technical Architecture

---

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        LEAD INTAKE LAYER                                │
│                                                                         │
│   Google Forms  ──►  Google Sheets  ──►  n8n Trigger (Poll/Minute)     │
└────────────────────────────┬────────────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                      VALIDATION LAYER                                   │
│                                                                         │
│   ┌──────────────────┐    ┌───────────────────────┐                    │
│   │  Field Validator  │    │  Pain Point Validator  │                    │
│   │  (Code Node)      │    │  (Code Node)           │                    │
│   │                   │    │                        │                    │
│   │  • Missing fields │    │  • Vague detection     │                    │
│   │  • Email domain   │    │  • Keyword matching    │                    │
│   │    blocklist      │    │  • Length threshold    │                    │
│   └────────┬──────────┘    └───────────┬───────────┘                    │
│            │                           │                                │
│            ├── FAIL ──► Clarification Email + CRM (Awaiting Info)       │
│            │                           │                                │
│            └── PASS ───────────────────┘                                │
└────────────────────────────┬────────────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                     AI ENRICHMENT LAYER                                  │
│                                                                         │
│   ┌──────────────────────┐    ┌──────────────────────────┐             │
│   │  Company Enrichment  │    │  Lead Qualification       │             │
│   │  (LLM Agent)         │──►│  (LLM Agent)              │             │
│   │                      │    │                           │             │
│   │  Estimates:          │    │  Scores:                  │             │
│   │  • Industry          │    │  • Company Size (25 pts)  │             │
│   │  • Company Size      │    │  • Industry (20 pts)      │             │
│   │  • Geography         │    │  • Job Title (25 pts)     │             │
│   │  • ICP Fit           │    │  • Pain Point (20 pts)    │             │
│   │  • Confidence        │    │  • Geography (10 pts)     │             │
│   └──────────────────────┘    └───────────┬──────────────┘             │
│                                           │                             │
│                              Output: Hot / Warm / Cold                  │
└────────────────────────────────┬────────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                        CRM LAYER                                        │
│                                                                         │
│   Airtable — "Leads" Table                                              │
│                                                                         │
│   Fields:                                                               │
│   Lead_ID · Full_Name · Email · Company · Company_Domain · Job_Title   │
│   Industry · Company_Size · Geography · Pain_Point · Qualification     │
│   Score · Confidence · Reasoning · Video_URL · Lead_Status             │
│   Engagement_Status · Clarification_Required · Email_Sent_Time         │
│   Follow_Up_Date · Last_Contact_Date                                   │
│                                                                         │
│   Statuses: New → Qualified → Contacted → Nurturing → Closed           │
│            └── Awaiting Information                                     │
└────────────────────────────────┬────────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                     OUTREACH LAYER                                       │
│                                                                         │
│   ┌──────────────────────┐    ┌──────────────────────┐                 │
│   │  Script Generation   │    │  Video Generation     │                 │
│   │  (LLM Agent)         │──►│  (Mock Webhook)        │                 │
│   │                      │    │                        │                 │
│   │  30-second script    │    │  Simulated video URL   │                 │
│   │  Personalized tone   │    │  Full integration flow │                 │
│   └──────────────────────┘    └──────────┬─────────────┘                │
│                                          │                              │
│   ┌──────────────────────┐               │                              │
│   │  Email Generation    │◄──────────────┘                              │
│   │  (LLM Agent)         │                                              │
│   │                      │                                              │
│   │  Subject + Body      │──►  Gmail API ──► Prospect Inbox            │
│   │  120 words max       │                                              │
│   │  Single CTA          │                                              │
│   └──────────────────────┘                                              │
└────────────────────────────────┬────────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                    FOLLOW-UP LAYER                                       │
│                                                                         │
│   Follow-Up Scheduler (Code Node)                                       │
│   • Calculates follow-up date                                           │
│   • Updates CRM: Engagement_Status, Email_Sent_Time, Follow_Up_Date   │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Data Flow

```
Google Form Submission
       │
       ▼
  Raw Lead JSON
       │
       ├──► Field Validation ──► { missing_fields: bool, personal_email: bool }
       │
       ├──► Pain Point Validation ──► { vague_pain_point: bool }
       │
       ├──► Company Enrichment ──► { industry, company_size, geography, fit_assessment, confidence }
       │
       ├──► Lead Qualification ──► { qualification, score, reasoning, confidence, clarification_required }
       │
       ├──► Airtable CRM ──► { record_id, all_fields }
       │
       ├──► Script Generation ──► { record_id, script }
       │
       ├──► Video Webhook ──► { video_url }
       │
       ├──► Email Generation ──► { subject, email_body }
       │
       ├──► Gmail Send ──► Delivered
       │
       └──► Follow-Up Scheduling ──► CRM Updated
```

---

## Integration Points

| Service          | Method           | Purpose                             |
| ---------------- | ---------------- | ----------------------------------- |
| Google Sheets    | OAuth2 Trigger   | Lead intake (poll every minute)     |
| OpenRouter       | REST API         | LLM inference for all AI agents     |
| Airtable         | REST API         | CRM operations (CRUD)              |
| Gmail            | OAuth2 API       | Email delivery                      |
| Webhook          | HTTP POST        | Mock video generation endpoint     |

---

## Node Inventory

| Node Name                    | Type       | Purpose                                        |
| ---------------------------- | ---------- | ----------------------------------------------- |
| Google Sheets Trigger         | Trigger    | Polls for new form responses                    |
| Lead Validation               | Code       | Field presence + email domain check             |
| Missing Fields?               | If         | Routes incomplete submissions                   |
| Pain Point Validation         | Code       | Vague pain point detection                      |
| Vague Pain Point?             | If         | Routes vague submissions                        |
| Send a message / message3     | Gmail      | Clarification emails                            |
| Create a record1 / record2    | Airtable   | CRM records for incomplete leads                |
| Company Enrichment            | LLM Chain  | Firmographic estimation                         |
| Lead Qualification Agent      | AI Agent   | ICP scoring and qualification                   |
| Create a record               | Airtable   | CRM record for qualified leads                  |
| If (Qualified Lead?)          | If         | Routes Hot/Warm vs Cold                         |
| Personalize Video Script      | LLM Chain  | Personalized outreach script                    |
| Code in JavaScript            | Code       | Script post-processing                          |
| Video Generator (Mock)        | Code       | Simulated video generation webhook              |
| Update record / record2       | Airtable   | CRM updates for video + script                  |
| Email Personalization Agent   | LLM Chain  | Personalized email generation                   |
| Code in JavaScript1           | Code       | Email post-processing                           |
| Send a message1               | Gmail      | Outreach email delivery                         |
| Update record5                | Airtable   | Engagement status update                        |
| Followup Scheduler            | Code       | Follow-up date calculation                      |
| Update record6                | Airtable   | Follow-up date CRM update                       |
| Clarification mail for cold   | Gmail      | Cold lead notification                          |
| Update record4                | Airtable   | Cold lead CRM update                            |
