# Snapp — Enterprise Kotlin Multiplatform Architecture

> A reference guide for rebuilding the Snapp web application (React + shadcn/ui) as a production-grade Kotlin Multiplatform (KMP) project with **Jetpack Compose** on Android and **SwiftUI** on iOS.

---

## Table of Contents

1. [Core Principles](#1-core-principles)
2. [Technology Stack](#2-technology-stack)
3. [Project File Structure](#3-project-file-structure)
4. [Shared Layer Architecture](#4-shared-layer-architecture)
   - 4.1 [Data Models](#41-data-models)
   - 4.2 [API Client](#42-api-client)
   - 4.3 [Local Cache — SQLDelight](#43-local-cache--sqldelight)
   - 4.4 [Repository Layer](#44-repository-layer)
   - 4.5 [Use Cases](#45-use-cases)
   - 4.6 [Shared ViewModels](#46-shared-viewmodels)
   - 4.7 [Dependency Injection](#47-dependency-injection)
5. [Android Architecture](#5-android-architecture)
   - 5.1 [Application & DI Bootstrap](#51-application--di-bootstrap)
   - 5.2 [Navigation](#52-navigation)
   - 5.3 [Scaffold Shell](#53-scaffold-shell)
   - 5.4 [Screens & ViewModels](#54-screens--viewmodels)
   - 5.5 [Widget Rendering](#55-widget-rendering)
   - 5.6 [Form Fields](#56-form-fields)
6. [iOS Architecture](#6-ios-architecture)
   - 6.1 [App Entry & DI](#61-app-entry--di)
   - 6.2 [Navigation](#62-navigation)
   - 6.3 [Scaffold Shell](#63-scaffold-shell)
   - 6.4 [Screens & ViewModels](#64-screens--viewmodels)
   - 6.5 [Widget Rendering](#65-widget-rendering)
7. [Cross-Cutting Concerns](#7-cross-cutting-concerns)
   - 7.1 [Auth Token Flow](#71-auth-token-flow)
   - 7.2 [Theme from API](#72-theme-from-api)
   - 7.3 [Widget Data Key Flow](#73-widget-data-key-flow)
   - 7.4 [CRUD Action Flow](#74-crud-action-flow)
   - 7.5 [Error Handling](#75-error-handling)
8. [Step-by-Step Setup](#8-step-by-step-setup)
9. [Step-by-Step Build Process](#9-step-by-step-build-process)
10. [Key Architectural Decisions](#10-key-architectural-decisions)
11. [API Endpoint Reference](#11-api-endpoint-reference)
12. [Widget Type Registry](#12-widget-type-registry)

---

## 1. Core Principles

The Snapp web app's central insight is that **nothing is hardcoded**. Pages, navigation items, widgets, data keys, and layout all come from the server at runtime. The mobile architecture preserves this entirely — the app is a **shell that renders whatever the server describes**.

```
Server JSON  →  PageConfig  →  WidgetTree  →  WidgetHost (recursive)  →  Platform UI
```

The architecture follows **Clean Architecture** with four strict layers:

```
┌─────────────────────────────────┐
│     UI Layer                    │  Jetpack Compose (Android) / SwiftUI (iOS)
├─────────────────────────────────┤
│     ViewModel Layer             │  Platform wrappers over shared VMs
├─────────────────────────────────┤
│     Domain Layer        SHARED  │  Use cases, repository interfaces, domain models
├─────────────────────────────────┤
│     Data Layer          SHARED  │  Ktor API, SQLDelight cache, data models
└─────────────────────────────────┘
```

Everything below the UI is **shared Kotlin code** running identically on Android and iOS.

---

## 2. Technology Stack

| Concern | Library | Version |
|---|---|---|
| Language | Kotlin Multiplatform | **2.1.0** |
| Build system | Android Gradle Plugin | **8.8.x** |
| Async / concurrency | kotlinx-coroutines | **1.9.0** |
| Networking | Ktor Client | **3.0.3** |
| JSON serialization | kotlinx-serialization-json | **1.7.3** |
| Local database | SQLDelight | **2.0.2** |
| Dependency injection | Koin (KMP) | **4.0.1** |
| Swift/Kotlin interop | SKIE | **0.9.x** |
| Key-value storage | Multiplatform Settings | **1.2.0** |
| Logging | Napier | **2.7.1** |
| Android UI | Jetpack Compose (via BOM) | **2025.x BOM** |
| Android navigation | Navigation Compose | **2.8.x** |
| Android ViewModel | Lifecycle ViewModel | **2.8.x** |
| iOS UI | SwiftUI | **native (iOS 16+)** |
| iOS navigation | NavigationStack | **native (iOS 16+)** |

> All versions listed are the latest **stable** releases as of 2026. Always consult the official documentation before pinning.

---

## 3. Project File Structure

```
SnappApp/
│
├── gradle/
│   └── libs.versions.toml                  ← Single version catalog for ALL dependencies
│
├── shared/                                  ← KMP module — the core of the application
│   └── src/
│       ├── commonMain/kotlin/com/snapp/
│       │   │
│       │   ├── data/
│       │   │   ├── model/
│       │   │   │   ├── auth/               ← LoginRequest, LoginResponse, UserProfile
│       │   │   │   ├── layout/             ← LayoutConfig, NavItem, NavbarConfig, FooterConfig
│       │   │   │   ├── page/               ← PageConfig, PageWidget, PageLayout
│       │   │   │   ├── widget/             ← WidgetData, TableResponse, AggregateResponse
│       │   │   │   └── record/             ← RecordDetail, RecordData
│       │   │   │
│       │   │   ├── api/
│       │   │   │   ├── SnappApiClient.kt   ← All HTTP calls via Ktor
│       │   │   │   ├── ApiEndpoints.kt     ← Endpoint string constants
│       │   │   │   ├── request/
│       │   │   │   │   ├── TableRequest.kt     ← page, pageSize, sort, filters, search
│       │   │   │   │   ├── CreateRequest.kt    ← schemaType, record
│       │   │   │   │   ├── UpdateRequest.kt
│       │   │   │   │   └── DeleteRequest.kt    ← schemaType, recordIds[]
│       │   │   │   └── interceptor/
│       │   │   │       ├── AuthInterceptor.kt      ← injects Authorization: Bearer <token>
│       │   │   │       └── RefreshInterceptor.kt   ← handles 401 + silent token refresh
│       │   │   │
│       │   │   ├── db/
│       │   │   │   ├── SnappDatabase.sq        ← SQLDelight root schema
│       │   │   │   ├── CachedLayout.sq         ← layout JSON + TTL timestamp
│       │   │   │   ├── CachedPage.sq           ← page config JSON per slug
│       │   │   │   └── DatabaseDriverFactory.kt ← expect/actual entry point
│       │   │   │
│       │   │   ├── repository/
│       │   │   │   ├── AuthRepositoryImpl.kt
│       │   │   │   ├── LayoutRepositoryImpl.kt
│       │   │   │   ├── PageRepositoryImpl.kt
│       │   │   │   ├── WidgetDataRepositoryImpl.kt
│       │   │   │   └── RecordRepositoryImpl.kt
│       │   │   │
│       │   │   └── serializer/
│       │   │       └── ActionsSerializer.kt    ← flexible: accepts string[] or object[]
│       │   │
│       │   ├── domain/
│       │   │   ├── model/
│       │   │   │   ├── auth/               ← AuthState, User, Session (domain)
│       │   │   │   ├── page/               ← Widget (domain), Page, Layout
│       │   │   │   ├── widget/             ← WidgetContent (sealed): MetricContent,
│       │   │   │   │                             TableContent, ChartContent, etc.
│       │   │   │   └── record/             ← Record, FieldValue (sealed by field type)
│       │   │   │
│       │   │   ├── repository/             ← Interfaces only (Clean Architecture boundary)
│       │   │   │   ├── AuthRepository.kt
│       │   │   │   ├── LayoutRepository.kt
│       │   │   │   ├── PageRepository.kt
│       │   │   │   ├── WidgetDataRepository.kt
│       │   │   │   └── RecordRepository.kt
│       │   │   │
│       │   │   └── usecase/
│       │   │       ├── auth/
│       │   │       │   ├── LoginUseCase.kt
│       │   │       │   ├── LogoutUseCase.kt
│       │   │       │   ├── RefreshTokenUseCase.kt
│       │   │       │   └── ForgotPasswordUseCase.kt
│       │   │       ├── layout/
│       │   │       │   └── GetLayoutUseCase.kt
│       │   │       ├── page/
│       │   │       │   ├── GetPageConfigUseCase.kt
│       │   │       │   └── CollectWidgetDataKeysUseCase.kt  ← recursive tree walk
│       │   │       ├── widget/
│       │   │       │   ├── GetWidgetDataUseCase.kt
│       │   │       │   ├── GetTableDataUseCase.kt
│       │   │       │   └── GetAllWidgetDataForPageUseCase.kt ← orchestrates the whole tree
│       │   │       └── record/
│       │   │           ├── GetRecordUseCase.kt
│       │   │           ├── CreateRecordUseCase.kt
│       │   │           ├── UpdateRecordUseCase.kt
│       │   │           └── DeleteRecordUseCase.kt
│       │   │
│       │   ├── presentation/
│       │   │   ├── state/
│       │   │   │   ├── AuthUiState.kt          ← sealed: Idle | Loading | Success | Error
│       │   │   │   ├── PageUiState.kt
│       │   │   │   ├── WidgetUiState.kt
│       │   │   │   └── RecordUiState.kt
│       │   │   │
│       │   │   └── viewmodel/
│       │   │       ├── AuthSharedViewModel.kt
│       │   │       ├── LayoutSharedViewModel.kt
│       │   │       ├── PageSharedViewModel.kt
│       │   │       ├── WidgetDataSharedViewModel.kt
│       │   │       └── RecordSharedViewModel.kt
│       │   │
│       │   └── di/
│       │       ├── NetworkModule.kt        ← Koin: Ktor client + SnappApiClient
│       │       ├── DatabaseModule.kt       ← Koin: SQLDelight driver + DAO
│       │       ├── RepositoryModule.kt     ← Koin: impl → interface bindings
│       │       ├── UseCaseModule.kt        ← Koin: all use case constructors
│       │       └── ViewModelModule.kt      ← Koin: all shared ViewModels
│       │
│       ├── androidMain/kotlin/com/snapp/
│       │   ├── network/
│       │   │   └── HttpClientAndroid.kt    ← actual: OkHttp engine for Ktor
│       │   ├── db/
│       │   │   └── DatabaseDriverFactory.kt ← actual: AndroidSqliteDriver
│       │   └── di/
│       │       └── PlatformModule.kt       ← Android: context, file paths
│       │
│       └── iosMain/kotlin/com/snapp/
│           ├── network/
│           │   └── HttpClientIos.kt        ← actual: Darwin/NSURLSession engine
│           ├── db/
│           │   └── DatabaseDriverFactory.kt ← actual: NativeSqliteDriver
│           └── di/
│               └── PlatformModule.kt       ← iOS: NSUserDefaults path, etc.
│
├── androidApp/
│   └── src/main/
│       ├── kotlin/com/snapp/android/
│       │   │
│       │   ├── SnappApplication.kt         ← Koin startKoin() entry point
│       │   ├── MainActivity.kt             ← Single Activity, setContent, NavHost root
│       │   │
│       │   ├── di/
│       │   │   └── AndroidModule.kt        ← Android ViewModels, SavedStateHandle
│       │   │
│       │   ├── ui/
│       │   │   ├── theme/
│       │   │   │   ├── Theme.kt            ← Material3 theme, dynamic color support
│       │   │   │   ├── Color.kt
│       │   │   │   └── Typography.kt
│       │   │   │
│       │   │   ├── navigation/
│       │   │   │   ├── SnappNavHost.kt     ← NavHost with all composable destinations
│       │   │   │   ├── AppRoute.kt         ← sealed class: Login | Page(slug) | Record(id)
│       │   │   │   └── NavigationExtensions.kt
│       │   │   │
│       │   │   ├── scaffold/
│       │   │   │   ├── AppScaffold.kt      ← global shell: drawer + TopAppBar + footer
│       │   │   │   ├── TopBar.kt           ← hamburger, title, user icon + dropdown menu
│       │   │   │   ├── NavigationDrawer.kt ← API-driven nav items from LayoutConfig
│       │   │   │   └── AppFooter.kt
│       │   │   │
│       │   │   ├── screen/
│       │   │   │   ├── login/
│       │   │   │   │   ├── LoginScreen.kt
│       │   │   │   │   ├── ForgotPasswordScreen.kt
│       │   │   │   │   └── ResetPasswordScreen.kt
│       │   │   │   ├── generic/
│       │   │   │   │   └── GenericPageScreen.kt    ← reads slug, drives WidgetHost
│       │   │   │   ├── record/
│       │   │   │   │   └── RecordDetailScreen.kt
│       │   │   │   └── reports/
│       │   │   │       └── ReportsScreen.kt
│       │   │   │
│       │   │   └── widget/
│       │   │       ├── WidgetRegistry.kt           ← type String → @Composable renderer
│       │   │       ├── WidgetHost.kt               ← THE recursive renderer
│       │   │       ├── WidgetRenderContext.kt       ← widget, data, onAction
│       │   │       ├── WidgetAction.kt             ← sealed: LoadPage | OpenRecord | CRUD
│       │   │       ├── renderers/
│       │   │       │   ├── MetricWidgetView.kt
│       │   │       │   ├── TableWidgetView.kt      ← paged, search, sort, bulk actions
│       │   │       │   ├── CardWidgetView.kt       ← container → recursive WidgetHost
│       │   │       │   ├── FieldWidgetView.kt      ← dispatches to typed field composables
│       │   │       │   ├── AccordionWidgetView.kt  ← collapsible sections, recursive
│       │   │       │   ├── TabWidgetView.kt        ← tab container, recursive
│       │   │       │   ├── BarChartView.kt
│       │   │       │   ├── LineChartView.kt
│       │   │       │   ├── PieChartView.kt
│       │   │       │   └── ...                     ← one file per widget type
│       │   │       └── fields/
│       │   │           ├── TextFieldView.kt
│       │   │           ├── SelectFieldView.kt
│       │   │           ├── DateFieldView.kt
│       │   │           ├── ReferenceFieldView.kt   ← paginated autocomplete
│       │   │           └── ...
│       │   │
│       │   └── viewmodel/
│       │       ├── AuthViewModel.kt                ← Android VM wrapping AuthSharedViewModel
│       │       ├── LayoutViewModel.kt
│       │       ├── GenericPageViewModel.kt
│       │       └── RecordViewModel.kt
│       │
│       └── res/
│
└── iosApp/
    └── iosApp/
        │
        ├── SnappApp.swift                  ← @main, Koin init, WindowGroup
        │
        ├── DI/
        │   └── IosKoinSetup.swift          ← calls shared initKoin() before WindowGroup
        │
        ├── ViewModel/
        │   ├── AuthViewModel.swift         ← @MainActor ObservableObject wrapping shared
        │   ├── LayoutViewModel.swift
        │   ├── GenericPageViewModel.swift
        │   └── RecordViewModel.swift
        │
        ├── Navigation/
        │   ├── AppRouter.swift             ← @Observable router, enum Route
        │   └── RootView.swift              ← Login ↔ AppShell switch on auth state
        │
        ├── Scaffold/
        │   ├── AppShell.swift              ← NavigationStack + drawer ZStack + toolbar
        │   ├── SideDrawer.swift            ← 280pt slide-in drawer
        │   ├── TopToolbar.swift            ← logo, hamburger, user Menu
        │   └── AppFooter.swift
        │
        ├── Screen/
        │   ├── Login/
        │   │   ├── LoginView.swift
        │   │   └── ForgotPasswordView.swift
        │   ├── Generic/
        │   │   └── GenericPageView.swift   ← reads slug, renders widget tree
        │   ├── Record/
        │   │   └── RecordDetailView.swift
        │   └── Reports/
        │       └── ReportsView.swift
        │
        ├── Widget/
        │   ├── WidgetRegistry.swift        ← type String → (WidgetRenderContext) → AnyView
        │   ├── WidgetHost.swift            ← THE recursive renderer
        │   ├── WidgetRenderContext.swift
        │   ├── WidgetAction.swift
        │   ├── Renderers/
        │   │   ├── MetricWidgetView.swift
        │   │   ├── TableWidgetView.swift
        │   │   ├── CardWidgetView.swift
        │   │   ├── FieldWidgetView.swift
        │   │   ├── AccordionWidgetView.swift
        │   │   ├── TabWidgetView.swift
        │   │   ├── BarChartView.swift      ← uses Swift Charts
        │   │   └── ...
        │   └── Fields/
        │       ├── TextFieldView.swift
        │       ├── SelectFieldView.swift
        │       └── ...
        │
        └── Theme/
            ├── AppTheme.swift              ← applies API-driven theme as Environment
            └── ThemeColors.swift
```

---

## 4. Shared Layer Architecture

### 4.1 Data Models

Located in `shared/.../data/model/`, these are the **lingua franca** between network, cache, and both platform UIs.

| Model | Key Fields | Notes |
|---|---|---|
| `PageWidget` | `id`, `type`, `title`, `dataKey`, `options`, `components: List<PageWidget>?` | **Recursive** — `components` enables cards, accordions, tabs with nested widgets |
| `LayoutConfig` | `navbar`, `footer`, `theme` | API-driven shell — nav items, logo, footer links, brand colors |
| `PageConfig` | `title`, `layout`, `components: List<PageWidget>` | Top-level page descriptor from `/meta/page/:slug` |
| `TableResponse` | `records: List<JsonObject>`, `meta: PaginationMeta` | Raw record rows; parsed to domain `TableContent` |
| `AggregateResponse` | `aggregates: List<Aggregate>` | Used by metric widgets; `Aggregate` has `value`, `label`, `type` |

**Critical design decision:** `PageWidget.components` is `List<PageWidget>?` (nullable, recursive). This directly maps to the web JSON where cards contain tables, accordions contain cards, etc. Any nesting depth is supported without structural changes to the model.

**`ActionsSerializer`** lives in `data/serializer/`. The API sends `actions` as either `["new","edit"]` or `[{ "id": "new", "label": "Add" }]`. The custom serializer normalises both to `List<String>` so parsing never fails.

---

### 4.2 API Client

**`SnappApiClient.kt`** — single Ktor `HttpClient` wrapping all server communication.

**Setup:**
- Ktor engine is provided via `expect/actual` — `OkHttp` on Android, `Darwin` on iOS.
- Content negotiation plugin: `kotlinx.serialization.json` with `ignoreUnknownKeys = true`.
- Logging plugin: `Napier` adapter for `LogLevel.ALL` in debug, `LogLevel.NONE` in release.

**Auth flow inside the client:**
- `AuthInterceptor` reads the current token from `MultiplatformSettings` before every request and injects `Authorization: Bearer <token>`.
- `RefreshInterceptor` wraps the entire request pipeline: if the response is 401, it calls `POST /auth/refresh` once (with `HttpOnly` cookie). If refresh succeeds, it retries the original request with the new token. If refresh also returns 401, it emits an `unauthenticated` event to a shared `StateFlow` that both platform ViewModels observe.

**All API calls are `suspend` functions** returning typed domain models directly via Ktor's `body<T>()`. No manual JSON parsing anywhere.

**Endpoints defined in `ApiEndpoints.kt`:**
```
AUTH_LOGIN            = "/auth/login"
AUTH_LOGOUT           = "/auth/logout"
AUTH_REFRESH          = "/auth/refresh"
AUTH_LOST_PASSWORD    = "/auth/lost-password"
AUTH_RESET_PASSWORD   = "/auth/reset-password"
META_LAYOUT           = "/meta/layout"
META_PAGE             = "/meta/page/{slug}"
DATA_VIEW             = "/data/view/{dataKey}"
DATA_CREATE           = "/data/create"
DATA_UPDATE           = "/data/update/{schemaType}"
DATA_DELETE           = "/data/delete"
RECORD_GET            = "/record/{id}"
```

---

### 4.3 Local Cache — SQLDelight

**Schema tables:**

| Table | Purpose | TTL Strategy |
|---|---|---|
| `CachedLayout` | Serialized `LayoutConfig` JSON | 24 hours — stale-while-revalidate |
| `CachedPageConfig` | Per-slug `PageConfig` JSON | 15 minutes — stale-while-revalidate |
| `CachedSession` | Auth token, refresh token, expiry | Cleared on logout |

**`DatabaseDriverFactory`** is `expect/actual`:
- **Android actual:** `AndroidSqliteDriver(context, "snapp.db", SnappDatabase.Schema)`
- **iOS actual:** `NativeSqliteDriver(SnappDatabase.Schema, "snapp.db")`

**Cache-first strategy:**
1. Repository reads from SQLDelight immediately → emits cached value to `StateFlow`.
2. Simultaneously fetches from network.
3. On network success: updates cache, emits fresh value.
4. On network failure: cached value remains visible; error is emitted separately.

---

### 4.4 Repository Layer

**Interfaces** in `domain/repository/` define the contract. **Implementations** in `data/repository/` fulfil it using Ktor + SQLDelight. Use cases only depend on the interface — the implementation can be swapped (e.g., for testing) without touching any other layer.

`WidgetDataRepository` exposes:
- `getWidgetData(dataKey: String): Flow<WidgetContent>` — for metrics, charts, etc.
- `getTableData(dataKey: String, request: TableRequest): Flow<TableContent>` — for paginated tables with filters, sort, and search.

Both use `Flow` so pagination and background refresh are reactive.

---

### 4.5 Use Cases

Each use case is a single-responsibility class with one public `invoke()` (or named `execute()`) method. Key ones:

| Use Case | Location | Responsibility |
|---|---|---|
| `LoginUseCase` | `auth/` | POST credentials, store token in Settings |
| `GetLayoutUseCase` | `layout/` | Cache-first layout fetch, theme extraction |
| `GetPageConfigUseCase` | `page/` | Cache-first page config fetch |
| `CollectWidgetDataKeysUseCase` | `page/` | **Recursively walks `PageWidget.components`**, returns flat `List<Pair<dataKey, widgetType>>` |
| `GetAllWidgetDataForPageUseCase` | `widget/` | Calls `CollectWidgetDataKeysUseCase`, then for each key dispatches to `getWidgetData` or `getTableData`, returns `Map<String, WidgetContent>` keyed by `dataKey` |
| `CreateRecordUseCase` | `record/` | POST to `/data/create`, invalidates relevant page cache |
| `UpdateRecordUseCase` | `record/` | PUT to `/data/update/:schemaType` |
| `DeleteRecordUseCase` | `record/` | DELETE to `/data/delete` |

`CollectWidgetDataKeysUseCase` is the **shared algorithm** ensuring both platforms always fetch data for every widget in the tree, including deeply nested ones (table inside card inside accordion). It is tested once in `commonTest` and trusted everywhere.

---

### 4.6 Shared ViewModels

Plain Kotlin classes (no Android/iOS dependency) exposing `StateFlow<UiState>` properties and `suspend` methods.

**`PageSharedViewModel`:**
- `pageUiState: StateFlow<PageUiState>` — `Loading | Success(pageConfig, widgetData) | Error`
- `loadPage(slug)` — orchestrates `GetPageConfigUseCase` + `GetAllWidgetDataForPageUseCase`
- `loadMoreTableData(dataKey, page)` — incremental pagination
- `createRecord(dataKey, record)` — CRUD operations that re-fetch affected widget data after mutation

The `StateFlow` is the single output — both Android and iOS observe it in their own idiomatic way (Compose's `collectAsStateWithLifecycle` on Android, SKIE's `AsyncStream` → `@Published` on iOS).

---

### 4.7 Dependency Injection

All Koin modules are declared in `shared/.../di/`. Platforms add a small `PlatformModule` providing context-dependent bindings.

```
NetworkModule       Ktor HttpClient, SnappApiClient
DatabaseModule      DatabaseDriver, SnappDatabase, DAOs
RepositoryModule    AuthRepositoryImpl → AuthRepository, etc.
UseCaseModule       All use cases (constructor-injected with repositories)
ViewModelModule     All shared ViewModels (constructor-injected with use cases)
PlatformModule      Android: applicationContext / iOS: NSHomeDirectory path
```

The complete Koin graph is assembled once at startup and shared across both platforms with no duplication.

---

## 5. Android Architecture

### 5.1 Application & DI Bootstrap

`SnappApplication` (registered in `AndroidManifest.xml` as `android:name`) calls `startKoin { androidContext(this); modules(allModules) }`. This is the single Koin entry point. All ViewModels, use cases, and repositories are available from this moment on.

---

### 5.2 Navigation

**`AppRoute`** — sealed class entries:

| Route | Screen |
|---|---|
| `AppRoute.Login` | `LoginScreen` |
| `AppRoute.ForgotPassword` | `ForgotPasswordScreen` |
| `AppRoute.Page(slug: String)` | `GenericPageScreen` (the universal page) |
| `AppRoute.Record(id: String)` | `RecordDetailScreen` |
| `AppRoute.Reports` | `ReportsScreen` |

**`SnappNavHost`** registers one `composable(...)` block per route. The nav graph is **statically declared** but content is **dynamically driven** by the API. When the layout API returns new nav items, clicking them triggers `navController.navigate(AppRoute.Page(slug))` — no app update needed for new pages.

---

### 5.3 Scaffold Shell

**`AppScaffold`** is the global authenticated shell:

```
ModalNavigationDrawer
  └── Scaffold
        ├── TopAppBar
        │     ├── IconButton(Menu) → opens drawer
        │     ├── Text(logoText from API)
        │     └── IconButton(User) → DropdownMenu(Profile, Logout)
        ├── Content slot (NavHost destination renders here)
        └── AppFooter (text + links from API)
```

`NavigationDrawer` renders `LayoutConfig.navbar.nav` items. Each item maps its `route` to `AppRoute.Page(slug)`. The selected state highlights the item matching `currentPageSlug`. This is the mobile equivalent of the web's sidebar driven by `GET /meta/layout`.

---

### 5.4 Screens & ViewModels

**`GenericPageViewModel`** is an Android `ViewModel` that wraps `PageSharedViewModel` from Koin. It receives the slug from `SavedStateHandle` (safe for process death) and exposes `uiState: StateFlow<PageUiState>` by delegating to the shared VM.

**`GenericPageScreen`** observes `uiState.collectAsStateWithLifecycle()` and renders:

```
when (uiState) {
  Loading → CircularProgressIndicator centered
  Error   → Error card with retry button
  Success → Column {
      Text(page.title)
      KpiCardsRow (top-level metric widgets)
      forEach(page.components) { WidgetHost(widget, widgetData) }
  }
}
```

---

### 5.5 Widget Rendering

This is the core mobile pattern. It directly mirrors the web's `widgetRegistry` + `WidgetRenderer` + recursive container widgets.

---

#### `WidgetRegistry.kt`

```
Map<String, (WidgetRenderContext) -> Unit>
```

Populated at app start in `SnappApplication` by calling `WidgetRegistry.registerDefaultWidgets()`. Every key matches the API `type` field exactly. Adding a new widget type is a single `register("new-type") { ... }` call — nothing else changes.

---

#### `WidgetRenderContext`

Data passed into every renderer:

| Field | Type | Purpose |
|---|---|---|
| `widget` | `PageWidget` | Config: type, title, dataKey, options, components |
| `widgetData` | `WidgetContent?` | Fetched data resolved from `dataKey` |
| `onAction` | `(WidgetAction) -> Unit` | Pagination, CRUD, navigation events |
| `childDataProvider` | `(String) -> WidgetContent?` | Lets containers pass child data by dataKey |

---

#### `WidgetHost.kt` — The Recursive Renderer

```
WidgetHost(widget, widgetData) {
    val renderer = WidgetRegistry[widget.type] ?: DefaultWidgetCard
    renderer(WidgetRenderContext(widget, widgetData[widget.dataKey], onAction))
}
```

Container renderers (`CardWidgetView`, `AccordionWidgetView`, `TabWidgetView`) receive `widget.components` and call `WidgetHost` for each child — the **same mutual recursion pattern** as the web:

```
GenericPageScreen
  └── WidgetHost(customerCardWidget)          ← type = "card"
        └── CardWidgetView
              └── WidgetHost(tableWidget)     ← type = "table", recursive
                    └── TableWidgetView
```

---

#### `TableWidgetView.kt`

Handles all table complexity:
- **Data source:** `TableContent` from `WidgetRenderContext.widgetData`
- **Pagination:** `onAction(WidgetAction.LoadPage(dataKey, nextPage))` triggered on last visible item
- **Search:** debounced text field → `onAction(WidgetAction.Search(dataKey, query))`
- **Sort:** column header tap → `onAction(WidgetAction.Sort(dataKey, column, direction))`
- **Row tap:** `onAction(WidgetAction.OpenRecord(id))` → screen navigates to `RecordDetailScreen`
- **Add:** floating action button → bottom sheet `SlideFormSheet` with auto-generated fields from `widget.options.fields`
- **Delete:** long-press selection → confirmation dialog → `onAction(WidgetAction.DeleteRecords(...))`
- **Export:** downloads CSV or JSON from `TableContent.records`

---

### 5.6 Form Fields

`FieldWidgetView` dispatches to specific composables based on `widget.type`:

| Field Type | Composable |
|---|---|
| `text`, `email`, `phone` | `OutlinedTextField` |
| `textarea` | `OutlinedTextField(maxLines = n)` |
| `number` | `OutlinedTextField(keyboardType = Number)` |
| `select` | `ExposedDropdownMenuBox` |
| `radio` | `RadioGroup` composable |
| `date`, `datetime` | `DatePickerDialog` / `DateTimePickerDialog` |
| `checkbox` | `Checkbox` with label |
| `range` | `Slider` |
| `reference` | Paginated `AutocompleteField` (fetches from `POST /data/view/:refDataKey`) |
| `rich-text` | Embedded Compose rich text editor |

---

## 6. iOS Architecture

### 6.1 App Entry & DI

**`SnappApp.swift`** calls `IosKoinSetup.doInitKoin()` (a top-level Kotlin function exposed from `iosMain` via `@OptIn(ExperimentalNativeApi::class)`) **before** returning the `WindowGroup`. This ensures the full Koin graph — including all shared modules — is ready before any SwiftUI view is constructed.

SKIE is configured in `shared/build.gradle.kts`. It automatically generates:
- Swift `enum` types from Kotlin `sealed interface` / `sealed class`
- `AsyncStream<T>` wrappers from Kotlin `Flow<T>` (no manual collect/cancel code needed)
- `async`/`await` Swift functions from Kotlin `suspend` functions

---

### 6.2 Navigation

**`AppRouter.swift`** — `@Observable final class`:

```swift
enum Route {
    case page(slug: String)
    case record(id: String)
    case reports
}
```

Holds `path: [Route]` (fed to `NavigationStack`) and `isLoggedIn: Bool`. Injected as `@Environment(\.appRouter)` so any view can call `router.push(.page(slug: "customers"))` without a direct reference.

**`RootView.swift`** switches based on `router.isLoggedIn`:
- `false` → `LoginView()`
- `true` → `AppShell()` (containing the full `NavigationStack`)

The auth state change causes SwiftUI to replace the entire view hierarchy — clean with no manual cleanup.

---

### 6.3 Scaffold Shell

**`AppShell.swift`:**

```
ZStack(alignment: .leading) {
    NavigationStack(path: $router.path) {
        GenericPageView(slug: "dashboard")  ← initial destination
            .navigationDestination(for: Route.self) { route in
                switch route {
                case .page(let slug):  GenericPageView(slug: slug)
                case .record(let id): RecordDetailView(id: id)
                case .reports:        ReportsView()
                }
            }
            .toolbar { TopToolbar() }
    }

    if isDrawerOpen {
        SideDrawer()
            .transition(.move(edge: .leading))
    }
}
```

`SideDrawer` renders `layoutVM.layoutState.navbar.nav` items. Each item calls `router.push(.page(slug: item.slug))` and dismisses the drawer.

---

### 6.4 Screens & ViewModels

**`GenericPageViewModel.swift`** — `@MainActor final class ... ObservableObject`:

Holds the shared `PageSharedViewModel` from Koin via `@Injected`. SKIE converts the shared `StateFlow<PageUiState>` into a Swift `AsyncStream`. The `@MainActor` class collects it on `Task.init` and assigns to `@Published var uiState: PageUiState`.

**`GenericPageView.swift`:**

```swift
var body: some View {
    switch viewModel.uiState {
    case .loading:
        ProgressView()
    case .error(let message):
        ErrorView(message: message, onRetry: viewModel.retry)
    case .success(let page, let widgetData):
        ScrollView {
            VStack(alignment: .leading) {
                Text(page.title).font(.title2)
                KpiCardsRow(widgets: topLevelMetrics, values: widgetValues)
                ForEach(widgetsToRender) { widget in
                    WidgetHost(widget: widget, widgetData: widgetData)
                }
            }
        }
    }
}
```

---

### 6.5 Widget Rendering

**`WidgetRegistry.swift`:**

```swift
final class WidgetRegistry {
    static let shared = WidgetRegistry()
    private var builders: [String: (WidgetRenderContext) -> AnyView] = [:]

    func register(_ type: String, builder: @escaping (WidgetRenderContext) -> AnyView)
    func get(_ type: String) -> ((WidgetRenderContext) -> AnyView)?
    func registerDefaultWidgets()
}
```

Registration happens in `SnappApp.swift` before the `WindowGroup`. Same type keys as Android — `"metric"`, `"table"`, `"card"`, `"accordion"`, `"tabs"`, `"bar-chart"`, etc.

**`WidgetHost.swift`:**

```swift
struct WidgetHost: View {
    let widget: PageWidget
    let widgetData: [String: WidgetContent]

    var body: some View {
        let context = WidgetRenderContext(widget, widgetData[widget.dataKey], onAction)
        let renderer = WidgetRegistry.shared.get(widget.type)
                       ?? WidgetRegistry.shared.get("default")!
        renderer(context)
    }
}
```

Container types call `WidgetHost` recursively for their children, same as Android:

```
GenericPageView
  └── WidgetHost(customerCardWidget)
        └── CardWidgetView
              └── WidgetHost(customersTableWidget)   ← recursive
                    └── TableWidgetView
```

**`TableWidgetView.swift`** uses `List` with `.refreshable`, `.searchable`, `.onAppear` on the last row for infinite scroll, sheet presentation for add/edit forms, and `confirmationDialog` for delete.

**Charts** use **Swift Charts** (native, iOS 16+) for all chart widget types.

---

## 7. Cross-Cutting Concerns

### 7.1 Auth Token Flow

```
Login
  → AuthSharedViewModel.login()
    → LoginUseCase (POST /auth/login)
      → Store token in MultiplatformSettings (shared)
        → Emit AuthUiState.Success
          → Platform AuthViewModel observes
            → router.isLoggedIn = true
              → Navigate to home page
```

Token is stored in **MultiplatformSettings** (wraps `EncryptedSharedPreferences` on Android, `Keychain` via `UserDefaults` on iOS).

Every subsequent request: `AuthInterceptor` reads token from MultiplatformSettings → injects `Authorization: Bearer`.

401 handling: `RefreshInterceptor` → `POST /auth/refresh` → retry once → if fails, `AuthSharedViewModel` emits `unauthenticated` → both platform VMs observe → clear token → navigate to Login.

---

### 7.2 Theme from API

`GET /meta/layout` returns:
```json
{
  "theme": {
    "primaryColor": "#FF5733",
    "secondaryColor": "#2ECC71",
    "font": "Inter",
    "dark": { ... },
    "light": { ... }
  }
}
```

- **Android:** `LayoutViewModel` converts hex colors to Compose `Color`, builds a `ColorScheme`, and passes it to `MaterialTheme { ... }` wrapping the entire `AppScaffold`.
- **iOS:** `AppTheme.swift` maps colors to a custom `EnvironmentKey`. `AppShell` applies `.environment(\.appTheme, theme)` so all views inherit it.

Both platforms re-apply the theme whenever the layout is re-fetched (e.g., on next app launch).

---

### 7.3 Widget Data Key Flow

How the JSON tree becomes rendered widgets with live data:

```
1. GET /meta/page/:slug
   → PageConfig.components (tree of PageWidget)

2. CollectWidgetDataKeysUseCase
   → Recursive tree walk
   → Flat list of (dataKey, widgetType) pairs (includes nested widgets)

3. For each (dataKey, type):
   → type in ["table","list","comprehensiveTable"]?
       → POST /data/view/:dataKey { page, pageSize, sort, filters, search }
   → else:
       → POST /data/view/:dataKey {}

4. Results assembled into Map<String, WidgetContent>

5. PageSharedViewModel emits PageUiState.Success(pageConfig, widgetData)

6. UI: WidgetHost(widget) looks up widgetData[widget.dataKey]
   → passes to renderer
   → renderer displays the data
```

A nested table inside a card is automatically included in step 2 because `CollectWidgetDataKeysUseCase` recurses through `widget.components`. The data is loaded before rendering begins.

---

### 7.4 CRUD Action Flow

Widgets emit strongly-typed `WidgetAction` events up to the screen's ViewModel:

```
TableWidgetView taps "Add" row
  → onAction(WidgetAction.CreateRecord(dataKey, newRecord))
    → GenericPageViewModel.handleAction()
      → CreateRecordUseCase.execute()
        → POST /data/create
          → on success: re-fetch widgetData for dataKey
            → PageUiState.Success re-emitted with fresh data
              → Table recomposes with new row
```

This is intentionally one-directional. Widgets never call use cases or repositories directly — they only emit actions. The ViewModel owns all side effects.

---

### 7.5 Error Handling

**`AppError`** (shared sealed class):

| Type | Trigger | Platform behaviour |
|---|---|---|
| `NetworkError` | No connectivity | Toast + retry button |
| `HttpError(code, message)` | 4xx/5xx responses | Toast with server message |
| `AuthError.Unauthenticated` | 401 after refresh fails | Navigate to Login |
| `AuthError.Forbidden` | 403 response | "Access Denied" screen |
| `ParseError` | Malformed JSON | Log + fallback to cached data |
| `ValidationError(fields)` | 422 from server | Inline field error messages in forms |

Each platform's ViewModel maps `AppError` to a localised `String` for display. The `ParseError` case is particularly important: with `ignoreUnknownKeys = true` in the Ktor JSON config, unknown API fields are silently ignored rather than throwing. Only structurally invalid JSON triggers this.

---

## 8. Step-by-Step Setup

### Step 1 — Create the project

Open Android Studio → **New Project** → **Kotlin Multiplatform App** template. Set:
- Organization: `com.snapp` (or your reverse domain)
- Android minimum SDK: **26**
- iOS deployment target: **16.0**
- Package structure: `shared`, `androidApp`, `iosApp`

### Step 2 — Configure `libs.versions.toml`

Replace the generated version catalog entirely with entries for every library in Section 2. Use `[versions]`, `[libraries]`, and `[plugins]` blocks. No version strings anywhere else in the project — all build files reference catalog entries only.

### Step 3 — Configure `shared/build.gradle.kts`

Apply plugins: `kotlinMultiplatform`, `kotlinCocoapods`, `kotlinxSerialization`, `com.google.devtools.ksp` (for SQLDelight), `co.touchlab.skie`.

Set KMP targets: `androidTarget`, `iosX64`, `iosArm64`, `iosSimulatorArm64`.

Cocoapods block: `ios.deploymentTarget = "16.0"`, `baseName = "shared"`, `isStatic = true`.

Add all shared dependencies to `sourceSets.commonMain.dependencies`: Ktor core + content negotiation + logging + serialization, kotlinx-coroutines, SQLDelight runtime, Koin core, Napier, Multiplatform Settings.

Add platform engines in `androidMain` (Ktor OkHttp) and `iosMain` (Ktor Darwin).

### Step 4 — Configure `androidApp/build.gradle.kts`

Apply: `com.android.application`, `org.jetbrains.kotlin.android`, `compose-compiler`.

Set `compileSdk = 35`, `minSdk = 26`.

Add Compose BOM, all Compose UI and Material3, Navigation Compose, Lifecycle ViewModel Compose, Koin Android, and `implementation(project(":shared"))`.

### Step 5 — Configure iOS

Run `./gradlew :shared:podInstall` from the project root.

Open `iosApp/iosApp.xcworkspace` in Xcode (never `.xcodeproj`).

Set iOS deployment target to **16.0** in Xcode project settings.

Verify the `shared` pod appears in Podfile and `pod install` has run successfully.

### Step 6 — Set up SQLDelight

Add the SQLDelight Gradle plugin in `shared/build.gradle.kts`. Configure the database:
```
sqldelight {
  databases {
    create("SnappDatabase") {
      packageName = "com.snapp.db"
    }
  }
}
```
Create `.sq` files in `shared/src/commonMain/sqldelight/com/snapp/db/`. Run `./gradlew generateSqlDelightInterface` to generate type-safe query classes.

### Step 7 — Set up SKIE

Apply `co.touchlab.skie` in `shared/build.gradle.kts`. SKIE automatically generates Swift-friendly APIs — no manual configuration needed for standard cases. Kotlin sealed classes become Swift enums, `Flow<T>` becomes `AsyncStream<T>`, suspend functions become `async`/`await`.

### Step 8 — Initialize Koin

In `SnappApplication.kt` call `startKoin` with all modules in order: `platformModule`, `networkModule`, `databaseModule`, `repositoryModule`, `useCaseModule`, `viewModelModule`.

In `iosMain/kotlin/`, write a `fun initKoin()` top-level function that calls `startKoin` with the same modules. SKIE exposes this to Swift. Call it from `IosKoinSetup.swift` before `WindowGroup` is constructed.

### Step 9 — Configure base URL

Store the API base URL in `BuildConfig` (Android) and `Info.plist` (iOS). Pass it as a constructor parameter to `SnappApiClient` via Koin. Use `expect val BASE_URL: String` / `actual` in each platform's source set to keep the URL configurable per environment (dev/staging/prod) without modifying shared code.

---

## 9. Step-by-Step Build Process

Build features in this exact order. Each phase is a working, testable vertical slice.

### Phase 1 — Data Foundation
Build `ApiModels`, `SnappApiClient` with all endpoints, SQLDelight schema, and all `RepositoryImpl` classes with cache-first strategy. Write `commonTest` unit tests against a mock Ktor server. No UI, no platform code. This phase alone exercises the entire data layer.

### Phase 2 — Domain Layer
Write all repository interfaces and use cases. Write unit tests with mock repository implementations. Specifically test `CollectWidgetDataKeysUseCase` with a representative nested widget tree from your actual API JSON. This is the most important logic test in the project.

### Phase 3 — Shared ViewModels and UiState
Write the shared ViewModels with `StateFlow` and sealed `UiState`. Test state transitions: `loading → success → pagination → error`. No UI and no platform code in this phase.

### Phase 4 — Auth Screens (both platforms)
Login screen on both platforms wired to `AuthSharedViewModel`. Token stored in `MultiplatformSettings`. Both platforms navigate to the home page on success and back to Login on logout. This phase proves the shared→platform ViewModel bridge works end-to-end.

### Phase 5 — Layout and Navigation Shell (both platforms)
Fetch `GET /meta/layout`. Build `AppScaffold`/`AppShell` with the drawer, top bar, and footer driven by the API response. Nav items map to route pushes. This gives a working skeleton with real dynamic navigation — the foundation for every subsequent screen.

### Phase 6 — Generic Page + Widget Host (both platforms)
Fetch `GET /meta/page/:slug`. Build `WidgetHost` and register a single renderer: `MetricWidgetView`. Verify the recursive structure works end-to-end with a real page containing metrics. Then add `TableWidgetView` with pagination. Then `CardWidgetView` with recursive children. The fundamental dynamic page pattern is now proven.

### Phase 7 — Full Widget Registry
Add remaining widget renderers one by one, prioritising those your actual API uses most. Each renderer is a self-contained file. Adding one never requires touching the registry infrastructure. For charts: use `Vico` or `MPAndroidChart` on Android, `Swift Charts` on iOS.

### Phase 8 — CRUD Operations
Build `RecordDetailScreen`/`RecordDetailView`: fetch record → render `CardWidgetView` with fields → edit mode → `UpdateRecordUseCase` → delete via `DeleteRecordUseCase`. Build `SlideFormSheet`/`SlideFormView` for table add/edit: auto-generate form fields from `widget.options.fields` → `CreateRecordUseCase`.

### Phase 9 — Offline and Edge Cases
Implement the SQLDelight cache-first strategy in all repositories. Add empty states per widget type. Add loading skeleton composables/views per widget type (avoid layout shift). Handle network errors with retry. Test flight-mode behaviour on both platforms.

### Phase 10 — Polish and Parity
Apply theme colors from the layout API on both platforms. Match the web's typography. Review every widget type your production API uses and ensure each has a mobile renderer. Run both apps against the live API and compare output with the web application side by side. Focus on table UX (sort, filter, search) and form field rendering as these are the most user-visible differences.

---

## 10. Key Architectural Decisions

| Decision | Rationale |
|---|---|
| **Shared domain + data, platform UI** | Avoids Compose Multiplatform risks. Jetpack Compose and SwiftUI are both mature and production-stable on their respective platforms. Maximum platform-native UX with maximum business logic sharing. |
| **`PageWidget.components` is recursive** | Mirrors the web JSON exactly. Any nesting depth (card → table, accordion → card → field) works without structural changes. One model, any structure. |
| **`WidgetRegistry` on both platforms** | Single registration point per platform. Adding a new widget type is one line in one file. The `WidgetHost` recursive renderer never changes. |
| **`WidgetHost` calls itself for containers** | Matches the web's `CardWidget → GridItem → WidgetRenderer` pattern. Unlimited nesting depth with no special-casing. |
| **`CollectWidgetDataKeysUseCase` in shared** | "What data to fetch" is business logic, not UI logic. Tested once, trusted on both platforms. Guarantees no nested widget is ever skipped. |
| **`WidgetAction` sealed class** | Widgets emit events; they never call use cases directly. Keeps widget code pure UI, keeps ViewModel as the single orchestrator of side effects. |
| **Koin 4 for DI** | Stable KMP support with no annotation processor for `commonMain`. Lightweight, readable modules, easy to test. |
| **SKIE for Swift interop** | Converts Kotlin sealed classes and `Flow` to idiomatic Swift enums and `AsyncStream` automatically. No manual Combine bridging or callback wrappers. |
| **SQLDelight for cache** | Type-safe, KMP-native. Compile-time SQL query checking. Generated interfaces are identical on Android and iOS. |
| **MultiplatformSettings for token** | Wraps platform-specific secure storage (`EncryptedSharedPreferences` / `Keychain`) behind a common interface. No expect/actual needed in consumer code. |
| **`ignoreUnknownKeys = true` in Ktor JSON** | The API may evolve and add new fields. Unknown fields are silently ignored rather than crashing. This is essential for a server-driven UI where API and app versions may diverge. |

---

## 11. API Endpoint Reference

| Endpoint | Method | Body | Used By |
|---|---|---|---|
| `/auth/login` | POST | `{ username, password }` | Login screen |
| `/auth/logout` | POST | — | Header user menu |
| `/auth/refresh` | POST | — | `RefreshInterceptor` (automatic) |
| `/auth/lost-password` | POST | `{ email }` | Forgot password screen |
| `/auth/reset-password` | POST | `{ token, password }` | Reset password screen |
| `/meta/layout` | GET | — | `GetLayoutUseCase` |
| `/meta/page/:slug` | GET | — | `GetPageConfigUseCase` |
| `/record/:id` | GET | — | `GetRecordUseCase` |
| `/data/view/:dataKey` | POST | `{ page, pageSize, sort, filters, search }` | All data-fetching widgets |
| `/data/create` | POST | `{ schemaType, record }` | `CreateRecordUseCase` |
| `/data/update/:schemaType` | PUT | `updatedRecord` | `UpdateRecordUseCase` |
| `/data/delete` | DELETE | `{ schemaType, recordIds[] }` | `DeleteRecordUseCase` |

---

## 12. Widget Type Registry

All type strings below must be registered in both `WidgetRegistry.kt` (Android) and `WidgetRegistry.swift` (iOS). Prioritise by usage frequency in your production API.

| API `type` | Category | Notes |
|---|---|---|
| `metric` | KPI | Single aggregate value with label |
| `table` | Data | Full table — see TableWidgetView |
| `list` | Data | Simplified table variant |
| `comprehensiveTable` | Data | Alias for full table |
| `card` | Container | Hosts sub-widgets via `components[]` |
| `record` | Container | Alias for `card` (detail view) |
| `field` | Input | Individual form field |
| `accordion` | Container | Collapsible sections with sub-widgets |
| `tabs` | Container | Tab strip with sub-widgets per tab |
| `bar-chart` | Chart | |
| `line-chart` | Chart | |
| `area-chart` | Chart | |
| `pie-chart` | Chart | |
| `donut-chart` | Chart | |
| `radar-chart` | Chart | |
| `radial-chart` | Chart | |
| `bubble-chart` | Chart | |
| `funnel-chart` | Chart | |
| `candle-chart` | Chart | Financial/OHLC |
| `heatmap` | Chart | |
| `knowledge-graph` | Visualization | Graph/network diagram |
| `calendar` | Interactive | Event calendar |
| `kanban` | Interactive | Drag-and-drop board |
| `gantt-chart` | Interactive | Timeline / project view |
| `todo` | Interactive | Task checklist |
| `activity-feed` | Feed | Chronological activity log |
| `pipeline` | Interactive | Sales pipeline stages |
| `stepper` | Form | Multi-step form wizard |
| `contact` | Display | Contact card |
| `chat` | AI | AI chat assistant |
| `google-map` | Map | Google Maps embed |
| `rich-text-editor` | Input | Rich text editing |
| `rich-text-display` | Display | Read-only rich text |
| `image` | Media | Image display |
| `video` | Media | Video player |
| `button` | Action | Configurable action button |
| `carousel` | Display | Image/content carousel |
| `file-upload` | Input | File upload |
| `file-viewer` | Display | File preview |
| `i-frame` | Embed | External URL in webview |
| `payment-gateway` | Payment | Payment form |
| `report` | Reporting | Embedded reports panel |
| `importer` | Utility | CSV/JSON import wizard |
| `template-builder` | Utility | Document template builder |
| `default` | Fallback | Renders title + raw data for unknown types |

---

*Last updated: February 2026*
*Web reference: `Snapp-Website/client/src/`*
*Mobile project: `Snapp-Mobile/`*
