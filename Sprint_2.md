# Sprint 2 – Wiki

## 1. Business Questions (BQs) Implemented

Below are the BQs we committed to implement this sprint (must align with Sprint-1, with any changes noted).  

| BQ ID | Question | Type | Rationale / Notes |
|---|---|---|---|
| BQ 1.1 | Number of new listings per day, by category | Type 1 | Telemetry: count `listing_create` events grouped by category and date |
| BQ 2.2 | Which filters are used most frequently | Type 2 | Log filter actions; helps prioritize the filter UI most used |
| BQ 4.1 | Most demanded brands / categories | Type 4 | Based on user views / favorites, gives trend data for partnerships |
| BQ 3.4 | Price-suggestion usage vs time to sell | Type 3 | Track usage and later correlate with how fast listings sell |

---

## 2. Analytics Pipeline (AP)

![Analytics Pipeline](https://github.com/ISIS3510-202520-Team-26/Wiki/blob/main/images/analytics_pipeline.png)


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

## Implemented Features (IF)

In this sprint, we implemented the following key features:

- **Authentication**: Google Sign-In + Email/Password flows  
- **Listings CRUD using Firestore**: creation, viewing, editing, deletion of listings (replacing FakeDB)  
- **Photo Upload**: pick image via Photo Picker, upload to Firebase Storage, store URL in Firestore  
- **Search & Filter**: filter listings by price, category, condition  
- **Price Suggestion**: a UI in “Create Listing” that shows a suggested price range (client side)  
- **Analytics Instrumentation**: logging events needed for our BQs (e.g. `listing_create`, `filter_apply`, `listing_view`, `price_suggestion_view/apply`)  
- **Core Views / Screens**: listing list, listing detail, create listing, filter UI, auth screens  

---

