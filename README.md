
# Customer Request Management System

A practical customer request automation built with n8n, Google Sheets, and Telegram.

## Overview

This workflow automatically collects customer requests through a web form, saves each submission in Google Sheets, and sends an instant notification to a Telegram channel.

## Features

- Custom customer request form
- Automatic Google Sheets data storage
- Instant Telegram notifications
- Automatic submission timestamps
- No manual data entry

## Workflow Architecture

```text
Customer Form
      |
      v
   n8n Form Trigger
      |
      +------------------+
      |                  |
      v                  v
Google Sheets         Telegram
(Append Row)        (Send Message)
```

## Google Sheets Structure

The spreadsheet should contain these columns:

- Submitted At
- Full Name
- Email
- Request Type
- Message

## Requirements

- Self-hosted n8n
- Google account
- Google Sheets API enabled
- Google Drive API enabled
- Telegram bot
- A Telegram channel where the bot has permission to post messages

## Installation

1. Download the JSON workflow file.
2. Open your n8n instance.
3. Import the workflow.
4. Configure your Google Sheets OAuth2 credentials.
5. Select your Google Spreadsheet and worksheet.
6. Configure your Telegram credentials and channel Chat ID.
7. Test the workflow using the form.

## Important Notes

Credentials are not included in the exported workflow.

You must configure your own Google and Telegram credentials before activating the automation.

Never publish your API keys, bot tokens, or client secrets.

## Built With

- n8n
- Google Sheets
- Telegram

Created by **Orbyntal**.

Don't just work harder. Automate smarter.
