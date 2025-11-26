# Sprint 4 – Wiki  
*Team 26 – Tech Marketplace App*

---

## 0. Quick Links

- **Repository:** `[link to repo]`
- **Branch for Sprint 4:** `sprint4/[branch-name]`
- **App builds:**  
  - Android: `[Firebase App Distribution link]`  
  - iOS: `[TestFlight / instructions link]`

---

## 1. Scope of Sprint 4

- **Goal of this sprint:**  
  _[Short paragraph: what Sprint 4 focuses on – new features, performance micro-optimizations, concurrency, local storage, caching, and consolidating all strategies.]_

- **Relation to previous sprints:**  
  - Sprint 2: _[1–2 bullets: main focus]_  
  - Sprint 3: _[1–2 bullets: main focus]_  
  - Sprint 4: _[1–2 bullets: what’s new on top of that]_  

- **Platforms:**  
  - Flutter: _[brief note]_  
  - Kotlin: _[brief note]_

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

> **This is for point 4 and 5 of the description (X new features + X views).
> Mark clearly which features are S2/S3/S4 and which ones implement threading, local storage, caching, connectivity.**

### 4.1 Features List (Updated)

| ID | Feature | Platform | Sprint (2/3/4) | Uses Multi-threading? | Uses Local Storage? | Uses Caching? | Uses Eventual Connectivity? | Description (1–2 lines) | Author |
|----|---------|----------|----------------|------------------------|---------------------|--------------|-----------------------------|--------------------------|--------|
| F-01 | `[Feature name]` | Flutter | 4 | ✅ / ❌ | ✅ / ❌ | ✅ / ❌ | ✅ / ❌ | `[short description]` | `[name]` |
| F-02 |  | Kotlin | 4 |  |  |  |  |  |  |
| … |  |  |  |  |  |  |  |  |  |

> Make sure it’s obvious which **X new features** belong to Sprint 4 and which one satisfies each requirement:
> - at least one = multi-threading/concurrency per app  
> - at least one = local storage per app  
> - at least one = caching per app  
> - all features have eventual connectivity

### 4.2 Views Implemented in Sprint 4

| View ID | Screen / View Name | Platform | Sprint (2/3/4) | Features used | Purpose | Author |
|---------|--------------------|----------|----------------|---------------|---------|--------|
| V-01 | `[view name]` | Flutter | 4 | `[F-xx, F-yy]` | `[what it does]` | `[name]` |
| V-02 |  | Kotlin | 4 |  |  |  |
| … |  |  |  |  |  |  |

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

## 10. Contributions

> Same style as previous sprints: use *Author* / *Authors* tags inside each section.

- **Contributions convention:**  
  - When a section has `*Author:*`, that person is the main owner.  
  - If no author is explicitly written in the section, content is considered **collective**.

- You can finish with a small bullet list:

  - **Flutter app:** `[names + short summary]`  
  - **Kotlin app:** `[names + short summary]`  
  - **Backend / analytics / profiling:** `[names + short summary]`  
  - **Wiki & documentation:** `[names + short summary]`

---