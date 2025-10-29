# Sprint 3 – Wiki  
**Project:** [Project Name]  
**Team:** [Group X]  
**Platform:** [Android / iOS / Flutter]  
**Sprint Duration:** [Start Date] → [End Date]  
**Deliverable Date:** November 1, 2025  
**Team Members:** [Name1, Name2, …]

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
Brief description of how the app handles connectivity issues (offline, reconnection, sync).  
### 3.2 Feature-by-Feature Behavior  
| Feature | Connectivity Scenario | Behavior (Offline / Retry / Sync) |
|---------|----------------------|----------------------------------|
| [Feature] | [e.g., Create Listing] | Description of offline flow, queue, sync logic |
| … | … | … |
### 3.3 Architectural Approach  
- Explanation of pattern used (e.g., Outbox, Retry Back-off, Listener for connectivity)  
- Diagram: (add image link here)  
### 3.4 Trade-offs and UX Notes  
Short discussion on trade-offs (data freshness vs availability), user feedback, and how UX handles connectivity states.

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
