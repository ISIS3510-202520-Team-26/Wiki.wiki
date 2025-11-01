# Sprint 3 – Wiki  

---
## 1. Lista de funciones (Actualizada)

| Función | Estado (Nuevo / Mejorado) | Descripción | Autor |
|---|---|---|---|
| Registro e inicio de sesión (OAuth + email) – **Flutter** | Nuevo | Pantallas y lógica de autenticación con validaciones, manejo de tokens y refresh; integra `/auth/login` y `/auth/register`. | Nicolás Ardila – @Nicoomega (Flutter) |
| Registro e inicio de sesión – **Kotlin** | Nuevo | Módulo nativo para autenticación (ViewModel + Repository), almacenamiento seguro de tokens y manejo de estados. | Carlos Casadiego – @cdcp2 (Kotlin) |
| Listados y paginación infinita – **Flutter** | Mejorado | Optimiza scroll con `lazy loading`, placeholders y `cached_network_image`; mejora rendimiento en equipos de 4 GB RAM. | Tomas Rodriguez – @TrodriTen (Flutter) |
| Listados y paginación – **Kotlin** | Mejorado | Implementa `Paging`/`LazyColumn` con cache y reintentos; manejo de vacíos y errores de red. | Sebastián Umaña – @sebastian-umanap (Kotlin) |
| Detalle de producto y subida de imágenes – **Flutter** | Mejorado | Compresión, progreso de carga y reintentos exponenciales; manejo de nulls (avatar) y estados de red. | Tomas Rodriguez – @TrodriTen (Flutter) |
| Servicio nativo de subida segmentada – **Kotlin** | Nuevo | `ForegroundService` para carga por chunks con notificación persistente y reanudación tras cortes de red. | Carlos Casadiego – @cdcp2 (Kotlin) |
| Carrito y checkout con idempotencia – **Flutter** | Nuevo | Flujo UI de compra con deshabilitado de botón, claves idempotentes y confirmación; integra `/orders/checkout`. | Nicolás Ardila – @Nicoomega (Flutter) |
| Cliente de idempotencia en pago – **Kotlin** | Nuevo | Interceptor que adjunta `Idempotency-Key`, maneja duplicados y timeouts para llamadas de pago. | Carlos Casadiego – @cdcp2 (Kotlin) |
| Búsqueda sin tildes (normalización) – **Flutter** | Nuevo | Normaliza cadenas (NFD) para búsquedas “computación” ≈ “computacion”; unifica filtros por categoría. | Nicolás Ardila – @Nicoomega (Flutter) |
| Búsqueda sin tildes – **Kotlin** | Nuevo | Utilidad de normalización y pruebas unitarias; aplica en barra de búsqueda y sugerencias. | Sebastián Umaña – @sebastian-umanap (Kotlin) |
| Modo offline y cambios de red – **Flutter** | Mejorado | Detecta Wi-Fi/4G, muestra banner *Sin Internet*, cola acciones y reintenta al reconectar; soporte portal cautivo. | Juan Andrés Eslava – @juaneslava (Flutter) |
| Monitor de red y portal cautivo – **Kotlin** | Mejorado | Observa conectividad, detecta “conectado sin Internet” y abre portal cautivo cuando aplique. | Sebastián Umaña – @sebastian-umanap (Kotlin) |
| Deep links y notificaciones push – **Flutter** | Mejorado | Manejo de enlaces desde email y push (Firebase), rutas seguras y fallback en iOS. | Tomas Rodriguez – @TrodriTen (Flutter) |
| App Links / Deep Links – **Kotlin** | Mejorado | Configura `intent-filters` y navegación segura; valida parámetros y estados de sesión. | Sebastián Umaña – @sebastian-umanap (Kotlin) |
| Persistencia local de carrito – **Flutter** | Nuevo | Guarda carrito cifrado (Hive/SharedPreferences) para usuarios sin sesión; TTL y restauración. | Nicolás Ardila – @Nicoomega (Flutter) |
| Persistencia local de carrito – **Kotlin** | Nuevo | Room/EncryptedPrefs para carrito “guest” con migraciones y limpieza por TTL. | Carlos Casadiego – @cdcp2 (Kotlin) |
| Métricas de respuesta del vendedor – **Flutter** | Nuevo | UI y tracking para tiempos de respuesta a consultas; widgets de SLA por vendedor. | Juan Andrés Eslava – @juaneslava (Flutter) |
| Métricas de respuesta del vendedor – **Kotlin** | Nuevo | Recolección de eventos y exposición de métricas para dashboards nativos. | Sebastián Umaña – @sebastian-umanap (Kotlin) |

