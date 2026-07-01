# AI Resume Screening & Recruitment Automation

## Overview

AI Resume Screening & Recruitment Automation is an intelligent hiring workflow built on n8n that automates candidate evaluation, scoring, shortlisting, and communication.

The system combines Artificial Intelligence, Document Processing, Workflow Automation, and Cloud Storage to streamline the recruitment lifecycle.

---

## Features

### Candidate Application Portal

* Online application form
* Resume upload (PDF)
* Position selection
* Candidate information capture

### Resume Processing

* PDF resume extraction
* Automated text parsing
* Resume storage in Google Drive

### AI-Based Candidate Evaluation

* Google Gemini AI integration
* Position-specific analysis
* Experience evaluation
* Skills assessment
* Certification verification
* Education review
* Professional profile assessment
* AI-generated candidate summary

### Supported Job Categories

* ICT
* Human Resources (HR)
* Accounting
* Customer Care

### Candidate Scoring

* Score range: 1–10
* AI-generated candidate ranking
* Role-specific evaluation criteria

### Recruitment CRM

* Google Sheets integration
* Candidate tracking
* Resume link storage
* AI summary storage
* Score management
* HR comments management

### Automated Communication

* Interview invitation emails
* Rejection emails
* Duplicate email prevention

---

## Workflow Architecture

### Step 1: Candidate Submission

Candidate submits:

* Full Name
* Email Address
* Job Position
* Resume (PDF)

### Step 2: Resume Storage

Resume is automatically uploaded to Google Drive.

### Step 3: Resume Extraction

PDF content is extracted and converted into plain text.

### Step 4: Position Routing

Applications are routed based on selected role:

* ICT
* HR
* Accounting
* Customer Care

### Step 5: AI Analysis

Google Gemini analyzes:

* Experience
* Skills
* Education
* Certifications
* Achievements
* Role suitability

### Step 6: Candidate Scoring

AI returns:

* Resume Summary
* Candidate Score (1-10)

### Step 7: Data Storage

Results are stored in Google Sheets:

* Candidate Name
* Email
* Position
* Resume Link
* AI Summary
* Resume Score
* Timestamp

### Step 8: Automated Decision

Decision logic:

| Score | Action               |
| ----- | -------------------- |
| > 5   | Interview Invitation |
| ≤ 5   | Rejection Email      |

### Step 9: CRM Update

Candidate status is automatically updated.

---

## Technology Stack

### Workflow Automation

* n8n

### AI Model

* Google Gemini 2.5 Pro

### Document Processing

* PDF Extraction

### Storage

* Google Drive

### Database / CRM

* Google Sheets

### Email Service

* SMTP

### External Search

* Tavily Search API

---

## Benefits

* 90% reduction in manual resume screening
* Faster hiring decisions
* Consistent candidate evaluation
* Role-specific AI assessment
* Automated candidate communication
* Centralized recruitment tracking
* Reduced HR workload
* Improved hiring quality

---

## Required Integrations

### Google Services

* Google Drive API
* Google Sheets API

### AI Services

* Google Gemini API

### Search Service

* Tavily API

### Email Service

* SMTP Server

---

## Future Enhancements

* LinkedIn profile analysis
* Multi-language resume support
* Candidate ranking dashboard
* ATS integration
* Interview scheduling automation
* WhatsApp notifications
* Skill-gap analysis
* Recruitment analytics dashboard

---

## Business Impact

This AI-powered recruitment system transforms traditional hiring by replacing manual resume screening with intelligent candidate evaluation, resulting in faster recruitment cycles, improved hiring accuracy, and enhanced HR productivity.
