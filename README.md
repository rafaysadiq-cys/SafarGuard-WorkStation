# SafarGuard WorkStation

> **Offline Portable Workstation for AI-Powered Accident Risk Prediction & Safe Route Navigation**  
> Developed for **CS344L: Artificial Intelligence Lab** (Fall 2026), **Department of Cyber Security**, **Air University Multan Campus**.

---

## 👥 Academic & Research Information

- **Course:** CS344L — Artificial Intelligence Lab (Fall 2026)
- **Department:** Department of Cyber Security
- **Institution:** Air University Multan Campus (AUMC), Chak 5-Faiz, Bahawalpur Road, Multan
- **Authors:**
  - **Maryam Ahmad** (Roll No. 243626)
  - **Abdul Rafay Sadiq** (Roll No. 243705)
- **Project Supervisor:** **Mr. Muhammad Asadullah**
- **Full Source Code Repository:** [github.com/rafaysadiq-cys/SafarGuard](https://github.com/rafaysadiq-cys/SafarGuard)

---

## ⚡ What is SafarGuard WorkStation?

**SafarGuard WorkStation** is the standalone, zero-dependency release of the SafarGuard AI system. It bundles the full Python runtime, machine learning pipelines, graph search algorithms, embedded Matplotlib GIS engine, and transit dataset into a single portable Windows executable (`SafarGuard.exe`).

No installation of Python, pip packages, C++ compilers, or external GIS libraries is required.

---

## 🚀 Key Features

1. **Interactive Cartographic Map Canvas (`MapCanvasView`):**
   - **Click-to-Pick Navigation:** Left-click any Multan landmark to set **Start**, right-click to set **Destination**.
   - **Landmark Inspection Hover Tooltips:** Real-time floating info cards displaying junction identity, corridor connections, and current predicted risk status.
   - **Instant Region Zoom Toolbar:** Quick-jump between `🗺️ Full City`, `🏙️ Urban Core`, `🛣️ Bahawalpur Hwy`, and `↺ Reset View`.
   - **Continuous 2D Traffic Density Heatmap:** Trained dynamically on 1,608 accident records using 2D Gaussian Kernel Density Estimation (KDE) with severity weighting.

2. **Turn-by-Turn Transit Timeline & Travel Estimator:**
   - **Travel Time & Speed:** Dynamically estimates travel time across rush hour time windows.
   - **Fuel & PKR Cost Estimator:** Real-time fuel consumption (14.5 km/L) and cost calculation based on current petrol rates (~278 PKR/L).
   - **Step-by-Step Road Sequence:** Vertical visual transit cards showing speed limits, road types, and color-coded risk tags (Safe, Caution, Danger).

3. **Multi-Model Machine Learning Risk Engine:**
   - **Decision Tree Classifier (Primary White-Box Model, 62.5% Accuracy):** Transparent if-then decision rules for traffic engineering and student safety.
   - **Multinomial Logistic Regression (Linear Statistical Baseline, 64.1% Accuracy):** Evaluates log-odds of accident hazard factors.
   - **Random Forest Classifier (Ensemble Baseline, 67.2% Accuracy):** 50-tree ensemble validating non-linear classification ceilings.
   - **5-Fold Stratified Cross-Validation:** Confirms zero data leakage across the 1,608 accident dataset.

4. **Custom Heuristic Search ($A^*$ vs Blind Dijkstra Baseline):**
   - **Multi-Objective Cost Function:**  
     $$\text{Cost}(e) = \text{Length}(e) \times (1 + \lambda \times \text{Risk}(e))$$
   - **Admissible Straight-Line Haversine Heuristic:** Guarantees mathematical path optimality ($h(n) \le h^*(n)$).
   - **A\* vs Dijkstra Efficiency Race Panel:** Demonstrates a **~58% search space reduction** and **2.1x speedup** over blind Dijkstra search on identical inputs.

5. **Interactive 'What-If' Road Safety Simulator:**
   - Experiment with hypothetical road conditions (surface condition, speed limit, lanes, street lighting, median cuts, time of day) and observe real-time predictions and class probabilities from all 3 models simultaneously.

6. **Official Viva & Technical Briefing Generator:**
   - In-app technical summary generator exporting complete project defense briefs and exam answers to `reports/SafarGuard_AI_Viva_Summary.txt`.

---

## 💻 System Requirements

| Specification | Minimum Requirement | Recommended |
| :--- | :--- | :--- |
| **Operating System** | Windows 10 (64-bit) | Windows 11 (64-bit) |
| **Processor** | Intel Core i3 / AMD Ryzen 3 | Intel Core i5 / AMD Ryzen 5 or higher |
| **Memory (RAM)** | 4 GB | 8 GB or higher |
| **Storage** | 200 MB free disk space | SSD storage |
| **Display Resolution** | 1280 x 720 | 1920 x 1080 (High-DPI supported) |
| **Dependencies** | None (Fully standalone) | None |

---

## 📦 How to Run

1. Clone or download `SafarGuard.exe` from this repository:
   ```bash
   git clone https://github.com/rafaysadiq-cys/SafarGuard-WorkStation.git
   cd SafarGuard-WorkStation
   ```
2. Double-click **`SafarGuard.exe`**.
3. The SafarGuard AI desktop dashboard will launch immediately.
4. Select your trip endpoints (or click directly on the map) and click **Find Safe Route**.

---

## 🏛️ Network Corridor Focus

Special transit optimization is applied to the **Air University Multan Campus (AUMC)** corridor:
- **Location:** Chak 5-Faiz, Bahawalpur Road Corridor (`N41`)
- **Corridor Hazards:** High nighttime freight traffic, unilluminated highway stretches, and unplanned median U-turns.
- **Safety Intervention:** When commuting to or from AUMC, SafarGuard AI routes commuters via the well-lit **Southern Bypass Link** (`N42`) whenever risk penalties exceed safe thresholds, avoiding dangerous high-collision zones.

---

## 📜 License & Academic Attribution

This project is submitted in partial fulfillment of the requirements for **CS344L: Artificial Intelligence Lab** (Fall 2026) at **Air University Multan Campus**. All rights reserved by the authors and the Department of Cyber Security.
