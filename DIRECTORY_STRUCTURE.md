# Project Directory Structure 📂

To maintain **Clean Architecture**, the Android project must follow this folder organization. This prevents "spaghetti code" and makes testing much easier.

```text
app/
└── src/
    └── main/
        └── java/com/ayni/
            ├── data/                 # Data Layer: Infrastructure & Sources
            │   ├── local/            # Room DB, SharedPrefs, DAOs
            │   ├── remote/           # Supabase API, DTOs (Data Transfer Objects)
            │   ├── repository/       # Repository implementations
            │   └── mappers/          # Convert Data Models <-> Domain Models
            │
            ├── domain/               # Domain Layer: Pure Business Logic
            │   ├── model/            # Pure Kotlin Entities (Product, Receipt)
            │   ├── repository/       # Interfaces only (Abstractions)
            │   └── usecase/          # Single Action Classes (AddProductUseCase)
            │
            ├── presentation/          # Presentation Layer: UI & Lifecycle
            │   ├── ui/               # Compose Screens, Components, Themes
            │   ├── viewmodel/        # Screen state and logic triggers
            │   └── navigation/       # NavHost and Route definitions
            │
            └── di/                   # Dependency Injection (Hilt Modules)
                ├── DataModule.kt
                ├── DomainModule.kt
                └── NetworkModule.kt
```

## 🏗 Key Folders Explanation

### `data/`
This is where external data comes from. If we change from Supabase to Firebase, we only touch this folder. The rest of the app remains the same.

### `domain/`
The most important part of the app. It contains the "Source of Truth" models. It has **zero dependencies** on Android or external libraries (except for maybe Kotlin Coroutines/Inject).

### `presentation/`
This is the "skin" of the app. It uses Jetpack Compose to show data to the user. It should be very thin, with most logic residing in the `viewmodel` or `domain`.

---
*Standards: Organization is the key to scalability.*
