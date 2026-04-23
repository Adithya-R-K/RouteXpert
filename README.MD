# 🚚 RouteXpert — Smart Delivery Route Optimizer

> **ADSA-powered multi-algorithm delivery optimizer** using BST · Hash Table · Merge Sort · Binary Search · Kruskal MST · Prim's MST · Branch & Bound TSP · Multistage Graph DP · BFS on MST · 0/1 Knapsack VRP

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Installation](#installation)
- [CSV Format](#csv-format)
- [System Architecture](#system-architecture)
- [Algorithm Flowcharts](#algorithm-flowcharts)
- [Scoring Formula](#scoring-formula)
- [Pages & Navigation](#pages--navigation)
- [Multi-Vehicle Routing (VRP)](#multi-vehicle-routing-vrp)
- [Complexity Summary](#complexity-summary)

---

## Overview

RouteXpert is a **Streamlit** web application that takes a CSV of delivery stops and computes optimal delivery routes using **10 different ADSA algorithms**. It compares all routes side-by-side, ranks them by a composite profit/time score, and supports **multi-vehicle fleet routing (VRP)** via 0/1 Knapsack assignment.

---

## Features

- 📂 CSV upload with automatic column validation
- 📍 Origin selection via manual GPS or city preset
- 🎛️ Priority filter, stop limit, and min order value filter
- 🗺️ Interactive Folium map + static Matplotlib map
- 📊 Per-algorithm route maps and insight charts
- 🚚 Multi-vehicle routing with Knapsack loading + load balancing
- 🌲 Live BST search and range queries
- 🗄️ Hash Table chain-length visualization
- 🔃 Merge Sort results across 3 sort keys
- 🔎 Binary Search step-by-step trace

---

## Tech Stack

| Layer | Library |
|---|---|
| UI | Streamlit |
| Maps | Folium + streamlit-folium |
| Charts | Matplotlib, NumPy |
| Data | Pandas |
| Algorithms | Pure Python (custom implementations) |

---

## Installation

```bash
# 1. Clone the repo
git clone https://github.com/your-repo/routexpert.git
cd routexpert

# 2. Create virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install streamlit pandas matplotlib numpy folium streamlit-folium

# 4. Run the app
streamlit run app.py
```

---

## CSV Format

Your CSV **must** contain these columns:

| Column | Type | Description |
|---|---|---|
| `customer_name` | string | Delivery recipient name |
| `latitude` | float | GPS latitude |
| `longitude` | float | GPS longitude |
| `order_value` | float | Order value in ₹ |
| `priority` | string | `HIGH` / `MEDIUM` / `LOW` |
| `service_time_min` | int | Time to service stop (minutes) |

Optional columns (auto-filled with defaults if absent):

| Column | Default |
|---|---|
| `address` | `""` |
| `city` | `""` |
| `weight_kg` | `1.0` |
| `delivery_id` | `D000, D001, …` |

### Sample CSV

```csv
customer_name,latitude,longitude,order_value,priority,service_time_min,weight_kg,city
Arjun Sharma,11.0230,76.9700,1500,HIGH,15,5.0,Coimbatore
Priya Menon,11.0050,76.9600,800,MEDIUM,10,2.5,Coimbatore
Ravi Kumar,11.0350,76.9900,2200,HIGH,20,8.0,Coimbatore
Deepa Nair,10.9950,76.9450,400,LOW,8,1.0,Coimbatore
Karthik Raj,11.0150,77.0100,1100,MEDIUM,12,3.5,Coimbatore
```

---

## System Architecture

```mermaid
flowchart TD
    A([User Uploads CSV]) --> B[Validate Columns]
    B --> C[Set Origin Location]
    C --> D[Apply Filters\nPriority / Stops / Min Value]
    D --> E[Build N×N Distance Matrix\nHaversine]

    E --> F1[Build BST\nKeyed by order_value]
    E --> F2[Build Hash Table\nKeyed by customer_name]
    E --> F3[Merge Sort\nProfit / Time / Priority]

    F1 & F2 & F3 --> G{Number of Vehicles?}

    G -->|1 Vehicle| H[Single-Vehicle Routing]
    G -->|>1 Vehicles| I[Multi-Vehicle VRP]

    H --> H1[Branch & Bound TSP]
    H --> H2[Multistage Graph DP]
    H --> H3[MergeSort Profit-First]
    H --> H4[Kruskal MST + BFS]
    H --> H5[Prim MST + BFS]
    H --> H6[BST Inorder Route]

    H1 & H2 & H3 & H4 & H5 & H6 --> J[Score All Routes\nProfit+Bonus / Time]
    J --> K[Rank & Display Results]

    I --> I1[0/1 Knapsack\nAssign deliveries to vehicles]
    I1 --> I2[Load Balancer\nRebalance stop counts]
    I2 --> I3[Per-Vehicle Routing\nBest algorithm per sub-problem]
    I3 --> I4[Fleet Summary]

    K --> L[Route Map Page]
    K --> M[Analytics Page]
    K --> N[Algorithm Details Page]
    I4 --> L
```

---

## Algorithm Flowcharts

### 1. Haversine Distance

```mermaid
flowchart LR
    A([lat1, lon1, lat2, lon2]) --> B[Convert to radians]
    B --> C[Compute Δlat, Δlon]
    C --> D["a = sin²(Δlat/2) + cos(lat1)·cos(lat2)·sin²(Δlon/2)"]
    D --> E["dist = R · 2 · arcsin(√a)"]
    E --> F([Distance in km])
```

---

### 2. Binary Search Tree (BST)

```mermaid
flowchart TD
    A([Insert delivery\nkey = order_value]) --> B{Root is None?}
    B -->|Yes| C[Create Root Node]
    B -->|No| D{key < node.key?}
    D -->|Yes| E[Go Left]
    D -->|No| F{key > node.key?}
    F -->|Yes| G[Go Right]
    F -->|No| H[Update existing node]
    E --> D
    G --> D

    I([Search key]) --> J{Node is None?}
    J -->|Yes| K[Return None — Not Found]
    J -->|No| L{key == node.key?}
    L -->|Yes| M([Return Node])
    L -->|No| N{key < node.key?}
    N -->|Yes| O[Search Left]
    N -->|No| P[Search Right]
    O --> J
    P --> J
```

---

### 3. Hash Table with Separate Chaining

```mermaid
flowchart TD
    A([PUT: key, value]) --> B["hash(key) = Σ ord(ch)×31 mod size"]
    B --> C[Go to bucket index]
    C --> D{Key exists in chain?}
    D -->|Yes| E[Update value in-place]
    D -->|No| F[Append to chain]

    G([GET: key]) --> H["hash(key) → bucket index"]
    H --> I[Scan chain for key]
    I --> J{Found?}
    J -->|Yes| K([Return value])
    J -->|No| L([Return default])
```

---

### 4. Merge Sort (Divide & Conquer)

```mermaid
flowchart TD
    A([Array of n deliveries]) --> B{len ≤ 1?}
    B -->|Yes| C([Return as-is])
    B -->|No| D[Split at midpoint]
    D --> E[Merge Sort Left Half]
    D --> F[Merge Sort Right Half]
    E --> G[Merge: compare key_fn values]
    F --> G
    G --> H([Sorted Array])
```

---

### 5. Binary Search on Profit List

```mermaid
flowchart TD
    A([target_value, sorted_indices]) --> B[lo=0, hi=n-1]
    B --> C{lo ≤ hi?}
    C -->|No| D[Return closest match]
    C -->|Yes| E["mid = (lo+hi)//2"]
    E --> F{vals\[mid\] == target?}
    F -->|Yes| G([Return mid, steps])
    F -->|No| H{vals\[mid\] < target?}
    H -->|Yes| I[hi = mid - 1]
    H -->|No| J[lo = mid + 1]
    I --> C
    J --> C
```

---

### 6. Kruskal's MST + BFS Route

```mermaid
flowchart TD
    A([N nodes, all edges]) --> B[Merge Sort edges by weight]
    B --> C[Initialize Union-Find\nparent\[i\]=i]
    C --> D[For each edge u-v in sorted order]
    D --> E{find\[u\] ≠ find\[v\]?}
    E -->|Yes| F[Add edge to MST\nUnion u and v]
    E -->|No| G[Skip — would form cycle]
    F --> H{MST has N-1 edges?}
    H -->|Yes| I[MST Complete]
    H -->|No| D
    G --> D
    I --> J[Build adjacency list]
    J --> K[BFS from node 0]
    K --> L([Delivery order = BFS traversal])
```

---

### 7. Prim's Algorithm + BFS Route

```mermaid
flowchart TD
    A([Distance Matrix N×N]) --> B[key\[0\]=0, all others=∞]
    B --> C{All nodes in MST?}
    C -->|No| D[Pick u = min key not in MST]
    D --> E[Add u to MST]
    E --> F[For each neighbor v not in MST]
    F --> G{d\[u\]\[v\] < key\[v\]?}
    G -->|Yes| H[Update key\[v\] = d\[u\]\[v\]\nparent\[v\] = u]
    G -->|No| I[Skip]
    H --> C
    I --> C
    C -->|Yes| J[Build MST adjacency list]
    J --> K[BFS from node 0]
    K --> L([Delivery order = BFS traversal])
```

---

### 8. Branch & Bound TSP

```mermaid
flowchart TD
    A([Start at node 0]) --> B[Mark node 0 visited]
    B --> C[Recursive DFS over unvisited nodes]
    C --> D{All N nodes visited?}
    D -->|Yes| E[Add return-to-origin cost]
    E --> F{total < best_cost?}
    F -->|Yes| G[Update best_cost + best_tour]
    F -->|No| H[Discard]
    D -->|No| I{Current cost ≥ best_cost?}
    I -->|Yes| J[🪓 PRUNE — backtrack]
    I -->|No| K[Try each unvisited neighbor]
    K --> C
    G --> L([Return optimal tour])
```

---

### 9. Multistage Graph DP

```mermaid
flowchart TD
    A([Deliveries with priorities]) --> B[Partition into stages\nHIGH → MEDIUM → LOW]
    B --> C[Init dp\[i\] = distance from origin\nfor all HIGH nodes]
    C --> D[For each stage transition\nHIGH→MEDIUM, MEDIUM→LOW]
    D --> E[For each node j in next stage]
    E --> F[For each node i in current stage]
    F --> G{dp\[i\] + d\[i\]\[j\] < dp\[j\]?}
    G -->|Yes| H[dp\[j\] = dp\[i\] + d\[i\]\[j\]\nprev\[j\] = i]
    G -->|No| I[Skip]
    H --> E
    I --> E
    D --> J[Find best last-stage node\nmin dp in LOW stage]
    J --> K[Backtrack via prev\[\] array]
    K --> L([Priority-staged optimal path])
```

---

### 10. 0/1 Knapsack Vehicle Loading

```mermaid
flowchart TD
    A([Deliveries pool\nweights, values, capacity]) --> B[Scale weights × 10 for integer DP]
    B --> C["Build dp[n+1][cap+1] table\n0/1 bottom-up DP"]
    C --> D[For i = 1 to n\nFor c = 0 to cap_int]
    D --> E{Item fits AND improves value?}
    E -->|Yes| F["dp[i][c] = dp[i-1][c-w] + v"]
    E -->|No| G["dp[i][c] = dp[i-1][c]"]
    F --> D
    G --> D
    D --> H[Backtrack from dp\[n\]\[cap\]\nto find selected items]
    H --> I([Chosen delivery indices])
    I --> J[Remove from pool\nRepeat for next vehicle]
    J --> K{More vehicles?}
    K -->|Yes| A
    K -->|No| L[Round-robin leftover deliveries]
    L --> M([Vehicle assignments complete])
```

---

### Multi-Vehicle VRP Pipeline

```mermaid
flowchart TD
    A([dff, global_d_mat, origin\nnum_vehicles, capacity]) --> B[0/1 Knapsack Assignment\nassign_deliveries_knapsack]
    B --> C[Load Balancer\nbalance_vehicle_loads]
    C --> D[For each vehicle v]
    D --> E[Extract sub-DataFrame\n+ sub-distance matrix]
    E --> F{Stops ≤ 8?}
    F -->|Yes| G[Run B&B TSP]
    F -->|No| H[Skip B&B]
    G --> I[Run Multistage DP]
    H --> I
    I --> J[Run MergeSort Profit]
    J --> K[Run Kruskal+BFS]
    K --> L[Run Prim+BFS]
    L --> M[Score all candidates\nPick highest score]
    M --> N[Map local → global indices]
    N --> O{More vehicles?}
    O -->|Yes| D
    O -->|No| P([VRP Results:\nroutes_per_vehicle dict])
```

---

## Scoring Formula

```
Score = (Total_Profit + Priority_Bonus) ÷ Total_Time_Minutes

Priority Bonus:  HIGH = +₹300  |  MEDIUM = +₹100  |  LOW = +₹0
Total Time     = Travel Time (distance ÷ 40 km/h × 60) + Σ service_time_min
```

Higher score = more rupees earned per minute of delivery time.

---

## Pages & Navigation

| Page | Description |
|---|---|
| 🏠 Upload & Configure | Upload CSV, set origin, apply filters, configure vehicles, run optimization |
| 🗺️ Route Map | View all routes ranked, interactive Folium map, per-algorithm maps, VRP results |
| 📊 Analytics | Bar charts comparing profit/time/distance, priority pie chart, merge sort tables |
| 🔬 Algorithm Details | Explanation of all 10 algorithms with complexity |
| 🧪 Data Structures Demo | Live BST search/range, hash table lookup, merge sort tabs, binary search trace |

---

## Multi-Vehicle Routing (VRP)

Set **Number of Vehicles > 1** on the Upload page to enable:

1. **0/1 Knapsack** assigns deliveries to vehicles maximizing `order_value + priority_bonus` within `capacity_per_vehicle` kg
2. **Load Balancer** redistributes stops so no vehicle has drastically fewer deliveries
3. **Per-vehicle routing** runs all applicable algorithms on each vehicle's sub-problem and picks the best score
4. Results appear under **Multi-Vehicle Routing Results** on the Route Map page

---

## Complexity Summary

| Algorithm | Time | Space |
|---|---|---|
| Haversine (full matrix) | O(N²) | O(N²) |
| BST Insert/Search | O(log N) avg | O(N) |
| Hash Table Put/Get | O(1) avg | O(N) |
| Merge Sort | O(N log N) | O(N) |
| Binary Search | O(log N) | O(1) |
| Kruskal MST | O(E log E) | O(V+E) |
| Prim's MST | O(V²) | O(V) |
| Branch & Bound TSP | O(N!) worst | O(N) |
| Multistage Graph DP | O(V²·S) | O(V) |
| BFS on MST | O(V+E) | O(V) |
| 0/1 Knapsack | O(N·C) | O(N·C) |

> N = number of stops, E = edges, V = vertices, S = priority stages, C = scaled capacity

---

## Project Structure

```
routexpert/
├── app.py              # Main Streamlit application (all logic in one file)
├── README.md           # This file
├── sample_data/
│   └── deliveries.csv  # Sample delivery dataset
└── requirements.txt    # Python dependencies
```

### requirements.txt

```
streamlit>=1.32.0
pandas>=2.0.0
matplotlib>=3.7.0
numpy>=1.24.0
folium>=0.15.0
streamlit-folium>=0.18.0
```

---

*Built with ❤️ using Python · Streamlit · Pure ADSA implementations*