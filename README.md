<p align="center"><img src="assets/banner.jpg" alt="AgentDesk: your front desk, always open. A WhatsApp assistant and CRM for salons and clinics." width="100%"></p>

<p align="center">
  <img src="https://img.shields.io/badge/tests-84_passing-6a275c?style=for-the-badge&labelColor=250c20" alt="84 tests passing">
  <img src="https://img.shields.io/badge/languages-English_%2B_Arabic-f3a9c8?style=for-the-badge&labelColor=250c20" alt="English and Arabic">
  <img src="https://img.shields.io/badge/live-WhatsApp_Business_number-6a275c?style=for-the-badge&labelColor=250c20" alt="Tested on a live WhatsApp number">
</p>
<p align="center">
  <img src="https://img.shields.io/badge/Python-250c20?style=flat-square&logo=python&logoColor=f3a9c8" alt="Python">
  <img src="https://img.shields.io/badge/FastAPI-250c20?style=flat-square&logo=fastapi&logoColor=f3a9c8" alt="FastAPI">
  <img src="https://img.shields.io/badge/PostgreSQL-250c20?style=flat-square&logo=postgresql&logoColor=f3a9c8" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/React-250c20?style=flat-square&logo=react&logoColor=f3a9c8" alt="React">
  <img src="https://img.shields.io/badge/Tailwind-250c20?style=flat-square&logo=tailwindcss&logoColor=f3a9c8" alt="Tailwind CSS">
  <img src="https://img.shields.io/badge/WhatsApp_Cloud_API-250c20?style=flat-square&logo=whatsapp&logoColor=f3a9c8" alt="WhatsApp Cloud API">
  <img src="https://img.shields.io/badge/Groq-250c20?style=flat-square" alt="Groq">
</p>

<p align="center"><b><a href="https://agentdesk.synastralabs.com/login">Try the live demo</a></b><br>
Pick the sample salon or the sample clinic, then open <b>Try it</b> and chat like a customer. The demos are shared and run on sample data, so please don't type real personal details.</p>

<p align="center"><sub>Independent product build by Adeena Ramzan, not client work. The source code is private; happy to walk through it on a call.<br>All screenshots use a made-up salon and a made-up clinic with sample data.</sub></p>

## The problem

Salons and clinics in the UAE and UK take most bookings on WhatsApp. Messages that arrive late at night or in a busy afternoon get slow replies, customers book somewhere else, and no-shows waste chair time. Most owners also have no clean list of their customers, so sending the right offer to the right people is hard.

## Watch it book

<p align="center"><img src="assets/demo.gif" alt="A customer asks for a price, picks a time and gets a confirmed booking, first in English and then in Arabic" width="100%"></p>

## What it does

<p align="center"><img src="assets/tiles.png" alt="Answers day and night, checks then books, follows up, hands over to a person, sends offers only with consent, and copies your data to Google Sheets" width="100%"></p>

<details>
<summary><b>Full feature list</b></summary>

| On WhatsApp | For the owner |
|---|---|
| Prices, hours, location and FAQ answers from the owner's own facts | **Chats** with *Take over / Hand back to AI* |
| Books, cancels and moves appointments; Python checks opening hours and free slots before every booking | **Contacts** with tags, visits, notes and offer consent |
| Replies in **English or Arabic** | **Send** from the business number (approved template after 24 hours) |
| Reminder **24 hours before** | **Broadcast** to a tag, only to people who agreed, never to STOP |
| **Google review request** after the visit | **Google Sheets copy** by pasting one line, CSV downloads, Monday email report |
| "Can I talk to a person?" goes to the owner | **Own brand:** name, logo and colour |
| STOP / START / "delete my data" | Calendar, leads board, team logins, settings with no code |

</details>

## Inside the dashboard

<p align="center"><img src="assets/chats.jpg" alt="Chats: the assistant answers and books on WhatsApp; the owner can take over any chat" width="100%"></p>

<table>
  <tr>
    <td width="50%"><img src="assets/overview.jpg" alt="Overview: bookings made by the assistant and their value, after-hours chats, reminders and leads" width="100%"></td>
    <td width="50%"><img src="assets/contacts.jpg" alt="Contacts with tags, visits, booked value and offer consent" width="100%"></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/send.jpg" alt="Send from the business number: an approved template outside the 24-hour window, with a cost checkbox" width="100%"></td>
    <td width="50%"><img src="assets/broadcast.jpg" alt="Broadcast to a tag, only to customers who agreed, with Meta's template and cost rules on screen" width="100%"></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/own-brand.jpg" alt="The same dashboard in a client's own colour and name" width="100%"></td>
    <td width="50%"><img src="assets/reports.jpg" alt="Google Sheets copy by pasting one line, CSV downloads and a Monday email report" width="100%"></td>
  </tr>
</table>

## Also for clinics

The same app, set up for a sample dental and skin clinic with its own services, prices and FAQs. The assistant is told to pass medical questions to the team. The clinic and its patients are made up for the demo.

<table>
  <tr>
    <td width="50%"><img src="assets/clinic/chats.png" alt="Clinic chat: the assistant answers about insurance and the price of a teeth cleaning; the owner can take over" width="100%"></td>
    <td width="50%"><img src="assets/clinic/settings-services.png" alt="Clinic services and prices in English and Arabic, changed in Settings with no code" width="100%"></td>
  </tr>
</table>

## How it works

```mermaid
flowchart LR
  W["💬 WhatsApp"] --> H["Webhook<br/>signature checked,<br/>duplicates ignored"]
  H --> A["🤖 LLM with tools<br/>main → fallback model"]
  A -. API down .-> R["Rule-based agent<br/>never goes silent"]
  A --> T["🐍 Python tools<br/>hours, capacity,<br/>own bookings only"]
  R --> T
  T --> D[("PostgreSQL<br/>one business per row")]
  D --> J["⏰ Jobs<br/>reminders, reviews,<br/>Monday report"]
```

- **The model never does the checking.** It picks a tool; Python enforces opening hours, capacity and who owns which booking.
- **Says "the team will reply"** instead of guessing, and shows the owner the question to add to the FAQ.
- **Many clients, one deployment.** Each business only ever sees its own data (tested).
- **Follows WhatsApp's rules:** normal messages only within 24 hours of the customer's last message, approved templates otherwise, and Meta's per-message cost shown before any template or broadcast is sent.

## Status (honest)

- **84 automated tests pass**, including data separation between businesses, STOP rules for broadcasts and first messages, and the 24-hour rule.
- **Tested live** in December 2026 on a real WhatsApp Business number with a Groq key: the assistant received and answered customer messages.
- **Not tested live yet:** a broadcast or first message with a Meta-approved template, the Google Sheets copy in a real sheet, and the Monday email.
- No client results yet. Real numbers will be added here when they exist.
