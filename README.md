# 🤖 AI Agent for Merchant Duplicate Detection

## 📌 Project Overview

![n8n AI Agent Workflow Architecture](01_workflow_architecture.png)

This project is an AI-powered automation workflow built using **n8n, OpenAI, Google Sheets, and Gmail**.

The AI Agent analyzes merchant data stored in Google Sheets, identifies duplicate records, and automatically sends a Duplicate Merchant Data Report through Gmail.

The workflow also allows users to interact with the AI Agent through a chat interface and specify their preferred duplicate detection criteria.

## 🛠️ Tech Stack

- **n8n** – Workflow automation
- **OpenAI Chat Model** – AI-powered data analysis
- **Google Sheets** – Merchant data source
- **Gmail** – Automated report delivery
- **Simple Memory** – Conversational memory for the AI Agent

## 🔄 Workflow Architecture

1. User sends a message through the n8n chat interface.
2. AI Agent receives and processes the request.
3. Google Sheets retrieves merchant records.
4. AI Agent analyzes the retrieved data.
5. Duplicate merchant records are identified.
6. Gmail sends the Duplicate Merchant Data Report.
7. User can choose the deduplication criteria.

## ✨ Key Features

- AI-powered merchant data analysis
- Duplicate record identification
- Google Sheets integration
- Automated email report generation
- Conversational AI interface
- Flexible duplicate detection criteria

## 📊 Duplicate Detection Criteria

The workflow supports discussing duplicate detection based on:

- ORDERNUMBER
- ORDERNUMBER + ORDERLINENUMBER

The AI Agent can also provide a list of duplicate rows for review.

## 📂 Project Structure

```text
n8n-ai-agent-merchant-duplicate-detection/
│
├── README.md
│
├── workflows/
│   └── merchant_duplicate_detection.json
│
├── screenshots/
│   └── workflow.png
│
└── sample_data/
    └── sample_merchant_data.csv
```

## 🚀 How to Run the Project

1. Download the workflow JSON file from this repository.
2. Open your n8n instance.
3. Select Import from File.
4. Import the JSON workflow.
5. Configure your OpenAI credentials.
6. Configure Google Sheets credentials.
7. Configure Gmail credentials.
8. Execute the workflow using the n8n chat interface.

## 🔐 Security

- API keys and credentials are not included in this repository.
- Sensitive merchant information should not be shared publicly.
- Sample data should be used for demonstration purposes.

## 🎯 Project Objective

To automate merchant data quality analysis and duplicate identification using AI-powered workflow automation, reducing manual effort in data validation and reporting.

## 👨‍💻 Author

**Shivansh Singh**

Data Analyst | SQL | Python | Data Analytics | AI Automation
