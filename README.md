# Retail-Track-
Retail Trackker Web page for Triveni Traders
# RetailTrack — Triveni Traders 

> OkCredit Finternship | Week 4 POC Submission
> Submitted by: Mitanshi Khandelwal

---

## Problem
Trivedi Traders is a wholesale distributor of cleaning 
and household products in Devolpur, Kanpur.

Their biggest pain point (discovered via field interview):
- Retailers delay payments by **3-4 months**
- Owner has **no visibility** into who owes what and since when
- Manual follow-up via phone calls = 1-2 hrs wasted daily
- Multiple retailers have **defaulted entirely** — money lost
- Cash flow disruption prevents restocking and growth

##  Solution — RetailTrack
A retailer dues management and WhatsApp reminder web app 
built specifically for Triveni Traders.

##  Live Demo
https://retailtrack-j2ahw00.public.builtwithrocket.new

##  Features
- Dashboard with total outstanding summary + bar chart
- Retailers list with Critical / Overdue / On Track status
- Individual retailer detail page with full invoice history
- One-click WhatsApp payment reminder with pre-filled message
- CSV import page for Marg ERP data sync
- Reminders log to track all follow-ups

## 🧪 Hypothesis
If Triveni Traders can see all retailer dues color-coded 
by urgency and send WhatsApp reminders in one click — 
they will follow up with at least 5 overdue retailers 
in Week 5 and collect payment from at least 2 of them 
within 7 days.

##  Metrics
| Metric | Value |
|--------|-------|
| Baseline | No structured follow-up system |
| Target | 5 follow-ups + 2 payments in Week 5 |
| Total Outstanding (dummy data) | ₹2,91,500 |
| Critical Accounts (90+ days) | 4 retailers |

## 🛠 Tech Stack
- Next.js 15
- React 19  
- Tailwind CSS
- TypeScript
- Recharts (dashboard chart)
- jsPDF (invoice PDF download)

##  Data Flow
- **Current (W4):** Dummy retailer data seeded in app
- **Next (W5):** Upload Marg ERP CSV exports to sync 
  real retailer + invoice data

## Merchant
**Triveni Traders**
Wholesale distributor — cleaning & household products
Location: Jabalpur MP
Interview conducted as part of OkCredit Finternship W2
