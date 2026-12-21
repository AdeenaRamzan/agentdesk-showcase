<h1 align="center">AgentDesk</h1>
<p align="center"><b>A WhatsApp front desk for salons and clinics.</b><br>Answers in English and Arabic, books appointments, reminds customers, asks for Google reviews, and hands over to you when a person is needed.</p>

<p align="center">
  <img src="https://img.shields.io/badge/tests-44_passing-1d5e56?style=for-the-badge&labelColor=0b2a27" alt="44 tests passing">
  <img src="https://img.shields.io/badge/languages-English_%2B_Arabic-c9a46a?style=for-the-badge&labelColor=0b2a27" alt="English and Arabic">
</p>
<p align="center">
  <img src="https://img.shields.io/badge/Python-0b2a27?style=flat-square&logo=python&logoColor=c9a46a" alt="Python">
  <img src="https://img.shields.io/badge/FastAPI-0b2a27?style=flat-square&logo=fastapi&logoColor=c9a46a" alt="FastAPI">
  <img src="https://img.shields.io/badge/PostgreSQL-0b2a27?style=flat-square&logo=postgresql&logoColor=c9a46a" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/React-0b2a27?style=flat-square&logo=react&logoColor=c9a46a" alt="React">
  <img src="https://img.shields.io/badge/Tailwind-0b2a27?style=flat-square&logo=tailwindcss&logoColor=c9a46a" alt="Tailwind CSS">
  <img src="https://img.shields.io/badge/WhatsApp_Cloud_API-0b2a27?style=flat-square&logo=whatsapp&logoColor=c9a46a" alt="WhatsApp Cloud API">
  <img src="https://img.shields.io/badge/Groq-0b2a27?style=flat-square" alt="Groq">
</p>

<p align="center"><sub>Independent build by Adeena Ramzan, not client work. The source code is private; happy to walk through it on a call.<br>All screenshots use a made-up Dubai salon with sample data.</sub></p>

## The problem

Salons and clinics in the UAE and UK take most bookings on WhatsApp. Messages that arrive at night or during busy hours get slow replies, customers book elsewhere, and no-shows waste chair time.

## See it

<p align="center"><img src="assets/ui/overview.png" alt="Owner overview: value of bookings made by the assistant this week, after-hours messages, reminders, review requests, leads, and chats that need the owner" width="100%"></p>

<table>
  <tr>
    <td width="60%"><img src="assets/ui/inbox-arabic.png" alt="Inbox: an Arabic customer asks the price of a HydraFacial and books for tomorrow at 4 PM, all in Arabic" width="100%"></td>
    <td width="40%"><img src="assets/ui/try-it.png" alt="Try it: a phone simulator where the owner tests the assistant like a customer" width="100%"></td>
  </tr>
  <tr>
    <td width="60%"><img src="assets/ui/bookings.png" alt="Week calendar of appointments, with the ones booked by the assistant marked" width="100%"></td>
    <td width="40%"><img src="assets/ui/phone.png" alt="Dashboard on a phone: the owner has taken over a chat" width="100%"></td>
  </tr>
</table>

## What it does

| On WhatsApp | For the owner |
|---|---|
| Prices, hours, location and FAQ answers from the owner's own facts | Overview of what the assistant did this week |
| Books, cancels and moves appointments, never double-booking | Inbox with **Take over / Hand back to AI** |
| Replies in **English or Arabic** | Calendar, leads board, team logins |
| Reminder **24 hours before** | Settings with no code: hours, services, prices, FAQ |
| **Google review request** after the visit | WhatsApp alert for every booking, lead and handoff |
| "Can I talk to a person?" goes to the owner | Unanswered questions become one-click FAQ entries |

## How it works

```mermaid
flowchart LR
  W["💬 WhatsApp"] --> H["Webhook<br/>signature checked,<br/>duplicates ignored"]
  H --> A["🤖 LLM with tools<br/>main → fallback model"]
  A -. API down .-> R["Rule-based agent<br/>never goes silent"]
  A --> T["🐍 Python tools<br/>hours, capacity,<br/>own bookings only"]
  R --> T
  T --> D[("PostgreSQL<br/>one business per row")]
  D --> J["⏰ Jobs<br/>reminders, reviews"]
```

- **The model never does the checking.** It picks a tool; Python enforces opening hours, capacity and who owns which booking.
- **Says "I'll ask the team"** instead of guessing, and tells the owner what to add.
- **Many clients, one deployment.** Each business only ever sees its own data (tested).
- **Privacy:** customers can reply STOP; owners can erase a customer's data.

## Status (honest)

- 44 automated tests pass on SQLite and PostgreSQL 16.
- Not yet run with a live WhatsApp number or a real LLM key. Results from real use will be added here when they exist.
