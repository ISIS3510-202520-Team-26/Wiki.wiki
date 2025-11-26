# Sprint 4 – Wiki  
*Team 26 – Tech Marketplace App*

---

## 1. Scope of Sprint 4

Sprint 4 focused on strengthening the performance, stability, and offline reliability of the marketplace application across both Kotlin and Flutter implementations. The main goal was to refine the existing features from previous sprints while introducing new ones that take advantage of multi-threading, local storage, caching, and eventual connectivity.

Compared to Sprint 2 and Sprint 3, this sprint concentrated less on building large new flows and more on improving how the app behaves under real usage conditions. This included optimizing screens that were already functional, improving responsiveness through background operations, and ensuring that the app remains usable even with unstable connectivity.

Sprint 4 also introduced new features and views that integrate these improvements, while maintaining consistency across platforms. The work done in this sprint consolidates the core experience of the app and prepares the foundation for final integration, performance evaluation, and scalability testing.

---

<details>
<summary><h1> 2. Value Proposition (Sprint 4) </h1></summary>
<be>

### 2.1 Recap – Problem & Target Users  

- **Problem (1–2 sentences):**  
  _[Summarize the “second-hand tech marketplace” pain points from Sprint 1 – noise, unsafe transactions, no price reference, etc.]_

- **Target users:**  
  - _[e.g., “Undergraduate & graduate students at Uniandes who need to buy/sell tech and academic items.”]_

### 2.2 Current Implemented Features & Value

> **Here you justify the value proposition using what actually exists in the app.**

- **Buyer-side value:**  
  - _[escrow, verified student accounts, filters, fair-price suggestions, insights, offline resilience…]_  

- **Seller-side value:**  
  - _[faster conversion, suggested pricing, visibility tools, metrics, combined bundles, etc.]_

- **Trust & safety:**  
  - _[ratings, on-campus meetup flow, QR/PIN verification, dispute handling]_  

### 2.3 Link to Revenue Model  

- **Commission per successful sale:**  
  - _[How the implemented flows support charging a small fee.]_

- **Contextual ads / campus partners:**  
  - _[Where in the app they could appear, without breaking UX.]_

- **Data monetization (aggregate, opt-in):**  
  - _[Which dashboards/BQs you already implemented that could feed partners.]_

### 2.4 Link to Business Questions & Data  

- **BQs that support the value proposition:**  
  - _[List 3–5 BQs (any sprint) that prove usage, trust, demand, etc.]_

- **How Sprint 4 advances the value:**  
  - _[1–2 paragraphs tying new features + micro-optimizations to making the value more real: faster app, smoother flows, better offline behavior, etc.]_

</details>

---

<details>
<summary><h1> 3. Micro-Optimization Strategies </h1></summary>
<be>

> **This section is where you show BEFORE vs AFTER with the profiler + code snippets.**

### 3.1 Baseline Performance (Before Optimization)

- **Profiling tool(s):**  
  - Flutter: _[e.g., DevTools / Flutter Performance]_  
  - Kotlin: _[e.g., Android Studio Profiler]_  

- **Scenarios measured (examples):**  
  - Opening home feed with N listings  
  - Loading product detail with images  
  - Uploading images / completing checkout  

- **Baseline metrics (placeholder table):**

| ID | Scenario | Platform | Metric (what) | Baseline value | Tool | Notes |
|----|----------|----------|---------------|----------------|------|-------|
| B-1 | Open home feed with 50+ listings | Flutter | Frame build time (ms), dropped frames | `[value]` | `[tool]` | `[bottlenecks]` |
| B-2 | Product detail with images | Kotlin | CPU %, memory, time to first paint | `[value]` | `[tool]` | `[bottlenecks]` |
| B-3 | Image upload | Kotlin / Flutter | Upload time, retries | `[value]` | `[tool]` | `[bottlenecks]` |

### 3.2 Micro-Optimization #1 – `[Feature / Screen Name]`

- **Author:** `[Name – @handle]`  
- **Context / problem:**  
  _[What was slow? which screen?]_

