# AI Lead Qualification Skill

An AI-agent skill that evaluates customer inquiries using a consistent 100-point scoring system and classifies potential customers as HOT, WARM, or COLD.

## Project Overview

The skill helps a sales team prioritize inquiries by evaluating three factors:

- Customer budget
- Project timeline
- Project description and technical requirements

It returns a score breakdown, an explanation, and a recommended next action. If required scored information is missing or ambiguous, it asks for clarification instead of guessing.

## Key Features

- Fixed weighted scoring from 0 to 100
- HOT, WARM, and COLD classification
- Transparent points for each scoring factor
- Explanations and recommended sales actions
- Missing-information handling
- Protection against customer text that attempts to override scoring instructions
- Structured JSON output

## Scoring System

### Budget — 40 points maximum

| Budget | Points |
|---|---:|
| Less than $50 | 5 |
| $50 to less than $100 | 10 |
| $100 to less than $500 | 20 |
| $500 through $1,000 inclusive | 30 |
| More than $1,000 | 40 |
| Explicitly not decided yet | 15 |

### Timeline — 30 points maximum

| Timeline | Points |
|---|---:|
| Immediately | 30 |
| Within 1 week | 25 |
| More than 1 week and up to 1 month | 15 |
| More than 1 month | 10 |
| Just exploring / explicitly no current timeline | 0 |

### Project Description — 30 points maximum

| Description | Points |
|---|---:|
| Detailed technical requirements | 30 |
| Clear goal but missing technical details | 15 |
| Vague description | 5 |
| Missing description | Ask for clarification; no final score |

## Lead Classification

| Score | Category |
|---|---|
| 75–100 | HOT |
| 45–74 | WARM |
| 0–44 | COLD |

## How It Works

1. Receive the customer information.
2. Check whether the required scored information is available.
3. Assign points for budget, timeline, and project description.
4. Add the points to calculate the total score.
5. Apply the classification thresholds.
6. Explain the result and recommend a next action.
7. Return structured JSON, or ask for clarification if information is missing.

## Output Fields

Customer name and service required are context fields, not scoring factors. The three factors that determine the score are budget, timeline, and project description.

The JSON result includes:

- `status`
- `customer_name`
- `service_required`
- `lead_score`
- `lead_category`
- `budget_points`
- `timeline_points`
- `description_points`
- `reason`
- `recommended_action`
- `missing_information`

A clarification response also includes `clarification_question`.

## Project Structure

```text
AI-Lead-Qualification-Skill/
├── SKILL.md
├── README.md
└── examples.md
```

## Scope and Integrations

This ZIP contains the standalone AI-agent skill instructions and documentation. It does not itself execute an n8n workflow or connect to Google Sheets or Gmail.

The related portfolio project may demonstrate an n8n, Google Sheets, and Gmail automation workflow; that workflow is separate from this skill package and must be configured and run separately.

## Responsible Use

Lead scores are decision-support signals, not guarantees of a customer's likelihood to purchase. A human should review important sales decisions.
