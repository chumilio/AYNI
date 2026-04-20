# Professional Development Guide & Roadmap 🚀

This document defines the high-standard engineering process for the Ayni Android project.

## 🛠 Tech Stack & Standards
- **Language**: Kotlin 1.9+
- **Architecture**: Clean Architecture (Layered)
- **UI**: Jetpack Compose
- **DI**: Hilt (Industry Standard)
- **Database**: Supabase + Room (Offline-first)
- **Testing**: JUnit5 + MockK (Target: 70% Coverage in Domain Layer)

## 📅 Standard SDLC Phases

### Phase 0: Discovery & Requirements 🔍
- [ ] Define User Personas (Store Owner, Employee).
- [ ] Document Functional Requirements (FR) and Non-Functional Requirements (NFR).
- [ ] Create UI/UX Wireframes (Figma).
- [ ] Design Database ERD (Entity Relationship Diagram).

### Phase 1: Enterprise Foundation 🧱 (Current)
- [ ] **Architecture Setup**: Implementation of Clean Architecture layers (Data, Domain, UI).
- [ ] **DI Framework**: Setup Hilt modules for Singleton/Activity scopes.
- [ ] **Linting**: Configure `ktlint` and `detekt` to enforce code quality.
- [ ] **Supabase Integration**: Setup Auth and Repository patterns for remote data.

### Phase 2: Core Scanning & Inventory 🔎
- [ ] ML Kit implementation for barcode scanning.
- [ ] Use Case: `GetProductByBarcode`.
- [ ] Use Case: `AddProductToInventory`.
- [ ] Room DB integration for local caching.

### Phase 3: Sales & Billing 🧾
- [ ] Use Case: `CalculateTransactionTotal`.
- [ ] PDF Generation logic for receipts.
- [ ] Cloud-Local synchronization logic.

## 🏁 Quality Gates (Industry Standard)

### Definition of Ready (DoR)
A task is ready to be worked on only if:
- [ ] It has a clear objective and acceptance criteria.
- [ ] UI designs are finalized (if applicable).
- [ ] Technical dependencies are cleared.

### Definition of Done (DoD)
A task is completed only if:
- [ ] Code follows Clean Architecture principles.
- [ ] **70%+ Unit Test coverage** for the corresponding business logic.
- [ ] Code passes linting checks (`ktlint`).
- [ ] PR is reviewed and approved by at least one peer.

---
*Follow the industry standard: "Measure twice, cut once."*
