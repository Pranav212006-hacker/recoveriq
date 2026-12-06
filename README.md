# RecoverIQ

Risk-ranked debt recovery for lenders. Built by **Team DuoLogic** (Pranav Shimpi and Prasad Shimpi) for **Quasar 5.0, PS01 FinTech**.

**Live prototype:** https://pranav212006-hacker.github.io/recoveriq/
**Pitch video:** https://youtu.be/TlIRuQHnViM

## What it does

- **Explainable risk score** for every overdue loan, with the reason behind each point
- **Routing:** high-risk cases go to field agents; low-risk cases get SMS, WhatsApp or email reminders
- **Allocation** by pin code, days past due (90+ to senior agents), workload and recovery rate
- **Agent app:** cases ranked by risk, GPS check-in, borrower notes typed or spoken in 8 languages, promises to pay, offline mode with sync
- **Paid only after gateway confirmation**, with duplicate callbacks ignored
- **RBI contact rules:** calls, visits and reminders only between 8 am and 7 pm, with daily and weekly reminder limits
- **Broken promises** flagged automatically and escalated
- **Manager views:** recovery dashboard, sentiment by state and city, allocation, audit log
- **Learning loop:** suggested score changes applied only after manager approval
- **Role-based access:** agents, branch manager, regional head and executive see different data

## Try it

Open the live link and pick a role on the sign-in screen. Open it in two tabs (an agent in one, a manager in the other) to see the same case update live.

All borrower data in the prototype is synthetic.

## Tech

Single-page HTML, CSS and JavaScript, with no build step. Data is kept in the browser (localStorage) for the prototype. The production plan uses a backend API, PostgreSQL, a payment gateway webhook and SSO with MFA.
