🧠 AI_JobHandoff_Agent

An intelligent multi-agent workflow that autonomously writes, reviews, and sends professional job application emails using Gemini 2.5 and SendGrid API.

🚀 Overview

AI_JobHandoff_Agent is an automated system designed to streamline the process of crafting and dispatching job application emails.
It uses a two-agent collaboration model:

Job Applicant Agent — Composes formal, polished job or internship emails.

Job Manager Agent — Reviews drafts for quality and sends the final email via SendGrid.

The agents communicate seamlessly using Gemini 2.5’s agentic workflow and perform task-specific reasoning to ensure every email is professional and tailored.

⚙️ Features

🤖 Autonomous Email Writing — Crafts personalized job application emails with the right tone and structure.

🧩 Multi-Agent Collaboration — Implements role-based handoff between the writer and reviewer.

📤 Automated Email Delivery — Sends finalized emails directly using SendGrid API.

🔄 End-to-End Workflow — From composition → evaluation → delivery — fully automated.

🧰 Tech Stack

Language: Python 3.11+

LLM Framework: Gemini 2.5 (via OpenAI-style SDK)

Email Service: SendGrid API

Environment Management: python-dotenv

Asynchronous Execution: asyncio
