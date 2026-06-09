# Estructura de Proyectos Flutter

> Aplica a todas las aplicaciones móviles desarrolladas con Flutter.
> Se sigue una arquitectura en capas (Clean Architecture simplificada) que separa
> la interfaz, la lógica de negocio y el acceso a datos.

---

## Estructura completa

```
proyecto_cliente/
├── android/                        # Config nativa Android (no tocar salvo integraciones)
├── ios/                            # Config nativa iOS (no tocar salvo integraciones)
├── assets/
│   ├── images/                     # PNG, WebP, JPG
│   ├── icons/                      # SVG, PNG de iconos de la app
│   └── fonts/                      # Fuentes locales
│
├── lib/
│   ├── main.dart                   # Punto de entrada: inicialización y arranque
│   │
│   ├── app/
│   │   ├── app.dart                # Widget raíz, providers globales
│   │   ├── router.dart             # Definición de rutas (go_router o Navigator 2.0)
│   │   └── theme.dart              # Tema completo: colores, tipografía, componentes
│   │
│   ├── core/                       # Código transversal sin lógica de negocio
│   │   ├── constants/
│   │   │   ├── app_constants.dart  # Constantes generales (timeouts, tamaños, etc.)
│   │   │   ├── api_endpoints.dart  # URLs de la API
│   │   │   └── asset_paths.dart    # Rutas a los assets (evita strings mágicos)
│   │   ├── errors/
│   │   │   ├── app_exception.dart  # Clase base de errores de la app
│   │   │   └── failure.dart        # Tipos de fallo (network, auth, server...)
│   │   └── utils/
│   │       ├── date_utils.dart
│   │       ├── string_utils.dart
│   │       └── validators.dart
│   │
│   ├── data/                       # Capa de datos: acceso a API y almacenamiento local
│   │   ├── models/                 # Clases con fromJson/toJson (lo que viene de la API)
│   │   │   ├── user_model.dart
│   │   │   └── reservation_model.dart
│   │   ├── datasources/            # Fuentes de datos concretas
│   │   │   ├── remote/
│   │   │   │   └── reservations_remote_datasource.dart
│   │   │   └── local/
│   │   │       └── auth_local_datasource.dart
│   │   └── repositories/          # Implementación de los repositorios
│   │       └── reservations_repository_impl.dart
│   │
│   ├── domain/                     # Lógica de negocio pura (sin Flutter, sin HTTP)
│   │   ├── entities/               # Entidades del negocio (sin fromJson, sin toJson)
│   │   │   ├── user.dart
│   │   │   └── reservation.dart
│   │   ├── repositories/           # Interfaces (contratos) de los repositorios
│   │   │   └── reservations_repository.dart
│   │   └── usecases/               # Casos de uso: una acción del negocio por archivo
│   │       ├── create_reservation.dart
│   │       ├── get_reservations.dart
│   │       └── cancel_reservation.dart
│   │
│   └── presentation/               # Capa de UI
│       ├── screens/                # Pantallas completas (una por ruta)
│       │   ├── home/
│       │   │   ├── home_screen.dart
│       │   │   └── widgets/        # Widgets usados solo en esta pantalla
│       │   │       └── featured_section.dart
│       │   ├── reservations/
│       │   │   ├── reservations_screen.dart
│       │   │   ├── reservation_detail_screen.dart
│       │   │   └── widgets/
│       │   └── auth/
│       │       ├── login_screen.dart
│       │       └── widgets/
│       ├── widgets/                # Widgets reutilizables entre pantallas
│       │   ├── app_button.dart
│       │   ├── app_input.dart
│       │   ├── loading_indicator.dart
│       │   └── error_view.dart
│       └── providers/              # Estado con Riverpod (o BLoC, según proyecto)
│           ├── auth_provider.dart
│           └── reservations_provider.dart
│
├── test/
│   ├── unit/                       # Tests de usecases y utils
│   ├── widget/                     # Tests de widgets
│   └── integration/                # Tests de flujos completos
│
├── .env                            # Variables de entorno (en .gitignore)
├── .env.example
├── pubspec.yaml                    # Dependencias declaradas
└── README.md
```

---

## Reglas de la estructura Flutter

### Capas y dependencias

Las dependencias entre capas van **en una sola dirección**:

```
presentation → domain ← data
```

- `presentation` conoce a `domain` (usa entidades y repositorios)
- `data` conoce a `domain` (implementa los repositorios)
- `domain` **no conoce** ni a `presentation` ni a `data`
- Nunca importar un archivo de `data/` directamente desde `presentation/`

### Carpeta `domain/`
- No importa nada de Flutter (`package:flutter/...`) — solo Dart puro
- Las entidades son clases simples: sin `fromJson`, sin dependencias externas
- Cada caso de uso (`usecase`) hace exactamente una cosa y vive en su propio archivo

### Carpeta `data/`
- Los `models` son los DTOs: tienen `fromJson` y `toJson` para comunicarse con la API
- Los `datasources` son los únicos que llaman a `http`, `dio` o `SharedPreferences`
- Los `repositories_impl` orquestan datasources y convierten models a entities

### Carpeta `presentation/`
- Las `screens` no contienen lógica de negocio: escuchan providers y componen widgets
- Los `providers` (Riverpod) o `blocs` son los únicos que llaman a casos de uso
- Sin lógica de transformación de datos en widgets — eso va en `utils/` o en el provider
- **Sin hardcoding de colores o estilos**: usar siempre `Theme.of(context)` o `AppTheme`

### Carpeta `core/`
- `asset_paths.dart` evita strings mágicos para los assets:

```dart
// ✅ BIEN — asset_paths.dart
class AssetPaths {
  static const String logoImage = 'assets/images/logo.webp'
  static const String placeholderImage = 'assets/images/placeholder.webp'
}

// En el widget:
Image.asset(AssetPaths.logoImage)

// ❌ MAL
Image.asset('assets/images/logo.webp')
```

### Tema y estilos
- Todos los colores, tipografías y espaciados del diseño se definen en `app/theme.dart`
- Nunca `Color(0xFF...)` hardcodeado en un widget
- Los tamaños de espaciado siguen una escala definida: `8, 16, 24, 32, 48`

```dart
// ✅ BIEN
Container(
  color: Theme.of(context).colorScheme.primary,
  padding: const EdgeInsets.all(AppSpacing.md), // AppSpacing.md = 16
)

// ❌ MAL
Container(
  color: Color(0xFF6750A4),
  padding: const EdgeInsets.all(16),
)
```

---

## Gestión de estado: cuándo usar qué

| Situación | Solución recomendada |
|---|---|
| Estado local de un widget (abrir/cerrar menú) | `StatefulWidget` o `ValueNotifier` |
| Estado de una pantalla (loading, datos) | `Riverpod AsyncNotifier` |
| Estado global (usuario autenticado, carrito) | `Riverpod Provider` global |
| Lógica compleja con muchos eventos | `BLoC` (si el equipo lo domina) |

No mezclar gestores de estado en el mismo proyecto sin justificación.
