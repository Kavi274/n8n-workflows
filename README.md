# n8n Workflows 

A collection of n8n automation workflows built during my internship at Scienter Technologies.

## Workflows

| # | Workflow | Description |
|---|---|---|
| 01 | My Workflow | Basic n8n learning — Manual Trigger and Set node |
| 02 | IF Node Test | Logic and conditional branching with the IF node |
| 03 | Email Agent | AI-powered email monitoring agent — monitors Gmail, filters by sender, summarises with Groq AI, sends summary email |
| 04 | Email Agent by Chat | Chat interface to compose and send emails using AI |
| 05 | KodeKloud Demo | HTTP Request node demo calling an external API |
| 06 | Google Drive | Monitors a Google Drive folder and sends email notification on new file |
| 07 | Webhook Demo | Receives real-time data from external sources via webhook URL |
| 08 | JavaScript Code Demo | Custom data processing using the Code node |
| 09 | Daily Report | Scheduled workflow — sends an automated daily report email every day at 9am |
| 10 | Error Handling Demo | Detects workflow failures and sends automatic error alert emails |

## Main Project — Email Agent

The Email Agent (Workflow 03) is the core deliverable. It:
1. Monitors Gmail inbox every minute
2. Filters emails from a specified client domain
3. Uses Groq AI to summarise the email and extract action items
4. Automatically sends the summary to the manager

## Tech Stack
- n8n v2.50.3
- Groq AI (Qwen model)
- Gmail OAuth2
- Google Drive OAuth2
- JavaScript (Code node)

## Setup
1. Install n8n: `npm install -g n8n`
2. Run: `n8n start`
3. Open: `http://localhost:5678`
4. Import any workflow: Canvas → three dots menu → Import JSON
