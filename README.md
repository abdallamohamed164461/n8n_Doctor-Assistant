# 🦷 Doctor Assistant — AI-Powered Appointment Booking Bot

An autonomous Telegram assistant that handles dental clinic appointment booking end-to-end — built on **n8n**, powered by **Claude (Anthropic)**, and integrated with **Google Calendar** and **Google Sheets**.

---

## The Problem

Small and mid-sized clinics lose time and revenue to manual scheduling: a receptionist (or the doctor themselves) has to answer the same questions over and over — *"Are you free Tuesday at 6?"*, *"How much is a filling?"*, *"Can I reschedule?"* — across calls and messages, often outside working hours, with no central record of who booked what.

**Doctor Assistant** replaces that manual back-and-forth with a Telegram bot that patients can message any time. It understands natural conversation in Egyptian Arabic, checks real availability before promising a slot, books directly into the clinic's calendar, and keeps a clean, always up-to-date log — with zero manual data entry.

---

## What It Does

| Capability | Description |
|---|---|
| 💬 Conversational intake | Collects patient name, phone number, service type, and preferred time through natural dialogue |
| 📅 Real-time availability check | Queries Google Calendar before confirming any slot — no double bookings |
| ✅ Confirmation-gated booking | Always asks the patient to confirm before finalizing an appointment |
| 🗓️ Automated calendar booking | Creates the event directly in Google Calendar with the correct duration per service |
| 📊 Automatic logging | Appends every booking to Google Sheets for easy tracking and reporting |
| ❌ Cancellation handling | Looks up an existing booking by phone number and cancels it in both Calendar and Sheets |
| 🩺 Safe boundaries | Never gives medical advice — redirects clinical questions straight to the doctor |
| 🗣️ Localized tone | Responds in warm, professional Egyptian Arabic, matching how a real front-desk assistant would speak |

---

## How It Works

```
Patient (Telegram)
      │
      ▼
Telegram Trigger  ──►  AI Agent (Claude)  ──►  Google Calendar (check / book / cancel)
                              │                 
                              ├─────────────►  Google Sheets (log / update status)
                              │
                              ▼
                    Send reply on Telegram
```

The AI Agent node is the brain of the workflow: it holds the clinic's working hours, service catalog, and pricing, and orchestrates the calendar and spreadsheet tools based on the conversation — with short-term memory per chat session so context isn't lost mid-conversation.

---

## Tech Stack

- **[n8n](https://n8n.io)** — workflow automation / orchestration engine
- **[Claude (Anthropic)](https://console.anthropic.com)** — conversational AI agent
- **Telegram Bot API** — patient-facing interface
- **Google Calendar API** — availability & booking
- **Google Sheets API** — persistent booking log

---

## Setup

This repository ships a **sanitized** workflow file — all credentials, calendar IDs, and sheet IDs have been stripped out. You'll need to connect your own accounts.

### 1. n8n
Create a free account on [n8n.io](https://n8n.io) (Cloud) or self-host it, then import the workflow:
`Workflows → Import from File → doctor_assistant.json`

### 2. Telegram Bot
Message [@BotFather](https://t.me/BotFather) on Telegram, run `/newbot`, and follow the prompts to get a **Bot Token**.
In n8n, open the **"Telegram Trigger"** and **"Send a text message"** nodes and create a new Telegram API credential using that token.

### 3. Anthropic API Key
Create an account at [console.anthropic.com](https://console.anthropic.com) and generate an API key.
In n8n, open the **"Anthropic Chat Model"** node and create a new Anthropic API credential with that key.

### 4. Google Calendar
Create a dedicated Google Calendar for bookings (e.g. "Patient Bookings") and copy its **Calendar ID** from *Settings → Integrate calendar*.
In n8n, open the **"Book Appointment1"**, **"Check Availability"**, and **"Cancel Appointment"** nodes, create a Google Calendar OAuth2 credential, and replace `YOUR_GOOGLE_CALENDAR_ID@group.calendar.google.com` with your calendar's ID.

### 5. Google Sheets
Create a spreadsheet with these exact column headers: `Name`, `phone`, `time `, `state`, `time will be taken`, `(booked/cancelled)`.
Copy the **Sheet ID** from the URL (between `/d/` and `/edit`).
In n8n, open the **"append in sheet"** and **"update"** nodes, create a Google Sheets OAuth2 credential, and replace `YOUR_GOOGLE_SHEET_ID` accordingly.

### 6. Customize the clinic profile
Open the **"AI Agent"** node and update the system message:
- Replace `[DOCTOR_NAME]` with your doctor's/clinic's name
- Adjust working hours, services, durations, and pricing to match your clinic

### 7. Activate
Save, activate the workflow, and message your bot on Telegram to test it end-to-end.

---

## Roadmap Ideas

- Multi-clinic / multi-doctor support with per-doctor calendars
- Automated reminder messages before appointments
- Waitlist handling when a preferred slot is full
- Admin dashboard for daily bookings

---

## License

This project is provided as-is for personal and commercial use. Adapt it freely to your own clinic's workflow.
