# Fund Tracker — TypeScript Financial Collection & XLSX Reporting Dashboard

![React](https://img.shields.io/badge/React_19-TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite_8-Framer_Motion-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![SheetJS](https://img.shields.io/badge/SheetJS-XLSX_Export-10B981?style=for-the-badge)

> Client-side charitable fund collection, reconciliation, and spreadsheet reporting dashboard engineered in strict TypeScript and React 19 with deterministic `.xlsx` exports.

## Architecture

```mermaid
flowchart LR
  UI["React 19 + TypeScript UI<br/>Validated Entry Forms & Filters"] --> STATE["Typed Ledger State<br/>Real-Time Totals & Reconciliation"]
  STATE --> XLSX["SheetJS (.xlsx) Exporter<br/>Deterministic Financial Reports"]
```

## Key Features

- Strict TypeScript models preventing currency/entry reconciliation errors.
- Interactive filtering, live balance calculations, and toast feedback (`react-hot-toast`).
- One-click Excel (`.xlsx`) financial sheet export via SheetJS (`xlsx`).

## Run Locally

```bash
npm install
npm run dev
npm run build
```

---
**Author:** [Ziad Sadawy](https://s3dawy.vercel.app) · [LinkedIn](https://linkedin.com/in/s3dawy)
