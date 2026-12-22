# Dashboard Portofolio Proyek ME (PT BIMA)

A Next.js (App Router) dynamic dashboard application for monitoring mechanical and electrical (ME) project portfolios with aggregate S-curve analysis, realization variance, risk management, payment tracking, and contract document completeness.

## Features

- **Overview & KPI**: Real-time project portfolio metrics, contract value aggregates, progress tracking, stage distributions, and risk alerts.
- **Detail Proyek**: Full project inventory with stage breakdown, PIC assignment, status updates, problem tracking, action plans, and history logs.
- **Tracking Pembayaran**: Contract payment tracking with status filters (Lunas, Menunggu BAST, Proses tagihan, Tertahan / Perhitungan denda), AP numbers, and payment realization progress.
- **Kurva S Agregat & Interaktif**: Planned vs. actual cumulative progress curves with monthly hover inspection, deviation calculation, and period filtering.
- **Document Tracking & Quality**: Monitoring contract documentation readiness (BAST, SPK, BAP, invoices, etc.) and audit compliance.
- **Google Sheets & Firebase Sync**: Direct integration and Google OAuth authentication for updating project logs to Google Spreadsheets.
- **Dark / Light Mode**: Seamless theme switching with high-contrast accessibility and persistent state.

## Tech Stack

- **Framework**: Next.js 15+ (App Router)
- **Language**: TypeScript
- **Styling**: Tailwind CSS v4 & custom design system
- **Icons**: Lucide React
- **Animations**: Motion
- **Authentication & Cloud**: Firebase Auth & Google Sheets API

## Getting Started

Run the development server on port 3000:

```bash
npm run dev
```

Build for production:

```bash
npm run build
```
