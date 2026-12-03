# 📊 Stock Analysis Agent (n8n)

A Telegram-based AI agent that sends a stock chart and an AI-generated technical analysis.

## Tools Used
- n8n
- Telegram Bot
- Google Gemini
- OpenAI (image analysis)
- chart-img API

## Setup
1. Import both JSON files from the `workflows` folder (Workflows → Import from file)
2. Add your own credentials (Telegram, Gemini, OpenAI, chart-img)
3. In the main workflow, open the **Get Chart** node and select the imported GetChart sub-workflow again
4. Activate the workflow and message your Telegram bot

## Disclaimer
Not financial advice. This is a learning project.
