# UniFlowX — Smart Campus Request Management System

A professional Python desktop application for managing campus service requests. Built as a university-level Data Structures & Algorithms (DSA) semester project with a polished administrative UI, custom algorithm implementations, and reliable JSON persistence.

## 1. Project Overview

UniFlowX lets campus staff and administrators:

- Submit and track maintenance / IT / facility requests
- Automatically calculate priority and enforce emergency-first processing
- Assign the most suitable available staff using skill matching and shortest-path distance
- Monitor SLAs and overdue work
- Manage shared campus resources
- Explore campus routes with Dijkstra’s algorithm
- Inspect and benchmark the underlying DSA structures

The **Dashboard** is the mandatory landing page and always reflects live data from the persisted JSON files.

## 2. Feature List (Exactly 15)

### Normal Features (8)

1. **Request Submission** — Full form with validation, auto ID, timestamp, priority calculation, JSON save.
2. **Automatic Priority Calculation** — Documented scoring formula with configurable thresholds; emergencies independent of score.
3. **Normal FIFO Queue & Emergency Processing** — Custom queue + max-heap; emergencies always first; stale-entry rejection.
4. **Request Lifecycle & History** — Statuses: Created → Assigned → In Progress → Resolved → Closed; full timestamped history.
5. **Staff Assignment & Workload Management** — Skill match, availability, workload, Dijkstra distance recommendation.
6. **Request Searching & Sorting** — Linear search, hash lookup, custom sorts by priority / date / waiting time.
7. **SLA & Deadline Monitoring** — Priority-based deadlines, overdue detection, visual distinction on dashboard.
8. **Dashboard & Resource Inventory** — Live metrics, charts, resource allocate/release with quantity guards.

### Advanced DSA Features (7)

9. **Hash Table** — Custom separate-chaining hash table for O(1) average request-ID lookup; kept in sync and rebuilt on load.
10. **Custom Max Heap & Priority Queue** — Insert / extract-max / heapify with deterministic tie-breaking; emergency-first rule.
11. **Binary Search Tree** — BST keyed by request ID; insert / search / delete synchronized with primary store.
12. **Recursion & Tree Traversal** — Recursive inorder, preorder, postorder with base/recursive case documentation in UI.
13. **Campus Graph** — Adjacency-list weighted graph; view and extend; persisted to `campus_graph.json`.
14. **Dijkstra’s Shortest Path & Nearest Suitable Staff** — Educational Dijkstra + staff recommendation by distance + skills.
15. **DSA Performance Comparison Lab** — Linear vs Hash, QuickSort vs MergeSort on 100 / 500 / 1 000 / 5 000 records; real `time.perf_counter()` medians.

## 3. Installation & Execution

### Requirements

- Python 3.8+ (standard library only; Tkinter is included with most Python distributions)
- No third-party packages required

### Run (Windows / Linux / macOS)

```bash
cd UniFlowX
python main.py
```

On some Linux systems you may need:

```bash
sudo apt install python3-tk
```

## 4. Project Structure

```
UniFlowX/
├── main.py              # Entry point
├── models.py            # Request, Staff, Resource models + validation
├── dsa.py               # Queue, MaxHeap, HashTable, BST, Graph, Dijkstra,
│                        # QuickSort, MergeSort, Linear Search
├── storage.py           # Safe JSON load/save, sample data seeding
├── logic.py             # Priority, lifecycle, assignment, SLA, dashboard metrics
├── gui.py               # Full Tkinter professional interface
├── data/
│   ├── requests.json
│   ├── staff.json
│   ├── resources.json
│   └── campus_graph.json
├── tests/
│   └── test_dsa.py
└── README.md
```

## 5. Sample Data

On first launch the application seeds:

- 5 sample requests (including one emergency and one resolved)
- 7 staff members with varied skills and locations
- 7 resource types (computers, projectors, chairs, …)
- 15 campus locations and realistic walking edges

All sample data is written only when the corresponding JSON file is missing.

## 6. DSA Explanations & Complexities

| Structure / Algorithm | Average | Worst | Notes |
|-----------------------|---------|-------|-------|
| FIFO Queue            | O(1) enqueue / O(n) dequeue* | — | *list-based educational implementation |
| Max Heap              | O(log n) insert/extract | O(n) build | Binary heap with score + tie-breaker |
| Hash Table            | O(1) | O(n) | Separate chaining, dynamic resize |
| BST Search / Insert   | O(log n) | O(n) | Unbalanced; keyed by request ID |
| Dijkstra              | O(V²) | — | List-based PQ for clarity |
| Linear Search         | O(n) | O(n) | |
| QuickSort             | O(n log n) | O(n²) | |
| MergeSort             | O(n log n) | O(n log n) | Stable |

