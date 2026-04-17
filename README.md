# kopi-ai

A Telegram bot powered by N8N that helps you manage your Google Calendar and Gmail effortlessly through chat.

## Features

- **Calendar Management** - Create, view, update, and delete calendar events
- **Email Management** - Send, reply to, get, and delete Gmail messages
- **Telegram Integration** - Control everything through Telegram messenger
- **AI-Powered Assistant** - Casual and intelligent "Kopi" assistant handles your requests
- **Conversation Memory** - Maintains context across conversations using Postgres

## How It Works

1. Send a message to the Kopi bot on Telegram
2. The bot processes your request using OpenAI's language model
3. Performs actions on your Google Calendar and Gmail
4. Responds with results back in Telegram

## Supported Commands

### Calendar
- Create events (with or without attendees)
- View events on specific dates
- Update event times
- Delete events

### Email
- Send new emails
- Reply to existing messages
- Retrieve specific messages
- Delete messages

## Setup

### Prerequisites
- N8N instance running
- Telegram Bot Token
- Google Calendar OAuth2 credentials
- Gmail OAuth2 credentials
- OpenAI API key
- PostgreSQL database (for conversation memory)



## Architecture

- **Telegram Trigger** - Listens for incoming messages
- **Calendar Agent** - LangChain agent that interprets requests and routes to appropriate tools
- **Gmail Tools** - Send, reply, get, and delete email operations
- **Google Calendar Tools** - Create, get, update, and delete calendar events
- **Postgres Chat Memory** - Maintains conversation history per user
- **OpenAI Chat Model** - Powers the conversational AI

## Technologies

- N8N - Workflow automation
- LangChain - AI agent framework
- OpenAI GPT - Language model
- Google APIs - Calendar and Gmail integration
- PostgreSQL - Conversation storage
- Telegram Bot API

## License

See LICENSE file for details