- **Code before (snippet):**  
  ```kotlin
  // [BEFORE – small focused snippet]
  ```

- **Optimization applied:**  
  - _[e.g., moved blocking I/O off main thread, used list diffing instead of rebuild, memoized expensive computation, etc.]_

- **Code after (snippet):**  
  ```kotlin
  // [AFTER – small focused snippet]
  ```

- **Profiler comparison (table):**

| Metric | Before | After | Delta |
|--------|--------|-------|-------|
| `[metric 1]` | `[value]` | `[value]` | `[+/- %]` |
| `[metric 2]` | `[value]` | `[value]` | `[+/- %]` |

### 3.3 Micro-Optimization #2 – `[Feature / Screen Name]`

_Same structure as 3.2; repeat per optimization you want to show clearly._

### 3.4 Summary of Results

- **Main gains (bullets):**  
  - _[e.g., “Home feed average load time reduced from 1.8s → 0.9s on mid-range device.”]_  
  - _[e.g., “CPU spikes during scrolling eliminated in Flutter list.”]_  

- **Impact on user experience:**  
  - _[Short paragraph connecting numbers to UX: less jank, quicker feedback, less battery, etc.]_

</details>

---

<details>
<summary><h1> 4. New Features Implemented in Sprint 4 </h1></summary>
<be>

Below is the list of Sprint 4 features across both apps.  
Each feature indicates whether it uses multi-threading, local storage, caching, and eventual connectivity.

----------------------------------------------------------------------
4.1 FEATURES LIST (UPDATED)
----------------------------------------------------------------------

| ID   | Feature Name                               | Platform | Sprint | Multi-threading | Local Storage | Caching | Eventual Connectivity | Description | Author |
|------|---------------------------------------------|----------|--------|------------------|---------------|---------|------------------------|-------------|--------|
| F-01 | Optimized Home Feed Loader                  | Flutter  | 4      | Yes              | No            | Yes     | Yes                    | Faster feed loading with async image + data fetching. | [Member A] |
| F-02 | Offline Draft Listings                      | Flutter  | 4      | No               | Yes           | No      | Yes                    | Users can save draft listings locally without connection. | [Member B] |
| F-03 | Cached Product Details                      | Flutter  | 4      | No               | Yes           | Yes     | Yes                    | Detail screens now load cached data when offline. | [Member A] |
| F-04 | Background Image Compression                | Flutter  | 4      | Yes              | No            | No      | Yes                    | Large images compressed in an isolate before upload. | [Member C] |
| F-05 | Improved Search + Local Session Cache       | Flutter  | 4      | No               | Yes           | Yes     | Yes                    | Recent searches stored locally for faster reuse. | [Member C] |

| F-06 | Listing Sync Worker (Outbox System)         | Kotlin   | 4      | Yes              | Yes           | No      | Yes                    | New background worker retries listing uploads when connection returns. | [Member D] |
| F-07 | Local Favorites Storage                     | Kotlin   | 4      | No               | Yes           | No      | Yes                    | Users can favorite products offline; sync happens later. | [Member E] |
| F-08 | Cached Thumbnails for Home Feed             | Kotlin   | 4      | No               | No            | Yes     | Yes                    | Reduces loading times and bandwidth through thumbnail caching. | [Member D] |
| F-09 | Multi-threaded Checkout Verification        | Kotlin   | 4      | Yes              | No            | No      | Yes                    | Network + pricing validation now runs on Dispatchers.IO. | [Member F] |
| F-10 | Seller Analytics Snapshot (Local Cache)     | Kotlin   | 4      | No               | Yes           | Yes     | Yes                    | Stores last analytics snapshot for offline viewing. | [Member E] |

----------------------------------------------------------------------
4.2 VIEWS IMPLEMENTED IN SPRINT 4
----------------------------------------------------------------------

