# 🖥️ Weighted SAT Solver (CSP & Backtracking)

A Python desktop application with a **PyQt6** GUI that solves **Weighted Max-SAT** problems in **CNF (Conjunctive Normal Form)** using **Constraint Satisfaction Problem (CSP)** backtracking and classic search heuristics.

## ✨ Features
- **Hard & Soft Clauses:** Satisfies all hard constraints while maximizing the total weight of satisfied soft clauses.
- **CSP Heuristics:** Interactive toggles in the UI to test and compare:
  - 🧩 **MRV** (Minimum Remaining Values)
  - ⚡ **MCV** (Most Constraining Variable)
  - 🎯 **LCV** (Least Constraining Value)
- **PyQt6 GUI:** Load `.txt` CNF test files, preview the formula, choose heuristics, and inspect the maximum weight and execution time.
- **Test Case Generator:** Includes sample CNF test cases and a Python script to generate custom weighted SAT benchmarks.

## 📂 Project Structure
```text
SAT-SOLVER-CSP/
├── README.md
└── SAT-SOLVER-CSP-main/
    ├── src/
    │   ├── main.py              # Application entry point
    │   ├── ui.py                # PyQt6 graphical interface & file parser
    │   ├── csp.py               # Backtracking solver with MRV, MCV, and LCV
    │   └── cnf.py               # CNF representation and weight evaluation
    ├── tests/
    │   ├── t1.txt ... t4.txt    # Sample weighted CNF test cases
    │   └── test_case_generator.py
    ├── requirements.txt         # PyQt6 dependencies
    └── LICENSE
```

## 📝 Input File Format
The first line specifies `<num_vars> <num_hard_clauses> <num_soft_clauses>`, followed by hard clauses and weighted soft clauses (`~` denotes negation):
```text
5 2 1
X1 X2 ~X5
X3 X4 X5
SOFT_CLAUSE ~X1 ~X2 10
```

## 🚀 How to Run
1. Clone the repository and enter the project directory:
   ```bash
   git clone [https://github.com/NAghahasani/SAT-SOLVER-CSP.git](https://github.com/NAghahasani/SAT-SOLVER-CSP.git)
   cd SAT-SOLVER-CSP/SAT-SOLVER-CSP-main
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Launch the application:
   ```bash
   python src/main.py
   ```
