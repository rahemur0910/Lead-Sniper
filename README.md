AI-Powered Github Lead Sniper n8n Automation

# Overview
This project is an end to end automation workflow built in n8n.

# Objective

To build an automated system that indentifies high-value Github users and generates AI-Pwered outreach messages.

# Tech Stack

## n8n
## github rest api
## Open Router
## Slack Webhooks
## Json processing

# Logic Log
    Handle Github rate limits, I implement a slight delay upon API requests using a delay node in workflow. Basic error handeling was errors handeling was also added to check API responses and avoid failiur when limits are exceeded.