| View ID | Screen / View Name                     | Platform | Sprint | Related Features         | Purpose | Author |
|---------|----------------------------------------|----------|--------|---------------------------|---------|--------|
| V-01    | Enhanced Home Feed                     | Flutter  | 4      | F-01, F-03               | Faster browsing with caching + async fetch. | [Member A] |
| V-02    | Draft Listing Editor                   | Flutter  | 4      | F-02                     | Lets users prepare listings offline. | [Member B] |
| V-03    | Product Detail (Cached Mode)           | Flutter  | 4      | F-03                     | Loads offline-detail version when needed. | [Member A] |
| V-04    | Improved Search Page                   | Flutter  | 4      | F-05                     | Search with local memory + speed improvements. | [Member C] |

| V-05    | Outbox & Retry Handler View            | Kotlin   | 4      | F-06                     | Shows pending operations awaiting connectivity. | [Member D] |
| V-06    | Favorites List                         | Kotlin   | 4      | F-07                     | Stores favorites locally and syncs them later. | [Member E] |
| V-07    | Cached Feed                            | Kotlin   | 4      | F-08                     | Much faster feed due to thumbnail caching. | [Member D] |
| V-08    | Checkout Verification Screen           | Kotlin   | 4      | F-09                     | Uses concurrency to validate checkout steps. | [Member F] |
| V-09    | Seller Analytics Snapshot View         | Kotlin   | 4      | F-10                     | Offline-friendly analytics overview. | [Member E] |

----------------------------------------------------------------------

NOTES:
- All features follow eventual connectivity as required.
- Each app includes: at least one multi-threading feature, one local storage feature, and one caching feature.
- Member placeholders ([Member A], [Member B], etc.) can be replaced by real contributors.


</details>

---

<details>
<summary><h1> 5. Business Questions (BQs) – Updated List </h1></summary>
<be>

### 5.1 BQs by Sprint

| BQ ID | Question | Type | Sprint (1/2/3/4) | Where is it implemented? (screen/dashboard/API) | Author |
|-------|----------|------|-------------------|--------------------------------------------------|--------|
| BQ 1.1 | `[from Sprint 1/2]` | 1 | 2 | `[Analytics dashboard / endpoint]` | `[name]` |
| BQ 2.2 |  | 2 | 2 |  |  |
| BQ 3.x |  | 3 | 3 |  |  |
| BQ 4.x |  | 4 | 3 |  |  |
| BQ 5.x |  | 5 | 3 |  |  |
| BQ 4.3 | `[new Sprint 4 BQ]` | `[1–5]` | 4 | `[view / chart]` | `[name]` |
| … |  |  |  |  |  |

> Here you **add the new Sprint 4 BQs** and clearly mark them as Sprint 4.

### 5.2 How Sprint 4 BQs Use the Data Pipeline

- _[Short paragraph linking new BQs to events, stored data, and dashboards introduced in Sprint 4.]_

</be>
</details>

---

<details>
<summary><h1> 6. Eventual Connectivity, Local Storage, Multi-threading & Caching Strategies (Recap + Sprint 4) </h1></summary>
<be>

> This section answers 7.c–7.f explicitly. You already did a deep version in Sprint 3; here you **recap** and **highlight what changed or was extended** in Sprint 4.

### 6.1 Eventual Connectivity Strategy (Recap)

- **One-paragraph recap:**  
  _[Offline-first, outbox, sync on reconnect, banners for “offline/online”, etc.]_

- **What was added / updated in Sprint 4:**  
  - _[e.g., new flows that now also use outbox, better conflict resolution, etc.]_

### 6.2 Local Storage Strategy (Recap)

- **Data stored locally:**  
  - _[drafts, cached feeds, carts, metadata…]_  

- **What Sprint 4 added:**  
  - _[new drafts, new tables, encryption changes, TTL updates, etc.]_

### 6.3 Multi-threading / Concurrency Strategy (Recap)

- **Tech:**  
  - Kotlin Coroutines + WorkManager  
  - Flutter async/await + isolates  

- **New in Sprint 4:**  
  - _[Identify **at least one feature per app** that uses concurrency – image upload, checkout, profiling-heavy operations, etc.]_  

- **Mapping table (optional but very clear):**

