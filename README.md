# 👩‍💼 Employee Performance Analyzer

A Python project that analyzes monthly employee performance scores for an IT company. It stores scores, finds the second-lowest score, lists above-average performers, detects duplicate records, ranks employees with **Bubble Sort**, searches with **Linear Search**, finds the longest names, and saves a report to a file, all without built-in sorting functions.

> Developed and executed in a notebook environment.

---

## 📌 Project Scenario

An IT company wants to analyze employee performance based on monthly scores and generate clear, rankable, shareable reports.

## 🎯 Objectives

| # | Task | Output (sample data) |
|---|------|----------------------|
| 1 | Store employee names and performance scores | 5 employees stored in a dictionary |
| 2 | Find the second-lowest score (no built-in sorting) | `80` |
| 3 | Find employees scoring above the average | Arun, Priya, Meena |
| 4 | Identify duplicate employee records | `Arun:85`, `Priya:92` |
| 5 | Rank employees using Bubble Sort | Meena (95) → Kumar (70) |
| 6 | Search for an employee using Linear Search | `Arun` → Found (85) |
| 7 | Find the employee with the longest name | Priya, Kumar, Meena |
| 8 | Save performance reports to a file | `performance_reports.txt` |

---

## 📊 Visual Analysis

**Sample data**

| Employee | Score |
|----------|-------|
| Arun | 85 |
| Priya | 92 |
| Kumar | 70 |
| Meena | 95 |
| Ravi | 80 |

**Total score: 422 · Average score: 84.4**

### 🏆 Performance Ranking (Bubble Sort Result)

```mermaid
%%{init: {"theme": "base", "themeVariables": {"xyChart": {"plotColorPalette": "#7C3AED"}}}}%%
xychart-beta horizontal
    title "Employee Ranking by Score (High to Low)"
    x-axis ["Meena", "Priya", "Arun", "Ravi", "Kumar"]
    y-axis "Score" 0 --> 100
    bar [95, 92, 85, 80, 70]
```

### 📈 Scores vs Batch Average

Orange line = employee scores, pink line = the 84.4 average.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"xyChart": {"plotColorPalette": "#F59E0B, #EC4899"}}}}%%
xychart-beta
    title "Employee Scores vs Average (84.4)"
    x-axis ["Arun", "Priya", "Kumar", "Meena", "Ravi"]
    y-axis "Score" 60 --> 100
    line [85, 92, 70, 95, 80]
    line [84.4, 84.4, 84.4, 84.4, 84.4]
```

### 🥧 Share of Total Score

```mermaid
%%{init: {"theme": "base", "themeVariables": {"pie1": "#7C3AED", "pie2": "#EC4899", "pie3": "#F59E0B", "pie4": "#10B981", "pie5": "#06B6D4", "pieTitleTextColor": "#7C3AED", "pieSectionTextColor": "#ffffff"}}}%%
pie showData
    title Contribution to Total Score (422)
    "Meena" : 95
    "Priya" : 92
    "Arun" : 85
    "Ravi" : 80
    "Kumar" : 70
```

### ✅ Above vs Below Average

```mermaid
flowchart LR
    A([5 Employees<br/>Average = 84.4]):::root --> B{Score > 84.4?}:::decision
    B -- Yes --> C[Meena 95]:::above
    B -- Yes --> D[Priya 92]:::above
    B -- Yes --> E[Arun 85]:::above
    B -- No --> F[Ravi 80]:::below
    B -- No --> G[Kumar 70]:::below

    classDef root fill:#7C3AED,stroke:#5B21B6,color:#fff
    classDef decision fill:#F59E0B,stroke:#B45309,color:#000
    classDef above fill:#10B981,stroke:#047857,color:#fff
    classDef below fill:#EF4444,stroke:#B91C1C,color:#fff
```

> Meena, Priya, and Arun scored above the 84.4 average. Ravi and Kumar fell below it.

---

## 🧠 Implementation Overview

| Task | Data Structure / Algorithm | Approach |
|------|----------------------------|----------|
| **1. Store scores** | Dictionary | Combine parallel name and score lists into `employees` |
| **2. Second lowest** | Linear scan | Track `small` and `second` in a single pass |
| **3. Above average** | Loop + average | Sum all scores, divide by count, print scores above it |
| **4. Duplicates** | List of tuples | Check each `(name, score)` against a `unique` list |
| **5. Ranking** | Bubble Sort | Descending sort on `employees.items()` |
| **6. Search** | Linear Search | Scan sequentially with a `found` flag |
| **7. Longest name** | Generator + `join` | Filter by name length, join into a string |
| **8. Save report** | File handling | Write a formatted report, then read it back |

### Example: Bubble Sort ranking

```python
emp_list = list(employees.items())
size = len(emp_list)

for i in range(size):
    for j in range(size - i - 1):
        if emp_list[j][1] < emp_list[j + 1][1]:
            emp_list[j], emp_list[j + 1] = emp_list[j + 1], emp_list[j]

print("Employee Rank")
for i in range(size):
    print(f"{i+1}.{emp_list[i][0]} : {emp_list[i][1]}")
```

---

## 🛠️ Tech Stack

- **Language:** Python 3
- **Concepts used:** dictionaries, lists, tuples, Bubble Sort, Linear Search, file handling, f-strings, generators

## ▶️ How to Run

1. Open the notebook in Jupyter, Databricks, or any Python environment.
2. Run the cells in order.
3. For Task 6, enter an employee name (for example `Arun`) when prompted.
4. Open `performance_reports.txt` to view the saved report.

**Sample `performance_reports.txt`**
```
--Employee Performance Report--
Name:Arun | Performance Score:85
Name:Priya | Performance Score:92
Name:Kumar | Performance Score:70
Name:Meena | Performance Score:95
Name:Ravi | Performance Score:80
```

---

## 🔧 Known Improvements / Future Work

- **Task 7:** replace the hardcoded `len(name) >= 5` with `max_len = max(len(n) for n in employees)` so it works for any names.
- **Task 3:** calculate `avg = total / len(score)` once, after the loop, instead of on every iteration.
- **Task 2:** initialize `small` and `second` to `float('inf')` so it works even when the first score is the lowest.
- **Task 4:** use a `set` for seen records instead of a list, reducing lookup from O(n) to O(1).

## 📚 What I Learned

- Combining dictionaries, lists, and tuples to model real data
- Implementing Bubble Sort and Linear Search from scratch
- Finding second-lowest and above-average values with single-pass logic
- Persisting reports with Python file handling

---

## 👤 Author

**Jeshu Denzil Deve**
GitHub: [@jeshu2003](https://github.com/jeshu2003)
