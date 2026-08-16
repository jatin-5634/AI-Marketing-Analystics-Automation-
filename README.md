# AI-Powered Marketing Analytics & Automated Reporting
## Security

Real customer data, API keys, OAuth credentials and access tokens
are not included in this repository.

## Overview

An end-to-end AI automation workflow built with n8n that allows users
to request marketing analysis through chat.

The workflow retrieves marketing data, sends the relevant information
to an AI model for analysis, formats the result into a structured
report, and automatically sends the analysis to the user through Gmail.

## Workflow

Chat
  ↓
AI Model
  ↓
HTTPS / File Connectivity
  ↓
Edit Fields
  ↓
Gmail
  ↓
Marketing Analysis Report

## Dataset

The project uses marketing campaign data containing:

- Customer ID
- Name
- Email
- Campaign
- Channel
- Clicks
- Conversions
- Spend
- Date

A synthetic dataset is provided in this repository for demonstration.

## Example Use Case

User:

"Analyze the performance of the Summer Campaign."

The workflow:

1. Receives the request through chat.
2. Determines the required analysis.
3. Retrieves the marketing data.
4. Sends the relevant data to the AI model.
5. Generates marketing insights.
6. Formats the output.
7. Sends the report through Gmail.

## Technologies

- n8n
- AI / LLM
- Gmail API
- Google OAuth 2.0
- HTTPS / File connectivity
- Marketing Analytics
- Data Analysis

## Security

Real customer data, API keys, OAuth credentials and access tokens
are not included in this repository.