> **Nota:** Por solicitud, **todas las tareas de registro e inicio de sesión en Flutter** quedan asignadas exclusivamente a **Nicolás Ardila (@Nicoomega)**. Las tareas de Kotlin se mantienen sin cambios.




---

## 2. Business Questions (BQs) for Sprint 3  
| BQ ID | Question | Type | Rationale | Implementation Screen/Data |
|-------|-----------|------|-----------|-----------------------------|
| BQ 3.1 | Which product categories have the highest sales among university students this month? | Type 2 | Understanding which categories are most popular helps the team prioritize marketing efforts and manage inventory accordingly. | Dashboard > Sales Analytics |
| BQ 3.2 | What is the average response time of sellers to student inquiries? | Type 3 | Measuring seller responsiveness improves user experience and trust within the marketplace. This metric can guide training or policy changes. | Dashboard > Seller Performance |
| BQ 3.3 | How many new student users registered and completed at least one purchase in the last 30 days? | Type 2 | Tracking active new users helps assess the effectiveness of onboarding and promotional campaigns targeting new students. | Dashboard > User Growth Metrics |


---

## 3. Eventual Connectivity Strategy

### 3.1 Overview  
We adopt an *eventual connectivity / offline-first* strategy across the app so that critical operations remain usable when network conditions are poor or unavailable. The key goals are:  
- The app remains responsive and functional (reads from local storage) even without connectivity.  
- Writes or actions that require network are queued or retried once connectivity is restored.  
- Users are kept informed of connectivity status and sync progress, ensuring trust and clarity.  

### 3.2 Feature-by-Feature Behaviour  
| Feature | Connectivity Scenario | Behaviour (Offline / Retry / Sync) |
|---------|----------------------|-----------------------------------|
| Login | Network unavailable or slow | Timeout after ~10-15 s, disable button, allow up to 3 retries with exponential back-off; local storage only remembers email/not token. |
| Home / Feed (listing list) | Offline or stale network | Show cached data immediately (from local storage), then if network is available and TTL expired fetch fresh data in background, update cache & UI (“pull-to-refresh” enabled). |
| Detail of product | First fetch succeeded, then offline | Use last cached copy (`detail_{listing_id}.json`) offline; when connectivity restored or user manually refreshes, fetch latest and re-write cache. |
| Create Listing (form) | Network fails during submission | Save draft locally (room/SQLite), mark status (editing → pending_upload), enqueue upload in background once network returns, retry with back-off; show user status indicator. |
| Upload Images | Network unavailable or interrupted | Store image files locally (UUID, status), queue upload background; allow manual retry, re-resume when app returns to foreground or network restored. |
| App Launch / Prefetch | Network absent or limited | Check `last_sync_ts`; if TTL expired and network present, prefetch feed/details in background; if offline, skip and rely on cached data to avoid blocking UI. |

### 3.3 Architectural Approach  
**Pattern Summary**  
We follow an offline-first architecture: the local data source is the canonical source of truth for reads, while the remote network source is synchronised when connectivity allows. 

