# Course Timetabling: Instructor-Conflict Timetable

**Modeling and Optimization – Group 06**

## Team Members
- Nezar Rahma
- Bouhi Inaam Nour Elyakine

## 1. Project Overview

This project addresses a course timetabling optimization problem.
Fourteen courses must be assigned to six teaching periods while
satisfying hard constraints and minimizing soft-preference penalties.

The problem is modeled as a Constraint Satisfaction Problem (CSP)
and solved using several search and optimization techniques.

## 2. Problem Constraints

### Hard Constraints
- Each course is assigned to exactly one period.
- Conflicting courses cannot share the same period.
- C1 and C13 must be separated by at least one intermediate period.
- C4, C5, and C13 must have different periods.
- Each period can contain at most four courses.
- Restricted domains must be respected.

### Soft Preferences
- C1 prefers period 3.
- C11 prefers period 1 or 5.
- C2 prefers period 2.
- C14 prefers period 2.

The objective is to minimize the total number of violated
soft preferences.

## 3. Implemented Methods

1. CSP Modeling
2. Basic Backtracking
3. Forward Checking
4. Forward Checking + MRV
5. Forward Checking + MRV + Degree + LCV
6. AC-3
7. CP-SAT using OR-Tools
8. Mixed-Integer Linear Programming (MILP) using PuLP and HiGHS
9. Local Search using Simulated Annealing

## 4. Experimental Evaluation

Three instances were tested:

| Instance | Number of Courses |
|----------|------------------:|
| Small    | 8 |
| Medium   | 11 |
| Large    | 14 |

The optimal objective values confirmed by CP-SAT were:

| Instance | Optimal Objective |
|----------|------------------:|
| Small    | 0 |
| Medium   | 0 |
| Large    | 1 |

For the large instance, MILP with HiGHS also confirmed
an optimal objective value of 1.

All reported final solutions satisfy the hard constraints.

## 5. Project Structure

```text
Course-Timetabling-G6/
│
├── README.md
├── notebooks/
│   └── 01_Course_Timetabling_G6.ipynb
│
├── results/
│   ├── comparison_results.csv
│   └── detailed_algorithm_results.json
│
└── report/
    ├── Group06_Course_Timetabling_Report.tex
    └── Group06_Course_Timetabling_Report.pdf
```

## 6. Requirements

The project uses Python and the following main libraries:

- NumPy
- Pandas
- Matplotlib
- NetworkX
- OR-Tools
- PuLP
- HiGHS

## 7. How to Run

1. Open the notebook in Google Colab.
2. Mount Google Drive if the project files are stored there.
3. Install any missing dependencies.
4. Run the notebook cells in order.
5. Review the generated solutions and experimental results.

## 8. Results

The experiments show that constraint propagation and
variable-ordering heuristics greatly improve Backtracking.

CP-SAT and MILP efficiently solve the optimization model.
Local Search also reached the optimal objective values
in the reported experimental runs.

Execution times may vary depending on the computing environment.

## 9. Conclusion

This project demonstrates how CSP techniques and mathematical
optimization methods can be applied to course timetabling.

The comparison highlights the importance of choosing suitable
search strategies and optimization solvers according to the
problem size and computational requirements.