| Feature ID | Platform | Async mechanism | What runs off main thread? |
|-----------|----------|-----------------|----------------------------|
| F-0x | Flutter | `Future/async/await` | `[e.g., API calls, image compression]` |
| F-0y | Kotlin | Coroutines (`Dispatchers.IO`) | `[e.g., database + network]` |

### 6.4 Caching Strategy (Recap)

- **What is cached:**  
  - _[feeds, details, thumbnails, etc.]_

- **TTL & invalidation rules:**  
  - _[brief recap from Sprint 3, plus Sprint 4 tweaks if any.]_

- **New in Sprint 4:**  
  - _[any new cached endpoint, more aggressive TTL, etc.]_

</be>
</details>

---

<details>
<summary><h1> 7. Architecture Updates </h1></summary>
<be>

### 7.1 Updated Architecture Diagram

- _[Insert image link – e.g.:]_  
  `![Architecture Sprint 4](https://github.com/ISIS3510-202520-Team-26/Wiki/blob/main/images/architecture_sprint4.png)`

### 7.2 Changes from Sprint 3

- **New modules / layers:**  
  - _[e.g., “PerformanceMonitoringService”, “ImageUploadWorker”, “CacheManager”…]_  

- **Refactorings:**  
  - _[e.g., extracting DTOs, moving analytics wrapper, improving repository interfaces.]_

### 7.3 Technologies Summary

| Layer | Technology / Libraries | Sprint 4 Notes |
|-------|------------------------|----------------|
| UI (Flutter) | `[e.g., Riverpod / Bloc]` | `[what was added/changed]` |
| UI (Kotlin) | `[e.g., Jetpack Compose]` |  |
| Data | `[Retrofit, Room, Firestore, etc.]` |  |
| Offline / Connectivity | `[WorkManager, connectivity_plus, etc.]` |  |
| Caching | `[sqflite / Hive / Room / in-memory caches]` |  |
| Analytics | `[Firebase Analytics, custom logging]` |  |

</be>
</details>

---

<details>
<summary><h1> 8. Testing, Profiling & Bug Tracking </h1></summary>
<be>

### 8.1 Performance & Profiling Tests (Micro-Optimization Evidence)

- _[Link this back to Section 3: list scenarios you actually profiled, devices, and results.]_

| Scenario ID | Device | Platform | Before (metric) | After (metric) | Gain | Notes |
|-------------|--------|----------|------------------|----------------|------|-------|
| B-1 | `[device]` | Flutter | `[value]` | `[value]` | `[+/- %]` | `[comment]` |
| … |  |  |  |  |  |  |

### 8.2 Device Testing (Real Devices)

- **Devices tested:**  
  _[Reuse Sprint 3 style: table with model / OS / RAM / result]_  

| Platform | Brand / Model | OS Version | RAM | Result |
|----------|----------------|-----------|-----|--------|
| Android |  |  |  |  |
| Android |  |  |  |  |
| iOS |  |  |  |  |

### 8.3 Bug Tracking (Sprint 4)

| Bug ID | Description | How it was detected | Status (Open/Fix in progress/Fixed) | Sprint 4 impact |
|--------|-------------|---------------------|-------------------------------------|-----------------|
| BUG-013 | `[bug title]` | `[e.g. profiling session, TA feedback]` | `[status]` | `[short note]` |
| BUG-014 |  |  |  |  |

</be>
</details>

---

<details>
<summary><h1> 9. Ethics & Process Competences </h1></summary>
<be>

### 9.1 Ethics Video

- **Link:** `[https://youtu.be/XXXXX]`  
- **Short reflection (2–3 bullets):**  
  - _[How you relate the video to your app: data, escrow, trust, privacy.]_

### 9.2 Use of Repository & Team Process

- **Git flow / branches:**  
  - _[Describe briefly how you used branches, merge requests, issues, milestones.]_  

- **Evidence of collaboration:**  
  - _[Issue board screenshots, MR references, or short description: “each feature with its own MR, code reviews, etc.”]_  

</be>
</details>

---