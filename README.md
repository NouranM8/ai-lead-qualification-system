# AI Lead Qualification System

An intelligent automation system that evaluates, scores, and prioritizes customer inquiries using AI, helping businesses streamline their lead management process.

## Project Overview

This project automates customer lead qualification, from collecting project inquiries to analyzing requirements, storing results, sending personalized internal notifications, and updating an analytics dashboard.


Note: This is a demonstration project.
## Key Features

- Automated customer inquiry collection
- AI-powered lead scoring from 0 to 100
- HOT, WARM, and COLD lead classification
- Automated Google Sheets database
- Category-based HTML email notifications
- Dynamic analytics dashboard with six KPI metrics
- AI-generated explanations and recommended actions
- Reusable n8n workflow template

## AI Agent Skill

This repository also includes a standalone AI Agent Skill for evaluating customer inquiries using a structured 100-point scoring system.

The skill analyzes customer budgets, project timelines, and project requirements, then classifies leads as HOT, WARM, or COLD.

### Skill Files

- [Skill Instructions](agent-skill/SKILL.md)
- [Skill Documentation](agent-skill/README.md)
- [Test Examples](agent-skill/examples.md)

## Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow Automation |
| OpenAI GPT-5-mini | AI Lead Analysis |
| n8n Forms | Customer Data Collection |
| Google Sheets | Database and Analytics |
| Gmail | Automated Notifications |
| HTML | Email Template Design |
| JSON | Structured AI Output |

## Workflow Architecture

```mermaid
flowchart TD
    A[Customer Inquiry Form] --> B[AI Agent]
    M[OpenAI Chat Model] -.-> B
    B --> C[Google Sheets Database]
    C --> D[Switch Node]
    D --> E[HOT Lead Email]
    D --> F[WARM Lead Email]
    D --> G[COLD Lead Email]
```
The analytics dashboard is maintained in Google Sheets and updates based on stored lead records.

## Lead Scoring System

Leads are evaluated based on three factors:

| Factor | Maximum Points |
|---|---:|
| Customer Budget | 40 |
| Project Timeline | 30 |
| Project Requirements | 30 |
| Total | 100 |

### Lead Classification

| Category | Score | Priority |
|---|---|---|
| HOT | 75–100 | High |
| WARM | 45–74 | Medium |
| COLD | 0–44 | Low |

## Analytics Dashboard

The dashboard automatically updates when lead records change and displays:

- Total Leads
- HOT Leads
- WARM Leads
- COLD Leads
- Average Lead Score
- HOT Lead Rate
- Lead Distribution Chart

## Demo Results

The system was tested using fictional customer inquiries.

| Metric | Demo Result |
|---|---:|
| Total Leads | 8 |
| HOT Leads | 3 |
| WARM Leads | 4 |
| COLD Leads | 1 |
| Average Lead Score | 68/100 |
| HOT Lead Rate | 37.50% |

These results represent demonstration data, not actual business performance.

## Installation and Setup

1. Download the workflow template from this repository.
2. Import the JSON file into n8n.
3. Configure your OpenAI credentials.
4. Connect your Google Sheets and Gmail accounts.
5. Create a Google Sheet with the required column headers.
6. Select your spreadsheet in the Google Sheets node.
7. Replace the placeholder notification email addresses.
8. Test the workflow using fictional customer data.
9. Publish the workflow when ready.

The analytics dashboard is configured separately in Google Sheets.

## Business Applications

- Digital marketing agencies
- Software development companies
- AI automation agencies
- Small businesses
- Sales teams
- Freelance service providers

## Security and Privacy

The published workflow template excludes personal credentials and private spreadsheet identifiers.

AI-generated scores are intended to support human review rather than replace business decisions.

## Future Improvements

- CRM integration
- Duplicate lead prevention
- Automated follow-up scheduling
- Structured output validation
- Error handling and monitoring


## Project Status

- AI Agent Skill: Tested with four fictional customer scenarios.
- n8n Workflow: Published on n8n Cloud and tested successfully.
- Live Demo: Demo form is available through the published n8n workflow.
- Production Readiness: Demonstration project, not yet validated for real customer production use.

The workflow template requires users to configure their own service credentials when importing it into another n8n workspace.


## Author

Developed as an independent AI and workflow automation project.
## Project Screenshots

### 1. n8n Workflow Architecture

![Workflow](screenshots/workflow.png)

### 2. Dynamic Analytics Dashboard

![Dashboard](screenshots/dashboard.png)

### 3. HOT Lead Notification

![HOT Lead](screenshots/hot-lead.png)

### 4. AI Lead Analysis

![AI Analysis](screenshots/hot-analysis.png)

### 5. WARM Lead Notification

![WARM Lead](screenshots/warm-lead.png)

### 6. COLD Lead Notification

![COLD Lead](screenshots/cold-lead.png)
