# Customer Request Management System

A modern customer request automation built with **n8n, Google Sheets, and Telegram**.

## Overview

This workflow collects customer requests through a customized web form, automatically stores submissions in Google Sheets, and sends instant notifications to a Telegram channel.

## Features

- Custom-styled customer request form
- Full name and email collection
- Request type selection
- Automatic Google Sheets data storage
- Instant Telegram notifications
- Automatic submission timestamps
- No manual data entry required

## Workflow Architecture

```text
       Customer Form
             |
             v
      n8n Form Trigger
             |
       +-----+-----+
       |           |
       v           v
 Google Sheets   Telegram
  Append Row    Notification
```

## Google Sheets Structure

Create a spreadsheet with these exact column headers:

1. Submitted At
2. Name
3. Email
4. Request Type
5. Message

## Requirements

- Self-hosted n8n
- Google account
- Google Sheets API enabled
- Google Drive API enabled
- Telegram bot
- Telegram channel where your bot has permission to post

## Installation

1. Download the workflow JSON file from this repository.
2. Open your n8n instance.
3. Import the JSON workflow.
4. Configure your Google Sheets OAuth2 credentials.
5. Select your own Google Spreadsheet and worksheet.
6. Configure your Telegram credentials.
7. Replace the Telegram Chat ID placeholder with your own channel username or ID.
8. Test the form submission.
9. Activate the workflow after successful testing.

## Important Notes

- Credentials are not included in the exported workflow.
- You must configure your own Google and Telegram accounts.
- Use your own Google Spreadsheet.
- Make sure your Telegram bot is an administrator of the destination channel with permission to post messages.
- Never publish API keys, bot tokens, or client secrets.

## Built With

- n8n
- Google Sheets
- Telegram

Created by **Orbyntal**.

Don't just work harder. Automate smarter.
