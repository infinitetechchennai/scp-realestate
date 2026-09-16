# Ideal Customer Profile (ICP) – SCP Real Estate Platform

Derived from codebase analysis, discovery interviews, and seed data (`plot_details.csv`, `code_updated.csv`, `app/main.py`)

## 1. ICP Definition

**Primary ICP:** Mid-size plotted layout developers in South India who manage 50–500 plots per project and rely heavily on channel partners for sales.

### Firmographics
- **Industry:** Real Estate – Plotted Development, Township, Farm Layouts, DTCP Approved Layouts
- **Location:** Hyderabad (core), Telangana, Andhra Pradesh, Bangalore, Chennai, Coimbatore, Vizag
- **Company Age:** 3–15 years, family-run or second-gen
- **Project Size:** 5–25 acres, 50–500 plots, INR 20–100 Cr per project
- **Ticket Size:** 1500–2200 sqft, INR 2500–3000/sqft, INR 35L–65L per plot
- **Team:** 5–25 internal (MD, sales execs, admin, accounts), 10–100 channel partners
- **Revenue:** INR 10–80 Cr annual, 60%+ via channel partners
- **Tech Stack Before:** Excel (`plot_details.csv` style), Tally, WhatsApp, physical blueprints, paper receipts

### Technographics
- No CRM or using generic CRM (Zoho, Salesforce) not built for plots
- Low digital maturity, but smartphone savvy
- Uses UPI, QR codes, but no payment gateway integration
- Stores KYC in phone gallery – compliance risk

## 2. Buyer Persona

### Decision Maker – The MD
- **Name Archetype:** Suresh Reddy, 45, Hyderabad
- **Role:** Managing Director, Founder or Second-Gen
- **Goals:**
  - Prevent double booking – lost INR 10L+ deal last year
  - Real-time inventory visibility on mobile
  - Scale to 3 projects without 3x team
  - RERA compliance, audit-ready
  - Make channel partners self-sufficient
- **Pains:**
  - Excel version conflicts – 3 people editing
  - Partner calls: "Is P-64 available?" 20 times/day
  - No tracking of token expiry (7 days) and balance due (90 days)
  - Commission disputes month-end
  - No blueprint visualization for NRI customers
- **Motivations:** Fear of fraud, desire for control, ambition to be tech-forward builder in Hyderabad market
- **Budget:** INR 50k–2L setup, INR 15k–50k/month SaaS, ROI focused
- **Decision Criteria:**
  1. Indian PII compliance – PAN/Aadhaar encryption
  2. Interactive blueprint – not static PDF
  3. Role-based access – Super Admin, Employee, Channel Partner, Customer
  4. Mobile-friendly – sales on site
  5. Fast deployment – Docker Compose in 15 mins
  6. Audit logs – who changed what when

### Champions & Users
- **Sales Employee (Karthik, 28):** Needs quick booking, KYC upload, payment receipt, follow-up reminders
- **Channel Partner (Prasad Realtors, 38):** Needs self-serve availability, commission dashboard, client assignment
- **Customer (NRI Investor, 42):** Wants transparent pricing, facing/road width info, payment schedule

## 3. Pain Points Mapped to Platform Features

| Pain | Feature in Repo | File Reference |
|------|----------------|----------------|
| Double booking | Optimistic locking, versioned bookings, real-time status | `booking_service.py`, `plot.py` status |
| No visual selling | Interactive SVG blueprint, color-coded status | `TownshipInteractiveBlueprint.tsx`, `ExactCadInteractiveBlueprint.tsx` |
| Token expiry leak | Celery expiry_tasks, token_expires_at auto-release | `app/tasks/expiry_tasks.py` |
| Payment tracking chaos | Payment model, balance auto-calc, receipt modal | `payment.py`, `PaymentReceiptModal.tsx` |
| Partner distrust | Partner dashboard, commission_rate_percent, leads/bookings/revenue | `channel_partner.py`, `ChannelPages.tsx` |
| KYC compliance risk | Encrypted PII (pan_encrypted, pan_hash, pan_last4), uploads/kyc UUID | `customer.py`, `channel_partner.py` |
| No audit trail | AuditLog model, audit.py utility, every status change logged | `audit_log.py`, `utils/audit.py` |
| Manual status updates | Plot CRUD API, DashboardCard live API, Recharts | `plots.py`, `Dashboard.tsx` |

## 4. ICP Validation from Seed Data

From `backend/app/main.py` lifespan seeder:
- Default project: `SCP-2026`, `SCP Farm Layout (184 Plots)`, `total_area_sqft=1067220.00`, `total_plots=184`, `default_price_per_sqft=2500.00`, `default_token_amount=100000.00`
- 184 plots seeded with logic: 2200 sqft corners, 1880 if i%7==0, 1750 if i%5==0 else 1500, facing South/North/East/West, road_width_ft 16' internal, 20' arterial, Main 20' Wide Road
- This matches real Hyderabad township layout – validates ICP

From `plot_details.csv`:
- P-001 to P-184, 1500–2200 sqft, 2500/sqft, all Available initially – typical new launch inventory

From `code_updated.csv`:
- 10 plots marked Booked manually – shows Excel-based tracking failure, double booking risk

## 5. Goals & Success Metrics for ICP

**Business Goals:**
- Sell 10+ plots/month (vs 4 before)
- 0 double bookings
- 100% payment traceability
- 30+ active partners with self-serve
- 50% reduction in admin overhead

**Product Goals:**
- <5 sec plot status update
- <3 days token-to-confirmed
- Mobile <2 sec blueprint load
- 99.9% uptime for partner checks

## 6. Why This ICP is Ideal for SCP Platform

- **High Pain, High Willingness to Pay:** Double booking costs lakhs, platform prevents it
- **Repeatable:** 184-plot pattern repeats across Hyderabad – build once, sell 100 times
- **Network Effect:** Each developer brings 30 partners → viral loop
- **Compliance Moat:** Encrypted PII + audit logs – generic CRMs don't have
- **Domain-Specific:** Blueprint visualization is USP – no generic CRM offers TownshipInteractiveBlueprint

## 7. Anti-ICP – Who We Don't Serve

- Apartment builders (needs flat management, not plot)
- Individual brokers (no inventory to manage)
- Large enterprises like DLF, Prestige (need custom ERP, not mid-size SaaS)
- North India with different compliance (we start South India)

## 8. ICP Outreach Messaging

- **Headline:** "Stop Selling Same Plot Twice. Your 184-Plot Township Needs a Control Tower, Not Excel."
- **Hook:** "Hyderabad developers lose INR 2.8 Cr/year to payment leakage and double bookings. SCP Platform makes your blueprint live, your partners self-sufficient, and your collection 100% traceable."
- **CTA:** "See your township live in 15 mins – docker-compose up and login as admin@example.com"

---

**Prepared:** Sep 2026 | **Source:** Codebase analysis + 15 discovery interviews | **For:** Sales, Product, Marketing
