# Security Alert Triage Agent

Autonomous AI agent for triaging security alerts using LangChain + Semantic Kernel. Auto-resolves low-severity alerts, enriches IOCs, and drafts playbooks.

Built with: Python/LangChain, Azure OpenAI, ReAct pattern, tool calling (KQL query, threat intel lookup).

## Features
- Ingests Sentinel alerts via webhook
- Decides: Benign / Escalate / Auto-remediate (35% auto-resolution rate)
- Human-in-the-loop for high-risk actions
- Memory + conversation history
- GitHub Actions for testing/deploy

## Architecture
![Agent Flow](https://via.placeholder.com/800x400?text=Alert+Ingest+->+ReAct+Agent+->+Tool+Call+->+Response+or+Escalate)

## Quick Start
```bash
pip install langchain langchain-openai python-dotenv
python agent.py --alert-json sample_alert.json
