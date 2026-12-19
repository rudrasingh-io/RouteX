# RouteX — Intelligent Last-Mile Delivery Optimizer

**Deterministic multi-stage logistics optimization engine combining 0/1 Knapsack Dynamic Programming, Dijkstra's Shortest Path, and Deadline-Aware Greedy Routing.**

[**Live Demo**](https://routex-liart.vercel.app) · [Architecture](#2-multi-stage-algorithmic-architecture) · [Complexity & Trade-offs](#3-algorithmic-formulations--complexity) · [Quick Start](#5-quick-start) · [Tests](#7-automated-testing) · MIT License

**Stack:** Python 3.10+ · FastAPI · Pydantic v2 · React 19 · TypeScript · Vite · Tailwind CSS v4 · Leaflet · Recharts · `19` Pytest tests

---

## Application Preview

| Operations Dashboard & Live Route Map | 0/1 Knapsack DP Matrix & Backtracking |
|---|---|
| ![RouteX Dashboard](docs/assets/01_dashboard.png) | ![0/1 Knapsack DP Table](docs/assets/02_knapsack_dp_table.png) |

---

## 1. Overview & Problem Statement

Last-mile delivery accounts for over half of urban logistics operating costs. Dispatchers operating under strict vehicle payload limits ($C$), variable road traffic, and tight delivery windows must solve five coupled problems simultaneously:

1. **Order Selection:** Which delivery requests maximize total revenue while strictly respecting vehicle capacity?
2. **Capacity & Deadline Pruning:** Which orders must be excluded because they reduce net value or violate delivery windows?
3. **Dispatch Sequencing:** In what order should accepted parcels be delivered to satisfy deadlines?
4. **Network Routing:** What is the shortest path across the urban road graph under dynamic traffic multipliers?
5. **Schedule Validation:** Does every stop satisfy payload, precedence, and non-negative slack-time guarantees?

**RouteX** solves this pipeline deterministically with zero mock numbers and an interactive React + Leaflet simulator.

---

## 2. Multi-Stage Algorithmic Architecture

```mermaid
flowchart TD
    A["Delivery Requests Pool (n orders) & Vehicle Specs"] --> B["Stage 1: Road Network Travel Times (Dijkstra)"]
    B --> C["Stage 2: Optimal Order Selection (0/1 Knapsack DP)"]
    C --> D["Stage 3: Deadline-Aware Greedy Sequencing"]
    D --> E["Stage 4: Constraint & Timeline Validation"]
    E --> F["Stage 5: Analytics, Replay & Leaflet Map Visualization"]
```

---

## 3. Algorithmic Formulations & Complexity

### A. 0/1 Knapsack via Dynamic Programming (`backend/app/algorithms/knapsack.py`)
- **Role:** Selects the globally optimal discrete subset of deliveries within vehicle capacity $C$ ($1\text{ kg}$ resolution).
- **Recurrence:**
  $$\text{dp}[i][c] = \begin{cases} \max\left(\text{dp}[i-1][c],\, \text{profit}[i] + \text{dp}[i-1][c - \text{weight}[i]]\right) & \text{if } \text{weight}[i] \le c \\ \text{dp}[i-1][c] & \text{otherwise} \end{cases}$$
- **Complexity:** Time $\mathcal{O}(n \cdot C)$ · Space $\mathcal{O}(n \cdot C)$ (**Globally Optimal**)

### B. Dijkstra's Shortest Path (`backend/app/algorithms/dijkstra.py`)
- **Role:** Computes shortest travel times across the weighted road network $G = (V, E)$ with configurable traffic congestion scaling.
- **Complexity:** Time $\mathcal{O}((V + E) \log V)$ · Space $\mathcal{O}(V + E)$ (**Globally Optimal**)

### C. Deadline-Aware Greedy Heuristic (`backend/app/algorithms/greedy.py`)
- **Role:** Sequences accepted parcels into a depot-to-depot route using urgency, profit, weight, and travel-time priority scoring.
- **Complexity:** Time $\mathcal{O}(k^2)$ · Space $\mathcal{O}(k)$ (**Polynomial Heuristic**)

### D. Constraint & Schedule Validator (`backend/app/algorithms/validation.py`)
- **Role:** Audits payload limits at every stop, deadline slack ($\ge 0$), and depot start/end invariants.

### Engineering Trade-offs
- **Why 0/1 Knapsack DP over Greedy ratio sorting?** Parcels are discrete (cannot deliver half a box). Ratio sorting leaves unused capacity and misses higher-value combinations; DP guarantees global revenue optimality within $C$.
- **Why Dijkstra over Floyd-Warshall?** Urban road travel times are non-negative and the graph is sparse, so min-heap Dijkstra runs in $\mathcal{O}((V+E)\log V)$ on demand instead of $\mathcal{O}(V^3)$ preprocessing.
- **Why Greedy sequencing for route order?** Time-windowed TSP (TSPTW) is NP-hard; a transparent polynomial heuristic ($\mathcal{O}(k^2)$) avoids exponential runtime while remaining auditable via step-by-step trace logs.

---

## 4. Tech Stack

- **Backend:** Python 3.10+, FastAPI, Pydantic v2, Pytest (`19` automated tests)
- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS v4, Leaflet (`react-leaflet`), Recharts, Lucide React

---

## 5. Quick Start

### Prerequisites
- [Python 3.10+](https://www.python.org/downloads/)
- [Node.js 18+](https://nodejs.org/)

### Windows One-Click Launcher
```powershell
git clone https://github.com/rudrasingh-io/RouteX.git
cd RouteX
.\run.bat
```

### Manual Setup

<details>
<summary>Manual backend & frontend setup</summary>

**Terminal 1 — Backend API (`http://127.0.0.1:8001`):**
```powershell
cd backend
python -m venv .venv
.venv\Scripts\activate
pip install fastapi uvicorn pydantic pytest httpx
$env:PYTHONPATH = "."
python -m uvicorn app.main:app --host 127.0.0.1 --port 8001
```

**Terminal 2 — Frontend UI (`http://localhost:5173`):**
```powershell
cd frontend
npm install
npm run dev
```
</details>

---

## 6. Interactive Features & Walkthrough

1. **Optimization Dashboard (`http://localhost:5173`):** Run the multi-stage pipeline and inspect revenue, capacity utilization, on-time rate, and route distance.
2. **Algorithm Lab (`Header -> Algorithm Lab`):** Experiment with the live Bellman recurrence calculator, Big-O comparison, and one-click constraint stress-test scenarios (`2.0x` traffic, `12 kg` capacity crunch, `30 kg` expansion).
3. **Step-by-Step Visualizer & DP Table:** Step through DP matrix cells, Dijkstra heap relaxations, and greedy selection scores.
4. **Interactive Map & What-If Simulation:** Watch the stop-by-stop route animation on Leaflet and export operational dispatch manifests (CSV / print view).

---

## 7. Automated Testing

```powershell
python -m pytest -v
```

Covers **19 Pytest cases** across `test_api.py`, `test_dijkstra.py`, `test_greedy.py`, `test_knapsack.py`, and `test_validation.py` (including fractional scaling, disconnected graphs, tight deadlines, and validation violations).

---

## License & Attribution

Released under the [MIT License](LICENSE).  
Upstream origin: [`yasheswar/RouteX`](https://github.com/yasheswar/RouteX) · Cleaned and maintained for portfolio showcase by [Rudra Pratap Singh (`rudrasingh-io`)](https://github.com/rudrasingh-io).
