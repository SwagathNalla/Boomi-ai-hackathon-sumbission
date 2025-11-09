Cloak — AI-Powered, Privacy-Preserving Business Intelligence

Cloak is a conversational Business Intelligence (BI) agent that lets users query their business data using natural language—without ever exposing that data to the cloud.

It solves the AI-Privacy Paradox: powerful AI insights require data, but regulated industries cannot send sensitive data outside their infrastructure. Cloak bypasses this limitation by sending only the database schema to the cloud LLM, while all SQL execution runs locally inside the user's environment.

Cloak transforms complex analytics into an intuitive chat experience, delivering instant insights and auto-generated charts with zero data leakage.

✅ Key Features
1. Conversational BI

Ask questions like:

“What are my 5 worst-selling products?”

“Show monthly sales trends this year”

“List top categories by revenue”

Cloak returns:

Natural-language insights

SQL-backed results

Auto-generated charts (bar, line, pie)

2. Zero-Data Exposure Architecture

Cloak uses a schema-only LLM workflow:

LLM sees only the database schema (no rows)

LLM generates SQL + structured output templates

A local executor runs SQL inside the user’s infra

Charts and insights are built securely from local results

3. Smart Two-Agent System

Cloak uses two decoupled AI agents:

SQL Agent — Converts natural language → precise, safe SQL

Chart Agent — Generates visualization-optimized SQL + chart specs

4. End-to-End Flow Using n8n + Gemini

Natural language → Gemini → SQL generation

PostgreSQL executes SQL locally

Data formatting and chart payloads generated via n8n Code nodes

Chat UI renders insights and charts in real time

🛠️ Tech Stack
Frontend

React conversational UI

Dark-mode analytics dashboard

Chart renderer for bar/line/pie charts

Secure webhook communication to n8n backend

Backend + Orchestration

n8n Workflow Engine

Multiple Gemini LLM nodes

Structured Output Parsers

Code nodes for merging text + chart payloads

Google Gemini 2.5 Pro / Free Tier

Natural language → SQL

Insight formatting

Chart specification generation

Database Layer

PostgreSQL (Northwind sample dataset + production swap-in)

SQL executed on-premise with zero cloud data access

Security Model

LLM receives only schema metadata

No production data leaves local environment

Full compliance for finance, audit, healthcare, and sensitive data use-cases

🚀 How Cloak Works

User asks a question in chat.

Cloak sends only:

previous_conversation

present_query

database schema

LLM produces:

Read-only, safe SQL

Output schema

Human-readable formatting template

SQL runs in the user’s local PostgreSQL instance.

n8n merges:

Text insight

Chart spec

Chart data

Results display in the frontend as chat + visual analytics.

🎥 Demo
Hosted Prototype

https://cloak-ai-analytics-d-8557.bolt.host/

Demo Datasource

https://github.com/pthom/northwind_psql

Executive Pitch Deck

Included in repo: Cloak Executive Pitch Deck.pdf

codebase github repo:https://github.com/SwagathNalla/BoomiAI-Hackathon
