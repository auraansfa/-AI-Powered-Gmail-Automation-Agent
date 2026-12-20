# AI-Powered Gmail Automation Agent

An automated **n8n** workflow that captures incoming **Gmail** messages, extracts key information using an **AI Agent (OpenRouter)**, formats the payload with **JavaScript**, logs structured rows to **Google Sheets**, and sends real-time notifications via **Telegram**.

## 🎯 Goal
Automatically process and log incoming emails using AI—extracting key information, organizing it into a spreadsheet, and notifying the team in real time via Telegram.

## 🛠️ Tools & Tech Stack
- **Gmail Trigger ([n8n](https://n8n.io/))** — Captures new incoming emails automatically
- **AI Agent + [OpenRouter](https://openrouter.ai/) Chat Model** — Reads, analyzes, and extracts structured details based on defined prompts
- **Code Node (JavaScript)** — Transforms AI output into a clean, standardized object
- **Google Sheets (Append Row)** — Stores processed email records for tracking and reporting
- **Telegram (Send Message)** — Dispatches instant alerts to the team

## ⚙️ How It Works
1. **Email Capture:** The workflow triggers every time a new email arrives in Gmail.
2. **AI Processing:** The AI Agent (powered by OpenRouter) analyzes the email body and extracts key fields based on defined instructions.
3. **Data Structuring:** A JavaScript Code node formats the AI output into a clean object ready for storage.
4. **Logging to Sheets:** The structured record is appended as a new row in Google Sheets.
5. **Real-Time Alerts:** A Telegram message is sent immediately to notify the team about the processed email.

## 🚀 Setup & Usage
1. Import the workflow JSON file from this repository into **n8n**.
2. Connect credentials for **Gmail**, **OpenRouter**, **Google Sheets**, and **Telegram Bot**.
3. Set your target Google Sheet ID/columns and Telegram chat ID.
4. Activate the workflow and test with a sample incoming email.

## ✨ Result
Emails are processed, logged, and reported automatically—zero manual work, full visibility.

---
**Aura Nursyafa**  
AI Automation Engineer Specialist | Web Development  
[LinkedIn](https://www.linkedin.com/in/aura-nursyafa/)
