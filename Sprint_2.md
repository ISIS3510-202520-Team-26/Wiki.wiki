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

### Diagram  
_Use your diagram here (e.g. exported PNG, SVG, or embed Graphviz)._


```dot
digraph Architecture {
  rankdir = LR;
  splines = polyline;
  nodesep = 1.5;
  ranksep = 2.0;

  node [shape=box, style=filled, fillcolor=lightgrey, fontname="Arial", fontsize=12];
  edge [labelfontname="Arial", labelfontsize=10, labelfloat=true];

  UI [label="UI / Composables"];
  VM [label="ViewModel(s)"];
  UseCase [label="UseCase / Domain Logic"];
  Repo [label="Repository / Data Layer"];
  Auth [label="Firebase Auth"];
  Firestore [label="Firestore (Listings, Users)"];
  Storage [label="Firebase Storage (Images)"];
  Analytics [label="Analytics / Logging Module"];
  FCM [label="FCM / Notifications"];

  UI -> VM;
  VM -> UseCase;
  UseCase -> Repo;
  Repo -> Firestore;
  Repo -> Storage;
  Repo -> Auth;
  Repo -> FCM;
  
  VM -> Analytics;
  Repo -> Analytics;

  FCM -> UI;
}
```
### Layers & Components  

Below is how our app is structured, with clear separation of concerns and roles:

| Layer / Component | Responsibility | Dependencies / Calls | Rationale |
|---|---|---|---|
| **UI / Composables** | Display state, capture user interactions, present data | Observes ViewModel | Keeps UI dumb, no business logic in UI |
| **ViewModel(s)** | Handles UI events, validates input, holds UI state, invokes domain logic, logs analytics | Uses UseCases or Repositories, calls Analytics / Logging | Central coordinator between UI and domain/data; lifecycle aware |
| **Use Cases / Domain Logic** | Encapsulates business rules (e.g. create listing, filter listings) | Uses Repository interfaces | Decouples business logic from data access; testable and modular |
| **Repository / Data Layer** | Implements data operations: Firestore queries, image upload in Storage, Auth operations, FCM triggering | Calls Firestore, Storage, Auth, FCM | Abstracts persistence & external services, so upper layers aren’t tied to Firebase APIs |
| **Firebase Auth** | Manage user sign-in, verification, credentials | Used by Repository | External service for authentication |
| **Firestore** | Store domain data: listings, users, favorites | Accessed by Repository | Central persistence backend |
| **Firebase Storage** | Store media (images) uploaded by users | Accessed by Repository | Backend for image / file upload |
| **Analytics / Logging Module** | Central wrapper around Firebase Analytics for logging events | Called from ViewModel, Repository | Ensures consistent event naming, isolation of logging logic |
| **FCM / Notifications** | Push notification service (price-drop alerts, saved item updates) | Triggered via Repository or backend | External push mechanism to inform users |

### Design Patterns, DTO / VO & Mapping  

We adopt standard patterns from Refactoring.Guru’s catalog (and canonical architecture design) to ensure our codebase is maintainable, clear, and extensible:

- **Repository pattern** — hide data source details behind interfaces so that upper layers (domain / UI) do not depend directly on Firebase implementations.  
- **Adapter / Mapper** — used to convert between Firestore document representations (raw maps) and internal models (DTOs or domain objects). This decouples schema changes from domain logic.  
- **Data Transfer Object (DTO)** — lightweight objects carrying data between layers (e.g. Firestore → DTO → Domain model). This ensures separation of persistence schema from domain logic. (Refactoring.Guru / Interface Refactoring: Introduce DTO) :contentReference[oaicite:0]{index=0}  
- **Value Object (VO)** — immutable types for domain concepts (e.g. `PriceRange`, `Specs`, `Condition`) encapsulating validation and invariants.  
- **Singleton** — for analytics / logging manager to guarantee a single consistent instance across the app.  
- **Strategy pattern** — for filter logic (e.g. different filtering algorithms for price, condition, brand) to be interchangeable. (Refactoring.Guru – Strategy) :contentReference[oaicite:1]{index=1}  
- **Observer / Listener pattern** — Firestore listeners or LiveData / StateFlow allow the UI to observe changes in data and react.  
- **Facade** — you may wrap combined Firebase operations in a simplified interface (e.g. `FirebaseFacade`) to reduce complexity in the repository or use-case.

**Mapping / DTO flow:**  
1. Firestore returns a document (map / JSON).  
2. Repository uses a **mapper / adapter** to convert map → DTO.  
3. DTO is then converted into domain model (VO / entity) used by use-cases / UI.  
4. When writing, the reverse happens: domain → DTO → map for Firestore.

This structure ensures you can evolve your persistence layer without leaking changes into domain / UI.

### Rationale & Trade-offs  

- We adopt a **layered / clean architecture** so that UI, domain logic, and data access remain decoupled, aiding maintainability and testability.  
- Adding **DTO / Mapper** adds boilerplate, but protects you from schema changes and coupling.  
- Use of **Value Objects** helps enforce domain correctness (e.g. price ranges valid) and immutability.  
- Logging through a centralized **Analytics module** avoids scattering `logEvent` calls everywhere, making event naming consistent and easier to evolve.  
- We accept some complexity overhead (extra layers, mapping functions) in favor of scalability, testability, and clear separation of concerns.  
- Some patterns (Strategy, Facade) are optional but provide flexibility for future enhancements.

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

