# Estructura de Directorios del Proyecto 📂

Para mantener la **Clean Architecture**, el proyecto Android debe seguir esta organización de carpetas. Esto previene el "código espagueti" y facilita enormemente las pruebas.

```text
app/
└── src/
    └── main/
        └── java/com/ayni/
            ├── data/                 # Capa de Datos: Infraestructura y Fuentes
            │   ├── local/            # Room DB, SharedPrefs, DAOs
            │   ├── remote/           # API de Supabase, DTOs (Data Transfer Objects)
            │   ├── repository/       # Implementaciones de Repositorio
            │   └── mappers/          # Convertidores entre Modelos de Datos <-> Dominio
            │
            ├── domain/               # Capa de Dominio: Lógica de Negocio Pura
            │   ├── model/            # Entidades Kotlin puras (Producto, Recibo)
            │   ├── repository/       # Solo Interfaces (Abstracciones)
            │   └── usecase/          # Clases de Acción Única (AddProductUseCase)
            │
            ├── presentation/          # Capa de Presentación: UI y Ciclo de Vida
            │   ├── ui/               # Pantallas Compose, Componentes, Temas
            │   ├── viewmodel/        # Estado de pantalla y disparadores lógicos
            │   └── navigation/       # Host de navegación y definiciones de rutas
            │
            └── di/                   # Inyección de Dependencias (Módulos Hilt)
                ├── DataModule.kt
                ├── DomainModule.kt
                └── NetworkModule.kt
```

## 🏗 Explicación de Carpetas Clave

### `data/`
Aquí es de donde vienen los datos externos. Si cambiamos de Supabase a Firebase, solo tocamos esta carpeta. El resto de la aplicación permanece igual.

### `domain/`
La parte más importante de la app. Contiene los modelos que son la "Fuente de Verdad". Tiene **cero dependencias** de Android o librerías externas (excepto quizás Kotlin Coroutines/Inject).

### `presentation/`
Esta es la "piel" de la app. Usa Jetpack Compose para mostrar datos al usuario. Debe ser muy delgada; la mayor parte de la lógica reside en el `viewmodel` o en el `domain`.

---
*Estándares: La organización es la clave de la escalabilidad.*
