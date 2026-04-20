# Clean Architecture Standards 🏗️

Ayni follows **Clean Architecture** principles to ensure the mobile app is independent of libraries, easy to test, and highly scalable.

## 📐 The Dependency Rule
Dependencies only point **inwards**. The Domain layer knows nothing about the UI or the Database.

```mermaid
graph RL
    Presentation[Presentation Layer / UI] --> Domain[Domain Layer / Logic]
    Data[Data Layer / Infrastructure] --> Domain
```

## 📦 Layer Breakdown

### 1. Domain Layer (The Core)
*Pure Kotlin - No Android Dependencies.*
- **Entities**: Business models (e.g., `Product`, `Transaction`).
- **Use Cases (Interactors)**: Single-purpose logic blocks (e.g., `FetchProductByBarcode`).
- **Repository Interfaces**: Definitions of how data should be handled (implemented by the Data layer).

### 2. Data Layer (The Implementation)
*Handles Data Sources.*
- **Repositories**: Implements Domain interfaces.
- **Supabase Service**: Remote API interaction.
- **Room Database**: Local cache for offline-first support.
- **Mappers**: Converts Data Models (JSON/Entity) to Domain Models.

### 3. Presentation Layer (The UI)
*User Interaction.*
- **Jetpack Compose**: Declarative UI components.
- **ViewModels**: Handles UI state and interacts with Use Cases.
- **UI State**: Immutable states representing the screen's data.

## 💉 Dependency Injection (Hilt)
We use **Hilt** to manage dependencies.
- **SingletonComponent**: For Supabase clients and Databases.
- **ViewModelComponent**: For Repository and Use Case injection into ViewModels.

## 🧪 Testing Strategy
- **Unit Tests**: Mandatory for **Domain Layer** (Use Cases). Goal: **70% Coverage**.
- **Integration Tests**: Verification of Repository behavior with Mocked Supabase APIs.
- **UI Tests**: Critical flow verification using Compose Testing library.

---
*Clean Code is a habit, not a goal.*
