# AI Python Practicals (1–12)

This folder contains **12 separate Python practicals**. Each practical has its own folder, one main `.py` program, and a short README explaining the aim and how to run it.

## Folder structure

```text
AI_Python_Practicals/
├── Practical_01_Python_Environment_and_Agent/
├── Practical_02_BFS_DFS_UCS/
├── Practical_03_AStar_8_Puzzle/
├── Practical_04_Minimax_AlphaBeta_TicTacToe/
├── Practical_05_Rule_Based_Expert_System/
├── Practical_06_CSP_Map_Colouring/
├── Practical_07_Bayesian_Probabilistic_Classifier/
├── Practical_08_Mini_AI_Text_Chatbot/
├── Practical_09_STRIPS_Blocks_World_Planning/
├── Practical_10_Value_Iteration_Grid_World/
├── Practical_11_Logic_Inference/
├── Practical_12_ML_Model_Comparison/
├── requirements.txt
└── README.md
```

## Requirements

- Python 3.10 or newer (Python 3.13 is also suitable with a current scikit-learn release).
- Internet is needed only once if you have to install scikit-learn. After installation, the practical programs use local code/data and do not download datasets.

## Setup (Windows)

Open Command Prompt or the VS Code terminal inside this folder and run:

```bash
py -m venv .venv
.venv\Scripts\activate
py -m pip install --upgrade pip
py -m pip install -r requirements.txt
```

If the `py` command is not available, use `python` in its place.

## Run a practical

Move into the required practical folder and run its Python file. For example:

```bash
cd Practical_01_Python_Environment_and_Agent
python practical_01_agent.py
```

For a practical that uses scikit-learn, install the requirements once from the main folder first. Example:

```bash
cd Practical_07_Bayesian_Probabilistic_Classifier
python practical_07_gaussian_naive_bayes.py
```

## Practical index

| No. | Topic | Main idea |
|---:|---|---|
| 1 | Python environment and reflex agent | Environment check and two-room vacuum agent |
| 2 | BFS, DFS and UCS | Compare paths, costs and expanded nodes |
| 3 | A* and 8-puzzle | Compare misplaced-tile and Manhattan heuristics |
| 4 | Minimax and alpha-beta | Tic-Tac-Toe computer player |
| 5 | Expert system | Rule-based computer troubleshooting |
| 6 | Constraint satisfaction | Australia map colouring with backtracking |
| 7 | Bayesian/probabilistic model | Gaussian Naive Bayes pass prediction |
| 8 | Mini AI application | Campus-help text chatbot and ethics notes |
| 9 | Planning | STRIPS-style Blocks World planning |
| 10 | Sequential decision making | Value iteration in a grid world |
| 11 | Logic and inference | Propositional forward chaining |
| 12 | Machine learning | Compare k-NN, Decision Tree, Naive Bayes and Perceptron |

## Notes

- Practical 1–6 and 9–11 use only the Python standard library.
- Practical 7, 8 and 12 use **scikit-learn**. Their data is built into the Python files or bundled with scikit-learn; no external dataset download is needed.
- The datasets and rule sets are intentionally small so that the logic is easy to understand in a lab session.
- Change the sample graph, puzzle, facts, messages or dataset to experiment with the programs.
- These are educational demonstrations. In particular, the chatbot and student-result prediction are not intended for official decisions.