**Flow Diagram**  
![Eventual Connectivity Diagram](https://github.com/ISIS3510-202520-Team-26/Wiki/blob/main/images/eventual_conn_diagram.png)  
```
UI → ViewModel → UseCase → Repository
                   ├─ Local Data Source (Room/Files)
                   └─ Network Data Source (REST API)
```
**Key Components & Logic**  
- **Connectivity Monitor**: Observes network state and triggers pending queue when online.  
- **Outbox / Pending Queue**: Data or actions that failed due to connectivity are enqueued locally until network is available.  
- **Retry Mechanism**: Uses exponential back-off for retries (e.g., 2s, 4s, 8s…) with max limit.  
- **Repository Abstraction**: Upper layers always interact via repository, not directly with network; local + network sources hidden behind repository. 
- **Conflict / Sync Handling**: When network returns, syncing updates local DB and UI; if conflicts occur, versioning or idempotency keys ensure consistency.  

**Our Implementation Highlights**  
- For *Login*: only “email” stored locally; login network call times out at ~10-15 s, UI disables button after repeated failures.  
- For *Create Listing* & *Image Upload*: drafts and image files stored locally with statuses, WorkManager (Android) or background tasks (Flutter) enqueue and trigger when network returns.  
- For *Feed / Detail*: cached content is shown, TTL logic triggers background refresh; user sees “Showing offline data” indicator when offline.  

### 3.4 Trade-offs and UX Notes  
- **Availability vs Freshness**: Prioritising offline reads ensures the app stays usable, but it may show stale data until sync occurs.  
- **Complexity vs Simplicity**: Queue/outbox and sync logic increase complexity, but given intermittent connectivity on campus WiFi / mobile data, the investment improves UX.  
- **User Feedback**: Explicit UI indicators (e.g., “You are offline”, “Sync pending”, “Last updated”) help maintain trust and reduce confusion.  
- **Battery / Data Use**: Background sync is constrained (e.g., only on WiFi/charging) to minimise battery drain and unfair data usage.  

---

## 4. Local Storage Strategy

### 4.1 Data Stored Locally  
We persist local data to ensure the app remains functional under poor or no connectivity and to support queued operations for eventual sync. Key categories:  
- **User preferences**: e.g., remembered email, user-settings toggles.  
- **Draft entities**: e.g., a listing being created (`draft_id`, field values, status editing/pending_upload/sent).  
- **Persisted content**: last fetched product/ listing detail, feed lists, image files stored locally for offline viewing.  
- **Pending operations / Outbox**: records of user actions initiated offline or failed due to connectivity (e.g., “create listing”, “upload image”) queued for retry.  
- **Metadata**: timestamps for `last_sync_ts`, status flags, versioning fields for conflict resolution.

### 4.2 Technology & Implementation  
- On Android (Kotlin): we use **Room/SQLite** for structured relational data (drafts, outbox queue, metadata) and **DataStore / SharedPreferences** for lightweight key-value pairs (remembered email, flags).  
- On Flutter: we use **sqflite / hive** for structured data, and **shared_preferences** for simple key-values.  
- Example pseudocode (Kotlin):

  ```kotlin
  @Entity(tableName = "listing_draft")
  data class ListingDraft(
    @PrimaryKey val draftId: String,
    val fieldsJson: String,
    val status: UploadStatus,
    val createdAt: Long
  )

  suspend fun saveDraft(draft: ListingDraft) {
    listingDraftDao.insert(draft)
  }

  fun loadDrafts(): Flow<List<ListingDraft>> = 
    listingDraftDao.getAll()
  ```
- Example snippet for outbox (`pending_operations` table):

  ```kotlin
  @Entity(tableName = "pending_op")
  data class PendingOperation(
    @PrimaryKey val opId: String,
    val type: OperationType,
    val payloadJson: String,
    val retryCount: Int,
    val nextAttemptAt: Long
  )
  ```

### 4.3 Lifecycle & Sync  
- When a user begins a “create listing” flow, we autosave draft data locally every few seconds or on component focus loss.  
- If the user submits the listing and the network fails or times out, the listing is marked `pending_upload` and added to the outbox queue.  
- When connectivity is restored (per connectivity monitor) or at background sync trigger, the repository drains the queue:  
  - retrieve pending operations, execute network calls, update the local DB status on success/failure.  
  - On success: mark the draft as “sent” and remove pending op; on failure: increment retryCount and compute back-off nextAttemptAt.  
- For persisted content (feed, detail): after successful network fetch, write the data into local storage (Room or JSON-file) and update `last_sync_ts`. On app launch or on view creation, we load local data first, then check if TTL expired to decide fetch.  
- Cleanup: once uploads succeed and are confirmed, we remove local draft objects; optionally run periodic cleaning of stale drafts older than X days.

### 4.4 Feature Examples  
| Feature | Local Storage Behaviour |
|---------|------------------------|
| Login | Store only the user’s email (if “Remember email” is checked); do *not* store tokens or sensitive credentials locally to minimise risk. |
| Create Listing | Autosave form fields to `listing_draft` table every 3-5 seconds or on losing focus; on submit, create `PendingOperation` in `pending_op` table if offline/failure. |
| Upload Images | Store image files locally (with `image_id`, `draft_id`, `local_path`, `status`) and map in DB table; queued upload is triggered later. |
| Feed / Home List | Store the fetched list in local DB or file (e.g., `feed_cache.json` or Room table) and `last_sync_ts`; display immediately on startup from local before network. |

---

## 5. Caching Strategy

### 5.1 Cache Scope  
We implement caching to improve performance, reduce network usage, and ensure a responsive user experience even under poor connectivity. The cache covers data such as:  
- Listing feed results (list of items) to enable fast display and offline browsing.  
- Listing/ product detail data to allow quick detail view and offline access.  
- Images and thumbnails, stored locally to avoid re-download and support instant display.  
- Metadata about last fetch timestamps (for TTL checks) and cache source tags (cache vs network).

### 5.2 Invalidation & TTL  
- Each cached item has a time-to-live (TTL) policy. For example: feed data TTL = 15-60 minutes; detail data TTL = 24 hours.  
- Cache is invalidated or refreshed when:  
  - The user initiates a manual “Refresh” (pull-to-refresh).  
  - The TTL has expired and a network fetch succeeds.  
  - An explicit update event occurs (e.g., new listing created, forced refresh).  
- For image caches or thumbnail storage we enforce a size-limit (e.g., max 100 MB) and apply LRU (least-recently-used) eviction.  
- Offline mode displays cached data, but indicates “Showing offline­/cached data” to the user so they understand freshness may be limited.

### 5.3 Architecture  
We introduce a dedicated **Cache Layer** between the UI and data sources:

```
UI → ViewModel → UseCase → Repository
                             ├─ Cache Layer (local storage / in-memory)
                             └─ Network Data Source (REST API)
```
On fetch requests:  
1. Repository checks Cache Layer first.  
2. If valid cached data exists (TTL not expired): return it immediately and label source = “cache”.  
3. If network is available and either TTL expired or manual refresh triggered: fetch from network, update cache, then return fresh data (source = “network”).  
4. UI reflects data source (shows “Updated just now” or “Showing cached data”).

### 5.4 Feature Examples  
| Feature | Cache Behaviour | TTL / Conditions |
|---------|-----------------|------------------|
| Home / Feed (listing list) | On opening, display cached feed results instantly then trigger fetch in background if TTL expired. | TTL = 15–60 minutes; invalidation on pull-to-refresh. |
| Detail of product | After first successful fetch, store `detail_{listing_id}.json` locally; use offline copy if no network; allow manual refresh. | TTL = 24 hours; invalidation on user “Refresh” or significant change. |
| Images / Thumbnails | Cache image files (miniatures) and load from cache when available; only redownload if missing or cache evicted. | Size limit approx. 100 MB; LRU eviction; TTL for thumbnails = 24 h for validity flag. |

### 5.5 Rationale & Trade-offs  
- **Performance vs Freshness**: Fast access via cache improves UX, but data may be stale; TTL ensures a balance.  
- **Network Load & Battery**: Avoids unnecessary downloads, especially on mobile data; caching reduces repeated network requests.  
- **Complexity vs Benefit**: Implementing caching layer adds logic, invalidation, eviction policies—but yields measurable performance gains and offline usability.  
- **Storage Constraints**: Cache takes device space; size limits/eviction policies prevent uncontrolled growth.  
- **User Trust**: By showing indicators (e.g., “Cached data”) the app keeps user informed and avoids hidden stale-data problems.

---

## 6. Multi-Threading / Concurrency Strategy

### 6.1 Rationale  
Mobile applications must remain responsive while performing heavy tasks such as network requests, image compression, file I/O, database operations, and sync jobs. Blocking the main thread leads to frozen UI and bad user experience. Therefore, concurrency mechanisms are essential to:  
- Offload I/O-bound and compute-bound tasks away from the UI thread.  
- Manage parallel operations (e.g., multiple image uploads, background sync) safely and efficiently.  
- Avoid race conditions, memory leaks or lifecycle issues by using structured concurrency and proper task cancellation.  
- Ensure data integrity and consistency when multiple operations may run in parallel (e.g., applying cached updates, draining outbox queue, handling offline-sync).  

### 6.2 Implementation Details  
**Technology Stack**  
- For Android/Kotlin: We use **Kotlin Coroutines** (with structured concurrency) for asynchronous operations and background tasks. 
- For Flutter: We use **Dart `async/await`**, isolates for CPU-heavy work, and background tasks (e.g., `workmanager` plugin) for deferred operations.  
- Key practices:  
  - Use `viewModelScope.launch { … }` for UI-triggered coroutines, dispatching I/O tasks with `Dispatchers.IO`. 
  - Use cancellation via job-scopes/coroutine scopes so tasks cancel when the lifecycle ends (e.g., ViewModel cleared).  
  - Avoid blocking calls on the main thread; wrap compute intensive tasks in `withContext(Dispatchers.Default)` or isolate.  
  - For background scheduled tasks (sync, upload), use `WorkManager` (Android) or `background_fetch/workmanager` (Flutter) to execute work when constraints are met (e.g., network connectivity, charging).  
  - For queue/deferred operations (outbox pattern), a dedicated background worker drains the queue and handles retries in its own coroutine or isolate.

**Pseudocode Example (Kotlin):**
```kotlin
fun uploadImages(draftId: String, imagePaths: List<String>) {
  viewModelScope.launch {
    withContext(Dispatchers.IO) {
      imagePaths.forEach { path ->
        try {
          compressImage(path)    // CPU-bound
          val result = networkApi.uploadImage(path)
          markUploadSuccess(path)
        } catch(e: Exception) {
          markUploadFailed(path)
        }
      }
    }
  }
}
```

### 6.3 Feature-by-Feature Application  
| Feature | Threading/Concurrency Flow |
|---------|----------------------------|
| Login | Network request launched in `Dispatchers.IO`; UI disables button while request is pending; if user leaves screen, job is cancelled. |
| Home / Feed (listing list) | Load cached data first; then concurrently fetch fresh data in background launch without blocking UI; images fetched and decoded on `Dispatchers.IO`, updated on `Dispatchers.Main`. |
| Detail of product | On open detail screen, launch coroutine reading local file/storage, then optionally launch network fetch in background to refresh; UI remains responsive. |
| Create Listing (form) | Autosave drafts periodically using a coroutine (e.g., every 3-5 s) in `Dispatchers.IO`; image compression and uploading scheduled in background worker; if user leaves form screen, pending tasks persist and run via WorkManager. |
| Upload Images | Image compression and uploading tasks executed via coroutines or isolates; concurrency limit (e.g., max 3 uploads at once) to avoid saturating CPU/network; handle cancellation if user aborts. |
| App Launch / Prefetch | On launch, schedule one-off background task (WorkManager) that prefetched data if TTL expired and network available; uses `Dispatchers.Default` or background isolate to avoid delaying splash screen. |

### 6.4 Rationale & Trade-offs  
- **Responsiveness vs Complexity**: Using coroutines/isolates keeps UI fluid but adds complexity such as cancellation, error propagation, concurrency control.  
- **Parallelism vs Resource Usage**: Running multiple uploads in parallel improves throughput, but may increase battery / data usage; we limit concurrency and respect user connectivity conditions.  
- **Lifecycle Safety**: Structured concurrency helps avoid tasks running after UI is destroyed (avoiding leaks/ANRs).  
- **Testing & Debugging**: Concurrency introduces subtle bugs (data races, cancellation issues). We adopt best-practices (structured scopes, avoiding shared mutable state) to minimise risk.  
- **Resource Constraints**: On low-end devices, heavy concurrent tasks may degrade performance. We throttle background work, schedule for non-peak usage, and provide UX feedback (e.g., progress indicators, cancel option).

---

## 8. Architecture Updates  
### 8.1 Updated Diagram  
Embed new architecture diagram (link to image)  
### 8.2 Changes from Sprint 2  
- What new modules or layers were added (e.g., Cache Layer, Offline Manager)  
- Short bullet list of changes and reasons  
### 8.3 Technologies Summary  
| Layer | Technology/Libs Used |
|-------|----------------------|
| UI | … |
| Data | … |
| Analytics / Telemetry | … |
| Connectivity & Offline | … |
| Caching | … |

---

## 9. Testing & Bug Tracking  
## 9.1 Pruebas de dispositivos

### Lista de modelos de dispositivos reales probados
| Plataforma | Marca / Modelo | Versión SO | RAM | Resultado breve |
|-----------|-----------------|------------|-----|-----------------|
| Android   | Samsung Galaxy A54 5G | Android 14 | 8 GB | OK – rendimiento fluido, cámara y carga de imágenes correctas |
| Android   | Samsung Galaxy A14 | Android 13 | 4 GB | OK – leve retraso al cargar listados con >50 ítems |
| Android   | Xiaomi Redmi Note 12 | Android 13 | 6 GB | OK – scroll estable; verificado modo oscuro |
| Android   | Motorola Moto G54 | Android 14 | 8 GB | OK – cambio de redes estable (Wi-Fi ⇄ 4G) |
| Android   | Google Pixel 6 | Android 14 | 8 GB | OK – notificaciones push y deep links verificados |
| Android   | Huawei P40 Lite (sin GMS) | Android 10 | 6 GB | Parcial – requiere fallback para push/Google Sign-In |


> Build probado: **1.0.0** (Flutter), entornos **Staging/Prod-like** con backend FastAPI.

---

### Resumen de los entornos de prueba (red sin conexión, cambio de redes)
| Escenario | Pasos clave | Resultado esperado | Estado |
|----------|-------------|--------------------|--------|
| **Red sin conexión (modo avión / sin datos)** | Abrir app → iniciar sesión con token cacheado → navegar listados cacheados → intentar crear publicación | Mensajes de “Sin conexión”, cola local de acciones (borradores) y reintento al reconectar |  OK (Android/iOS) |
| **Pérdida intermitente durante compra** | Iniciar checkout → cortar red en pago → reanudar | Transacción idempotente; pedido no duplicado; reintento guiado |  OK (Pixel 6, iPhone 13) |
| **Cambio Wi-Fi ⇄ 4G/5G en uso** | Navegar listados → apagar Wi-Fi → seguir en 4G/5G → volver a Wi-Fi | Sesión persiste; reconexión transparente; spinner corto |  OK (A54, G54, iPhone 11) |
| **Cambio 2.4 GHz ⇄ 5 GHz** | Conectarse a 2.4 GHz → cambiar a 5 GHz | No cierre de sesión; peticiones reanudadas |  OK |
| **Portal cautivo (Wi-Fi con login)** | Conectarse sin autenticar portal | Detección de “Conectado sin Internet” y guía para abrir portal |  Ajuste menor de copy |
| **Alta latencia / pérdida (250 ms, 5%)** | Emulación en dev tools | Timeouts manejados; reintentos exponenciales |  OK |
| **Inicio en frío sin red** | Lanzar app sin conectividad | Carga del shell + estado offline; no crash |  OK |
| **Notificaciones push** | Enviar push con app en segundo plano | Recepción en Android/iOS; fallback en Huawei sin GMS |  Fallback documentado |

**Observaciones y acciones**
- Ajustar copy en estado *Portal cautivo* para guiar al usuario a “Abrir portal”.
- Mantener fallback para dispositivos sin GMS (Huawei): email/alerts in-app en lugar de push.
- Optimizar paginación de listados para equipos de 4 GB RAM (A14) cuando haya >50 ítems.

  
## 9.2 Errores conocidos y mitigaciones

| ID del error | Descripción | Estado / Mitigación |
|--------------|-------------|---------------------|
| [BUG-001] | Detección y copy insuficiente en redes con portal cautivo (Wi-Fi requiere login). | Corregido – Banner “Conectado sin internet” con CTA “Abrir portal”; redirección a portal. |
| [BUG-002] | Duplicación de pedidos al reconectar durante el checkout. | Corregido – Claves de idempotencia en API y deshabilitar botón “Pagar” tras primer toque. |
| [BUG-003] | Listados lentos en equipos de 4 GB RAM con >50 ítems. | Corregido – Paginación, `cached_network_image`, placeholders y lazy loading. |
| [BUG-004] | Push notifications no disponibles en Huawei sin GMS. | Solución alternativa – Inbox in-app y alertas por email; documentado para usuarios Huawei. |
| [BUG-005] | Fallas al subir imágenes en redes lentas (timeout). | En progreso – Subida segmentada, reintentos exponenciales, límite 10 MB e indicador de progreso. |
| [BUG-006] | Sesión expirada (401) redirige a login sin intentar refresh. | Corregido – Flujo de refresh token con interceptores y cola de solicitudes. |
| [BUG-007] | Búsqueda no ignora tildes/acentos (ej. “computación” vs “computacion”). | Corregido – Normalización NFD y eliminación de diacríticos en backend y cliente. |
| [BUG-008] | Carrito se pierde al cerrar la app si no hay sesión iniciada. | Corregido – Persistencia local cifrada (Hive/SharedPreferences) con TTL. |
| [BUG-009] | Crash en detalle de producto cuando el vendedor no tiene avatar (null). | Corregido – Placeholder por defecto y validación de nulls. |
| [BUG-010] | Botón “Atrás” en Android cierra la app durante el checkout. | Corregido – `WillPopScope` con confirmación y bloqueo durante el pago. |
| [BUG-011] | Formato de precios en COP inconsistente (separadores). | Corregido – `NumberFormat('es_CO')` en todas las vistas y en reportes. |
| [BUG-012] | Deep links desde correo abren pantalla en blanco en iOS. | En revisión – Ajuste de Associated Domains y manejo de escena; link alterno “Abrir en app”. |


---

## 11. Ethics & Collaboration  
- ## Ethics Video
[Youtube Video Link](https://www.youtube.com/watch?v=AztluLw3viM) 
- Statement of team collaboration practices and adherence to guidelines  
---
## Contributions
Team contributions are identified through the *Author* and *Authors* tags in each section of this page. When no specific author is mentioned, the content is understood to have been discussed and developed collectively, meaning authorship is shared among the six members.
