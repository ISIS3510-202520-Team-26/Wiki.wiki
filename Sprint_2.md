# Sprint 2 – Wiki

## 1. Business Questions (BQs) Implemented

Below are the BQs we committed to implement this sprint (must align with Sprint-1, with any changes noted).  
| BQ ID | Question | Type | Rationale / Notes (if changed) |
|---|---|---|---|
| BQ 1.1 | Number of new listings per day, by category | Type 1 | Telemetry: count of `listing_create` events |
| BQ 2.2 | Which filters are used most often by users | Type 2 | Logs filter interaction; helps optimize search UI |
| BQ 3.4 | Use of price-suggestion tool vs time to sell | Type 3 | Measure adoption and effect |
| BQ 4.1 | Most demanded brands / categories | Type 4 | Aggregated trend, useful for partnerships |
| BQ 5.1 | Search duration ↔ adoption of new category ↔ revenue | Type 5 | Correlative insight across usage and revenue |

_If any BQ was changed from Sprint-1, note that below:_  
> * e.g. We originally had BQ 2.1 “dropoff in checkout” but replaced it with 2.2 after feedback.

---

## 2. Analytics Pipeline (AP)

**Architecture / Flow Diagram**  
*(Insert image or embed diagram here)*  

**Description / Flow**  
Client apps log events → Firebase Analytics → BigQuery export → Dashboard & SQL queries for BQ answers.

**Event taxonomy (subset)**  
| Event | Parameters / properties | Supports which BQ(s) |
|---|---|---|
| `listing_create` | `category`, `price_cents`, `condition` | BQ 1.1, BQ 4.1 |
| `filter_apply` | `filter_type`, `min_price`, `max_price`, `condition` | BQ 2.2 |
| `listing_view` | `listing_id`, `category` | BQ 4.1 |
| `search_start` / `search_end` | `query_length`, `result_count`, `duration_ms` | BQ 5.1 |
| `price_suggestion_view` / `price_suggestion_apply` | `suggested_min`, `suggested_max`, `chosen_price` | BQ 3.4 |

---

## 3. Architectural Design (AD)

**High-Level Architecture Diagram**  
*(Insert or link diagram: containers & components: UI layer, ViewModels, Repositories, Firebase services, Analytics, etc.)*

**Layers & Patterns**  
- **UI / Composable layer**: receives state, emits user events  
- **ViewModel layer**: holds UI state, handles events, calls use cases / repository  
- **Repository / Data layer**: abstracts Firestore & Storage interactions  
- **Domain / Use Cases (optional)**: for business logic that combines data operations  
- **Analytics / Logging module**: wrapper to log events via Firebase Analytics  
- **Firebase / External Services**: Auth, Firestore, Storage, Analytics, FCM

**Key design decisions & rationale**  
- We choose MVVM + Repository because it separates UI from data logic, increases testability  
- We abstract Firestore behind repository so later we can swap or mock for tests / local caching  
- Use unidirectional data flow in Compose (state down, events up) to keep UI predictable :contentReference[oaicite:0]{index=0}  
- Analytics as a module or helper injected (or accessed via service) so you avoid sprinkling `logEvent` everywhere blindly  
- Sequence flows:  
 • Create Listing: Photo picker → upload to Storage → get URL → write document in Firestore → emit `listing_create` event  
 • Filter / Search: UI sends filter event → ViewModel calls repository query → updates list state → log `filter_apply`  
 • Analytics pipeline: event routing to Firebase & BigQuery, ensuring event naming consistency  
 • Guarding routing / feature toggles if needed  

---

## 4. Features Implemented (IF)

This sprint we implemented the following features:

- Authentication: Google Sign-In + Email/Password  
- Listings CRUD (Create, Read, Update, Delete) using Firestore  
- Photo upload (picker → Firebase Storage → store URL)  
- Search & filter functionality (queries with price, category, condition)  
- Location / pickup suggestion (using phone location API)  
- Price suggestion view / apply (basic client logic)  
- Analytics instrumentation (logging events for BQs)  
- Notification setup (FCM skeleton / push alerts)  

---

