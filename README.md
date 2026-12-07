# AI WhatsApp Sales Assistant — n8n Demo

A work-in-progress portfolio project demonstrating an AI-assisted sales workflow built with **n8n**, **Supabase**, and **Ollama (Qwen 2.5 3B)**.

## What it demonstrates

- Accepting a customer-message payload through an n8n webhook
- Normalizing incoming customer details
- Looking up or creating a lead record in Supabase
- Saving inbound conversation messages
- Retrieving demo project knowledge and composing a grounded AI response
- Extracting lead qualification fields and calculating a lead score
- Flagging high-budget leads for human takeover

## Current status

This is a **local prototype / work in progress**. The exported workflow is not a production-ready WhatsApp integration.

- The Supabase connection currently needs to be reconfigured/verified.
- The workflow has been tested with simulated webhook requests.
- The AI response is saved to Supabase; actual WhatsApp outbound delivery is not connected.
- Meta WhatsApp Cloud API webhook verification and message delivery are not confirmed.
- The project knowledge used for the demo is fictional and must not be presented as real property information.
- Human-takeover detection exists, but the escalation/notification path is not yet implemented.

## Stack

- n8n
- Supabase (PostgreSQL)
- Ollama local API
- Qwen 2.5 3B

## Workflow file

`workflow/whatsapp-sales-assistant-demo.json`

Import this JSON into n8n. Configure your own Supabase credentials and ensure the Ollama endpoint is reachable from your n8n runtime before executing it.

## Safety and configuration

- The public workflow export has credential references and instance-specific IDs removed.
- Do not commit API keys, access tokens, `.env` files, database secrets, or real customer data.
- The workflow references `http://host.docker.internal:11434/api/chat`, which is intended for a local Docker-on-Mac setup. Change it for your own environment as needed.
- The webhook path is a demo endpoint. Do not expose an unprotected n8n instance publicly.

## Test payload

Use this payload with the n8n webhook test endpoint while the Webhook node is listening:

```json
{
  "customer_phone": "919876543311",
  "customer_name": "Demo Customer",
  "message": "Hi, I am interested in buying a plot. My budget is around 80 lakh. Can you tell me about the available plot sizes?",
  "source": "whatsapp"
}
```

## Disclaimer

This repository is for educational and portfolio demonstration purposes only. Any project/property information in the demo dataset is fictional.
