# Transaction Recorder Agent

An AI-powered automation workflow built with **n8n**, **OpenRouter**, and **Google Sheets** that turns casual chat messages into structured financial records automatically.

## 📌 The Problem
Recording daily income and expenses in Google Sheets often feels like a hassle—opening the spreadsheet, filling in columns one by one, and trying to remember the right category for each transaction.

## 💡 The Solution
Instead of manual data entry, simply send a casual message in chat:
- *"Received 100k from mom"*
- *"Spent it on snacks"*

The AI Agent instantly processes the message and:
- **Detects the transaction type** (`Income` / `Expense`)
- **Assigns the category** automatically
- **Extracts the amount and date**
- **Saves the structured data** directly into Google Sheets

## 🛠️ Tools & Tech Stack
- **[n8n](https://n8n.io/)** — Workflow automation & orchestration
- **[OpenRouter](https://openrouter.ai/)** — AI model / LLM integration
- **Google Sheets** — Database & financial tracking log

## 🚀 How to Use
1. Import the workflow JSON file from this repository into your **n8n** instance.
2. Configure your credentials for **OpenRouter** and **Google Sheets**.
3. Connect the chat trigger node and set your target spreadsheet columns (e.g., `Date`, `Type`, `Category`, `Amount`, `Description`).
4. Activate the workflow and send your first transaction message!

## 📸 Preview
*(Opsional: tambahkan screenshot workflow n8n dan contoh hasil di Google Sheets di sini)*
![Workflow Preview](link-gambar-kamu.png)

## 💭 Project Philosophy
This isn't a massive enterprise project—but it's real, it works, and I use it every day. To me, this is the essence of automation: not about flashy technology, but about eliminating the small friction that wastes time every single day.

---
**Aura Nursyafa**  
AI Automation Engineer Specialist | Web Development  
*Have a business process that's still done manually? Let's connect!*
