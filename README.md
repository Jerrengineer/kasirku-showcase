# KasirKu Offline

**KasirKu Offline** is an offline-first Point of Sale (POS) application designed for small businesses. It runs locally without requiring an active internet connection or an external backend server, keeping product catalogs, sales transactions, and receipt history stored directly on the device.

> [!NOTE]
> This repository is the official public showcase for **KasirKu Offline**, featuring product information, key features, and project updates. It does **not** contain the private application source code.

---

## Product Overview

Small businesses and retail stalls often need a fast, reliable cashier system that continues working even without internet access. **KasirKu Offline** provides a clean, responsive cashier interface focused on everyday point-of-sale operations: managing products, processing cash transactions, printing receipts, and reviewing past sales—all stored locally on the device.

---

## Key Features

- **Product Management** — Manage product items and pricing stored locally for quick lookup during checkout.
- **Sales Transactions** — Fast cart and checkout workflow with cash payment calculation and automatic change computation.
- **Transaction History** — Browse and search past transactions by invoice number or date, with historical item/price snapshots and receipt reprinting.
- **Receipt Printing** — Built-in receipt preview and printing supporting standard **80mm** and **58mm** thermal paper formats, regular printers, and **Save as PDF** via browser print.
- **Offline-First Storage** — All store settings, products, transactions, and line items are persisted locally in **IndexedDB** with no external server or CDN dependency.

---

## Screenshots

_Screenshots of KasirKu Offline are not yet published in this repository and will be added here when available._

---

## Technology

- **HTML** — Single-page application structure and UI layout
- **CSS** — Responsive styling and dedicated `@media print` receipt formatting (58mm & 80mm thermal / A4 / PDF)
- **JavaScript** — Application logic, cart state, receipt rendering, and local data operations
- **IndexedDB** — Client-side offline database (`KasirKuDB`) for products, transactions, transaction items, and store settings
- **Capacitor** — Native runtime bridge (`@capacitor/core`, `@capacitor/android`) for packaging the web app for Android

---

## Platform

- **Browser** — Runs directly in modern web browsers as an offline-first web application.
- **Android** — Configured with Capacitor (`@capacitor/android`) to package the web application for Android devices.

---

## Project Status

**Active Development**

Core point-of-sale functionality—including local IndexedDB storage, product management, sales checkout, transaction history search, and receipt printing/reprinting (80mm & 58mm thermal formats, standard print, and PDF export)—is implemented, alongside Capacitor configuration for Android packaging.

---

## Contact

For questions, feedback, or product inquiries, please open an issue in this repository:

- **GitHub Issues:** [https://github.com/Jerrengineer/kasirku-showcase/issues](https://github.com/Jerrengineer/kasirku-showcase/issues)
