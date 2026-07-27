
# AI Customer Support Agent

An autonomous AI-powered customer support agent built with n8n, designed to handle real-time customer queries for e-commerce brands — order tracking, FAQs, and smart escalation.

## Features

- 🤖 **Conversational AI** — Natural, context-aware responses powered by LLM (Groq/Llama 3.3)
- 📦 **Order Tracking** — Looks up live order status and delivery estimates from a connected data source
- ❓ **FAQ Handling** — Answers policy questions (returns, shipping, payment) from a structured knowledge base
- 🧠 **Memory** — Maintains conversation context within a session
- 🚨 **Smart Escalation** — Detects customer frustration and hands off to a human agent

## Tech Stack

- **Workflow Engine**: n8n
- **LLM**: Groq (Llama 3.3 70B)
- **Data Source**: Google Sheets (swappable with any database/CRM)
- **Memory**: Window Buffer Memory

## How It Works

1. Customer message triggers the workflow via chat interface
2. AI Agent processes intent and decides which tool to use
3. Tools query relevant data (order status or FAQ database)
4. Agent responds naturally, maintaining conversation context
5. If frustration is detected, the agent escalates to a human

## Use Case

Built as a demo for e-commerce brands looking to automate first-line customer support — reducing response time and freeing up human agents for complex queries.

## Customization

This agent can be adapted to:
- Any industry (real estate, SaaS, healthcare, etc.)
- Any data source (Shopify, Airtable, custom APIs, CRMs)
- Any communication channel (WhatsApp, Instagram, website chat)

![Workflow Screenshot](workflow-screenshot.png)

## Contact

Interested in a custom AI agent for your business? Reach out via [LinkedIn](your-linkedin-url) or [email](your-email).
