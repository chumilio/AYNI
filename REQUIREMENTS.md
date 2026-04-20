# Product Requirements Document (PRD) - Ayni 📑

This document captures the functional and non-functional requirements to ensure the product solves the right problems for store owners.

## 🎯 Project Goal
To empower small and large store owners with a mobile-first inventory system that uses camera scanning to simplify operations and billing.

## 📋 Functional Requirements (FR)

### FR-01: Barcode Scanning
- The system must capture product barcodes using the mobile camera.
- Supported formats: EAN-13, UPC-A, QR Code.

### FR-02: Inventory Management
- Users can create, update, and delete product entries.
- Each product must have: Name, Category, Price, Stock Quantity, and Barcode.

### FR-03: Billing & Sales
- The user can select items to generate a digital "boleta" (receipt).
- The system must calculate totals and taxes automatically.

### FR-04: Multi-User Sync
- Data must synchronize in real-time across the Android app and the Web dashboard via Supabase.

## ⚙️ Non-Functional Requirements (NFR)

### NFR-01: Offline Capability
- The app must allow product lookup and basic movements without an active internet connection (using local cache).

### NFR-02: Performance
- Camera scanning response time should be under 200ms.
- Initial data sync should not block the UI.

### NFR-03: Security
- Store data must be isolated. Owners cannot access data from other stores (Supabase RLS).

### NFR-04: Reliability
- **70% Code Coverage** for business logic to ensure transaction safety.

## 👥 Stakeholders
- **Manu**: Product Owner & Mobile Lead.
- **Jose**: Backend & Integration Lead.
- **Gri**: Web Dashboard Lead.

---
*Standard Practice: Documentation is the blueprint of success.*
