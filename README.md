# 🧩 Sudoku Solver

## 📌 SkillCraft Technology Internship - Task 03

This project is a Python-based Sudoku Solver that automatically solves an incomplete Sudoku puzzle using the Backtracking Algorithm.

## 🚀 Features

- Solves standard 9x9 Sudoku puzzles
- Uses Backtracking Algorithm
- Validates rows, columns, and 3x3 grids
- Displays original puzzle and solved puzzle
- Efficient recursive solution

## 🛠️ Technologies Used

- Python 3
- Visual Studio Code
- Git & GitHub

## 📂 Project Structure

```
Sudoku-Solver/
│
├── sudoku_solver.py
└── README.md
```

## ▶️ How to Run

1. Clone the repository

```bash
git clone https://github.com/yourusername/Sudoku-Solver.git
```

2. Navigate to the project directory

```bash
cd Sudoku-Solver
```

3. Run the program

```bash
python sudoku_solver.py
```

## 📋 Sample Output

```text
Sudoku Puzzle:
5 3 0 0 7 0 0 0 0
6 0 0 1 9 5 0 0 0
0 9 8 0 0 0 0 6 0
...

Solved Sudoku:
5 3 4 6 7 8 9 1 2
6 7 2 1 9 5 3 4 8
1 9 8 3 4 2 5 6 7
...
```

## 🧠 Algorithm Used

### Backtracking

1. Find an empty cell.
2. Try numbers from 1 to 9.
3. Check whether the number is valid.
4. If valid, place it.
5. Recursively solve the remaining puzzle.
6. If no solution is possible, backtrack and try another number.

## 🎯 Learning Outcomes

- Recursion
- Backtracking Algorithms
- Problem Solving
- Data Structures
- Python Programming



## 📜 License

This project is created for educational and internship purposes.
