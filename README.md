
# AI Expense Tracker

![n8n](https://img.shields.io/badge/n8n-Workflow_Automation-EA4B71)
![Google Gemini](https://img.shields.io/badge/Google-Gemini-4285F4)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E)
![Telegram](https://img.shields.io/badge/Telegram-Bot_API-26A5E4)
![Google Sheets](https://img.shields.io/badge/Google-Sheets-34A853)

## Project Overview

An AI-powered expense tracking system built with n8n, Google Gemini, JavaScript, Telegram, and Google Sheets.

The system transforms natural language text messages and voice recordings into structured expense records, reducing the need for manual financial data entry.

## Key Features

- Natural language expense extraction.
- Telegram text and voice message processing.
- AI-powered audio transcription using Google Gemini.
- Structured financial data extraction.
- JavaScript-based data normalization.
- Automated Google Sheets integration.
- Date and numerical amount normalization.
- Multilingual processing configured for English, Arabic, and Turkish.
- Automated Telegram response integration.

## System Architecture

```mermaid
flowchart TD
    A[Telegram Trigger] --> B{Message Type}
    B -->|Text| C[Text Processing]
    B -->|Voice| D[Download Voice File]
    D --> E[Gemini Audio Transcription]
    C --> F[AI Agent]
    E --> F
    G[Gemini Chat Model] -.-> F
    H[Google Sheets Read Tool] -.-> F
    F --> I[JavaScript Normalization]
    I --> J[Google Sheets]
    J --> K[Telegram Response]
```

## Project Demonstration

### 1. Telegram Voice Interface

Users can submit expense information through Telegram voice messages.

<img width="830" alt="Telegram Voice Message Interface" src="https://github.com/user-attachments/assets/c924c1c2-14f4-453a-82f3-976c63db41ce" />

### 2. Additional Demonstration

<img width="370" alt="Expense Tracker Demonstration" src="https://github.com/user-attachments/assets/1b249b1c-764f-418c-b89a-ca62ea8ac850" />

### 3. Automated Google Sheets Records

Extracted expense information is stored in a structured Google Sheets document.

<img width="569" alt="Automated Expense Records in Google Sheets" src="https://github.com/user-attachments/assets/bab46053-d10d-428c-a101-18b197e7d58e" />

## Technical Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow orchestration and automation |
| Google Gemini | Natural language processing and audio transcription |
| JavaScript | JSON parsing and data normalization |
| Telegram Bot API | User interaction and message delivery |
| Google Sheets API | Expense data storage and retrieval |
| JSON | Structured data exchange |

## Data Structure

The system extracts and normalizes four expense fields:

| Field | Description | Example |
|---|---|---|
| item | Product or service name | PlayStation |
| amount | Numerical expense amount | 1000 |
| store | Store or merchant name | GameStop |
| date | Transaction date in ISO format | 2025-08-24 |

## Repository Structure

```text
ai-expense-tracker/
├── workflows/
│   └── expense-tracker.json
├── .gitignore
└── README.md
```

## Installation and Configuration

### Prerequisites

- n8n instance (self-hosted or cloud)
- Telegram Bot API token
- Google Gemini API credentials
- Google Sheets OAuth2 credentials
- Google Sheets document

### Setup

1. Clone this repository or download the workflow JSON.

2. Import `workflows/expense-tracker.json` into n8n.

3. Create a Telegram bot using BotFather.

4. Configure Telegram, Google Gemini, and Google Sheets credentials in n8n.

5. Create a Google Sheets document with the following column headers:

```text
item | amount | store | date
```

6. Replace the existing spreadsheet references with your own document.

7. Select a supported Gemini model for audio transcription and language processing.

8. Test the workflow manually before activating it.

## Usage Examples

### English Text Input

```text
Bought a PlayStation for 1000 from GameStop on 2025-08-24.
```

### Arabic Text Input

```text
اشتريت سماعات بسعر 200 من أمازون بتاريخ 2025-08-24
```

### Turkish Text Input

```text
24 Ağustos 2025 tarihinde Migros'tan 500 TL'ye alışveriş yaptım.
```

### Example Structured Output

```json
{
  "item": "PlayStation",
  "amount": "1000",
  "store": "GameStop",
  "date": "2025-08-24"
}
```

Users can also provide equivalent expense information through Telegram voice recordings.

## Engineering Highlights

- Multimodal input processing.
- LLM-based information extraction.
- Structured JSON parsing.
- Conditional workflow routing.
- Date and numerical data normalization.
- External API integration.
- Automated data persistence.
- Low-code automation combined with custom JavaScript.

## Potential Applications

- Personal expense tracking.
- Small business expense recording.
- Voice-based financial data entry.
- Purchase documentation.
- Automated bookkeeping assistance.

## Future Improvements

- Automatic expense categorization.
- Multi-currency tracking.
- Monthly financial reports.
- Expense analytics dashboard.
- Duplicate transaction prevention.
- Improved input validation and error handling.
- Reliable transaction confirmation messages.
- Database integration using PostgreSQL.

## Project Status

Functional prototype demonstrating AI-powered expense extraction and spreadsheet automation.

Further validation and error-handling improvements are required before production deployment.

## Security

Configure API keys and authentication credentials directly in n8n.

Do not commit bot tokens, API keys, service account files, or private spreadsheet information to public repositories.

## Documentation

- [n8n Documentation](https://docs.n8n.io/)
- [Google Gemini API](https://ai.google.dev/gemini-api/docs)
- [Telegram Bot API](https://core.telegram.org/bots/api)
- [Google Sheets API](https://developers.google.com/workspace/sheets/api)

## Author

Developed by [Yaser Raslan](https://github.com/yasoking).

Mechatronics Engineering | AI Automation | Workflow Development | API Integration
