# Sprint 3 – Wiki  

---

## 1. Feature List  
| Feature | Status (New / Improved) | Description | Author |
|---------|-------------------------|-------------|--------|
| [Feature Name] | [New/Improved] | Short description of what it does and context | [Author] |
| … | … | … | … |

---

## 2. Business Questions (BQs) for Sprint 3  
| BQ ID | Question | Type | Rationale | Implementation Screen/Data |
|-------|----------|------|-----------|--------------------------|
| BQ 3.1 | [Text of question] | Type [1/2/3/4/5] | Explanation of why this question matters | e.g., Dashboard > Analytics |
| … | … | … | … | … |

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
We follow an offline-first architecture: the local data source is the canonical source of truth for reads, while the remote network source is synchronised when connectivity allows. :contentReference[oaicite:0]{index=0}  

**Flow Diagram**  
*(Add image here, e.g., `images/connectivity_flow.png`)*  
```
UI → ViewModel → UseCase → Repository
                   ├─ Local Data Source (Room/Files)
                   └─ Network Data Source (REST API)
```
**Key Components & Logic**  
- **Connectivity Monitor**: Observes network state and triggers pending queue when online.  
- **Outbox / Pending Queue**: Data or actions that failed due to connectivity are enqueued locally until network is available.  
- **Retry Mechanism**: Uses exponential back-off for retries (e.g., 2s, 4s, 8s…) with max limit.  
- **Repository Abstraction**: Upper layers always interact via repository, not directly with network; local + network sources hidden behind repository. :contentReference[oaicite:1]{index=1}  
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
- List of data types (drafts, user prefs, queued actions, cached entities)  
### 4.2 Technology & Implementation  
- Specify technology used (Room/SQLite, DataStore, SharedPreferences, CoreData, Files)  
- Example pseudocode or code snippet  
### 4.3 Lifecycle & Sync  
- When data is written, when is it deleted/synced  
- Conditions (app close, network, time)  
### 4.4 Feature Examples  
| Feature | Local Storage Behavior |
|---------|------------------------|
| [Feature] | Description of local storage logic |

---

## 5. Caching Strategy  
### 5.1 Cache Scope  
- What is cached (listings, images, details) and why  
### 5.2 Invalidation & TTL  
- TTL values, invalidation triggers (manual refresh, new data)  
### 5.3 Architecture  
- Diagram or description: UI ↔ Cache Layer ↔ Network Layer  
### 5.4 Feature Examples  
| Feature | Cache Behavior | TTL / Conditions |
|---------|---------------|------------------|
| [Feature] | … | … |

---

## 6. Multi-Threading / Concurrency Strategy  
### 6.1 Rationale  
- Why concurrency is needed (heavy tasks, responsiveness)  
### 6.2 Implementation Details  
- Technology used (Coroutines, Executors, Isolates, Async/Await)  
- Code snippet or pseudocode  
### 6.3 Feature-by-Feature Application  
| Feature | Threading / Concurrency Flow |
|---------|------------------------------|
| [Feature] | Description of background threads, cancellation, UI thread interaction |

---

## 7. Cross-Team Knowledge  
For each team member (other than yourself), write one short paragraph describing how you understand their strategy (storage, caching, concurrency, or connectivity).  
- **Member A**: …  
- **Member B**: …  
- …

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
### 9.1 Device Testing  
- List of real device models tested  
- Summary of test environments (network offline, switching networks)  
### 9.2 Known Bugs & Mitigations  
| Bug ID | Description | Status / Mitigation |
|--------|-------------|---------------------|
| [BUG-001] | … | Fixed / Work-around |
| … | … | … |
> *Note: Each bug found may deduct 0.3 points — ensure you document them.*

---

## 10. Git Flow & Team Collaboration Evidence  
### 10.1 Version Control Process  
- Description of branch naming (feature/, develop, main), pull requests, squash & merge  
### 10.2 Issue / Milestone Tracking  
- Screenshots or links to Kanban board, issues closed  
### 10.3 Commits & Contributions  
- Summary of contributions per team member (commits count, features worked on)  
### 10.4 Team Competences  
- Summary of usage of repository tools per individual and overall team (milestones, board, merge strategy)  

---

## 11. Ethics & Collaboration  
- Link to Ethics video  
- Statement of team collaboration practices and adherence to guidelines  
- Contributions acknowledgement (same format as previous sprints)  
