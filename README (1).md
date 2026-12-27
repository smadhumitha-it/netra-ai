# 🛡️ Netra AI

**Officer-Controlled AI Honeypot for Cybercrime Suspect Identification and Profiling**

Netra AI helps investigators safely engage a simulated cyber-fraud suspect through an AI decoy persona. The system extracts suspect identifiers, checks them against previous case details, classifies the scam, calculates risk, and generates an investigation report.

## 🔗 Live Demo

https://netra-ai-bqsncc7sykqccewrivgjyr.streamlit.app/

Demo login: `officer / netra123`

## ✨ Key Features

- Officer approval before the honeypot chat starts
- 12 selectable decoy personas
- AI replies in English, Tamil and Tanglish
- Automatic extraction of UPI ID, phone number and Telegram ID
- Duplicate alert when a detail matches an old case
- AI scam classification with confidence and reason words
- Risk score with clear reasons
- Suspect link graph
- Evidence timeline and audit logs
- AI investigation summary
- Analytics dashboard with scam-type counts and percentages
- Masked case database with status, delete and CSV download
- Safety block for OTP, PIN, password and CVV values
- Downloadable investigation report

## 🛠️ Technologies Used

- Python
- Streamlit
- Google Gemini API
- SQLite
- HTML, CSS and JavaScript
- Flask

## 🔄 How It Works

1. The officer logs in and approves the operation.
2. A suitable decoy persona is selected.
3. The AI chats with a simulated scammer.
4. Suspect details are extracted and saved in the database.
5. Repeated details trigger a duplicate alert.
6. The system shows classification, risk, graph, timeline and summary.
7. The officer downloads the investigation report.

## 🔐 Safety

- Demo mode uses fake details only.
- Real OTP, PIN, password and CVV values are blocked.
- Personal details are masked in the case database.
- AI output is not final proof.
- Officer verification is mandatory.
- A real police database connection would require official permission and a secure API.

## 👥 Team Aran

- S. Madhumitha
- P. Jeya Shree

Sethu Institute of Technology
