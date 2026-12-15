# Pakistan Telecommunication Authority (PTA) Mobile Device Tax Calculator

A full-stack web application built with **Next.js 16 (App Router)**, **TypeScript**, and **Tailwind CSS** that enables users to look up mobile device registration duties under Pakistan's Device Identification, Registration and Blocking System (DIRBS).

The system allows users to calculate and compare registration taxes applied by the Pakistan Telecommunication Authority (PTA) and Federal Board of Revenue (FBR) when registering devices using either a **National Identity Card (CNIC)** or an **International Passport entry**.

> **Important Statutory Disclaimer:** All tax amounts, duty rates, and phone market prices are reference values for demonstration purposes. They must be verified against official rates published on the official PTA DIRBS portal ([dirbs.pta.gov.pk](https://dirbs.pta.gov.pk)) prior to financial settlement.

---

## Academic Assignment Compliance

This codebase has been restructured into the instructor's starter repository conventions:
- **Pages Path:** All application pages reside in `src/app/(website)/(pages)/`.
- **Components Path:** All reusable layout components reside in `src/app/(website)/component/layout/`.
- **Styling Integrity:** `src/app/globals.css` is byte-identical to the instructor's starter repository.
- **Page Count:** Contains 15 comprehensive pages (exceeding the requirement of 11+).
- **Zero-Authentication Scope:** User login, registration, JWT sessions, and password hashing are excluded from scope. All features are open-access.
- **Graceful Cloud Fallback:** Environment variables for MongoDB and n8n are optional. The system executes with local FBR tariff slabs and in-memory caching if cloud services are offline or unconfigured.

---

## Features

- **Tax Calculation Engine**:
  - Side-by-side comparison of **CNIC Registration Duty** vs **Passport Concessional Duty**.
  - Total device acquisition cost breakdown: Base Price + PTA Duty.
  - Automatic savings calculation for passport-based registration.
  - Pakistani Rupee currency formatting (`Rs 125,000`) and localized timestamps.
- **Cascading Device Selection**:
  - Dynamic company dropdown (Apple, Samsung, Xiaomi, Infinix, Tecno, Google, Oppo, Vivo).
  - Dependent model dropdown that populates with verified models upon selecting a manufacturer.
- **AI Automation & Webhook Integration**:
  - Connects to an n8n workflow engine on Hostinger VPS to fetch tariff updates and generate AI analysis.
  - Graceful fallback to built-in FBR slabs if n8n is unreachable.
- **Hardware & IMEI Validation**:
  - 15-digit IMEI format validation with Type Allocation Code (TAC) extraction.
  - Mathematical Luhn Mod-10 checksum testing.
  - Pakistani cellular carrier frequency band charts (Jazz, Zong, Telenor, Ufone).
- **Search History & CSV Export**:
  - Audit trail of recently computed calculations loaded from MongoDB or memory cache.
  - 1-click recalculation and instant CSV export.

---

## Tech Stack

- **Framework**: Next.js 16 (App Router with Turbopack)
- **Language**: TypeScript (v5)
- **Styling**: Tailwind CSS (v4) with unmodified starter `globals.css`
- **Automation Engine**: n8n on Hostinger VPS
- **Database**: MongoDB Atlas (with in-memory fallback)
- **Deployment**: Vercel Edge

---

## Quick Start

### 1. Prerequisites
Ensure you have **Node.js 20+** and **npm 10+** installed.

### 2. Installation
```bash
npm install
```

### 3. Environment Setup (Optional)
```bash
cp .env.example .env.local
```
*(The application runs 100% autonomously with safe fallback defaults even without `.env.local`)*

### 4. Running the Development Server
```bash
npm run dev
```
Open [http://localhost:3002](http://localhost:3002) in your browser.

### 5. Production Build & Linting
```bash
# Static analysis check
npm run lint

# Production build
npm run build

# Start production server
npm run start
```

---

## Project Documentation

Comprehensive documentation adhering to all 17 university assignment sections is available in the `/docs` folder:
- `docs/PTA-Tax-Calculator-Documentation.md` (Markdown documentation)
- `docs/PTA-Tax-Calculator-Documentation.docx` (Microsoft Word format generated via dev tools)
# F26-AWD-Project
