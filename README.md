<div align="center">
<img src="assets/banner.svg" width="100%" alt="AI LAB 02"/>
</div>

---

<div align="center"><sub>— TABLE OF CONTENTS —</sub></div>

&nbsp;[Overview](#overview) &nbsp;·&nbsp; [What Was Built](#what-was-built) &nbsp;·&nbsp; [Setup](#setup) &nbsp;·&nbsp; [How to Run](#how-to-run)

---

## Overview

**Lab 02** introduces the core scientific Python stack used throughout the AI course. The notebook implements lambda functions, Pandas-based data cleaning, NumPy array operations, and Matplotlib visualisation — five tasks that form the data manipulation foundation for later ML labs.

---

## What Was Built

**Task 1 — Higher-Order Lambda Factory**
`apply_operation(op)` takes a string (`"square"`, `"cube"`, `"absolute"`) and returns the matching lambda. Tests verify correct output for positive and negative inputs.

**Task 2 — Student Score Data Pipeline (Pandas)**
Loads `students_scores_data.csv`. Drops rows where all three subject scores are missing. Replaces negative scores with zero. Fills remaining NaNs with column means. Computes `Average_Score` column. Adds `Pass_Status` column (pass if avg ≥ 75), encodes it (0/1), and prints pass count and percentage.

**Task 3 — NumPy 4×4 Array Operations**
Generates two random 4×4 integer arrays. Computes element-wise addition, subtraction, and multiplication. Calculates row-wise sums for both arrays.

**Task 4 — 6×6 Score Matrix Statistics**
Creates a seeded 6×6 random score matrix. Computes row-wise mean, median, and std dev; column-wise mean, max, and min — all using NumPy axis operations.

**Task 5 — Study Hours vs Exam Score Scatter Plot**
Generates 10 data points correlating study hours with exam scores. Plots a scatter chart with marker size proportional to study hours. Overlays a linear regression line using `numpy.polyfit`.

---

## Setup

```bash
pip install jupyter numpy pandas matplotlib
```

---

## How to Run

```bash
jupyter notebook i230062_A_LAB02.ipynb
```

Task 2 requires `students_scores_data.csv` in the same directory as the notebook. All other tasks generate their own data.

---

<div align="center">

| | Name | Roll No. |
|--|------|----------|
| `>` | **Ruhan Kamran** | 23i-0062 |

**CS3105 — Artificial Intelligence · Spring 2026 · FAST NUCES Islamabad**

</div>

---

<div align="center"><sub>github.com/ruhank-dev</sub></div>