## 7. Priority Formula & SLA Rules

```
score = (urgency_weight × 40) + (severity_weight × 30) + (people_factor × 30)

urgency_weight : Low=0.25, Medium=0.5, High=0.75, Emergency=1.0
severity_weight: Minor=0.25, Moderate=0.5, Major=0.75, Severe=1.0
people_factor  = min(people_affected / 100, 1.0)

Thresholds:
  Critical : score ≥ 80  OR  urgency == Emergency
  High     : 60 ≤ score < 80
  Medium   : 40 ≤ score < 60
  Low      : score < 40
```

**Emergency requests are always processed before any non-emergency request**, regardless of numeric score.

### SLA Deadlines (from submission)

| Priority  | Hours |
|-----------|-------|
| Critical  | 2     |
| High      | 8     |
| Medium    | 48    |
| Low       | 72    |

## 8. JSON Persistence Design

- UTF-8 JSON files under `data/`
- Atomic writes (temp file + `os.replace`)
- Validation on load; invalid records are skipped, never wipe good data
- Missing files are created with safe sample defaults
- Derived structures (hash table, BST, queues, heap) are rebuilt from the primary request list after every load and after mutations

## 9. Exception Handling Strategy

All user-facing operations catch expected failures and show `tkinter.messagebox` dialogs:

- Missing / invalid form fields
- Duplicate request IDs
- Illegal status transitions
- Unavailable or unskilled staff
- Negative or over-allocated resources
- Unreachable graph routes
- Corrupted / unreadable JSON (with recovery message)

Bare `except` clauses are avoided; failures never silently destroy saved data.

## 10. Test Instructions

```bash
cd UniFlowX
python -m pytest tests/ -v
# or
python tests/test_dsa.py
```

Tests cover: Queue, MaxHeap (including tie-break), HashTable (collision + resize), BST (CRUD + traversals), Graph/Dijkstra, sorting, linear search, priority formula, and index invariants.

## 11. Benchmarking Methodology

The DSA Performance Lab:

1. Generates identical random datasets of size N ∈ {100, 500, 1000, 5000}
2. Runs each algorithm 5 times
3. Reports the **median** wall-clock time via `time.perf_counter()`
4. Displays results in a readable table inside the GUI

Timings naturally vary with CPU, Python version, OS scheduling, and dataset shape. Results are never fabricated.

## 12. Known Limitations & Future Improvements

- BST is unbalanced (worst-case O(n)); an AVL/Red-Black tree would be a natural extension.
- Dijkstra uses a simple list priority queue (O(V²)); a binary-heap PQ would improve large graphs.
- Single-user desktop only; no multi-user concurrency control.
- No role-based authentication (intentionally out of scope for the DSA project).
- Charts are native Canvas bar charts (no Matplotlib dependency).

## Feature-to-Code Mapping (for viva)

| Feature | Primary files / symbols |
|---------|-------------------------|
| 1 Request Submission | `gui._build_submit`, `logic.submit_request`, `models.Request.validate` |
| 2 Priority Calculation | `logic.calculate_priority` |
| 3 FIFO + Emergency Heap | `dsa.Queue`, `dsa.MaxHeap`, `logic.get_next_to_process` |
| 4 Lifecycle & History | `logic.transition_status`, `models.HistoryEntry` |
| 5 Staff Assignment | `logic.recommend_staff`, `logic.assign_staff` |
| 6 Search & Sort | `logic.search_requests`, `logic.sort_requests`, `dsa.linear_search` |
| 7 SLA Monitoring | `logic.is_overdue`, `logic.compute_deadline`, GUI SLA page |
| 8 Dashboard & Resources | `logic.dashboard_metrics`, `gui._build_dashboard`, resource methods |
| 9 Hash Table | `dsa.HashTable`, used in `UniFlowXApp.hash_table` |
| 10 Max Heap | `dsa.MaxHeap` |
| 11 BST | `dsa.BST` |
| 12 Traversals | `BST.inorder / preorder / postorder` (recursive) |
| 13 Campus Graph | `dsa.Graph`, `storage` graph load/save |
| 14 Dijkstra | `dsa.dijkstra`, GUI Map page |
| 15 Performance Lab | `gui._build_lab`, `gui._run_benchmarks` |

---

**UniFlowX** — built for demonstration, defence, and real educational value.
