# Adversarial Search Algorithms

## Overview
This project implements and compares different adversarial search algorithms for playing Tic-Tac-Toe. It demonstrates how artificial intelligence can make strategic decisions in competitive, two-player, zero-sum games.

The project includes Minimax, Alpha-Beta Pruning, Heuristic Alpha-Beta Search, and Monte Carlo Tree Search (MCTS).

## Objectives
- Implement adversarial search algorithms for Tic-Tac-Toe.
- Understand optimal decision-making in two-player games.
- Optimize search using Alpha-Beta Pruning.
- Apply heuristic evaluation for depth-limited search.
- Explore Monte Carlo Tree Search for approximate decision-making.
- Compare algorithm performance using execution time and search statistics.
- Validate correctness using test cases.

## Algorithms Implemented

### 1. Minimax
- Performs exhaustive depth-first search.
- Maximizes the score for player X and minimizes it for player O.
- Evaluates terminal states to determine wins, losses, and draws.

### 2. Alpha-Beta Pruning
- Enhances Minimax by eliminating branches that cannot affect the final decision.
- Uses alpha and beta values to prune unnecessary search paths.
- Reduces the number of explored nodes while preserving optimal decisions.

### 3. Heuristic Alpha-Beta Search
- Uses a heuristic evaluation function to estimate board positions.
- Assigns higher scores to favorable winning opportunities.
- Applies depth-limited Alpha-Beta Search for faster decision-making.

### 4. Monte Carlo Tree Search (MCTS)
- Uses tree-based exploration and random simulations.
- Implements Selection, Expansion, Simulation, and Backpropagation.
- Uses the Upper Confidence Bound for Trees (UCT) to balance exploration and exploitation.
- Selects moves based on simulation statistics.

## Technologies Used
- Python
- Math
- Random
- Time
- Dataclasses
- Matplotlib
- Google Colab

## Game Environment
The game uses a 3 × 3 Tic-Tac-Toe board.

- Player X maximizes the score.
- Player O minimizes the score.
- Winning states receive a positive or negative score.
- Draw states receive a score of zero.
- Legal moves are generated from empty board positions.

## Performance Evaluation
The algorithms are evaluated using:

- Search tree nodes explored
- Execution time in milliseconds
- Alpha-Beta pruning cutoffs
- MCTS simulation iterations
- Rollout moves
- Selected moves and evaluation scores

Performance comparison graphs are generated for search nodes and execution time.

## Testing and Validation
The project includes test cases for:

- Immediate winning moves
- Blocking opponent winning moves
- Empty board
- Forced draw
- Terminal win states
- Terminal draw states
- Legal move validation
- Algorithm correctness
- Minimax and Alpha-Beta score consistency

The implementation checks that Alpha-Beta Search produces the same scores as Minimax while exploring no more recursive nodes.

## How to Run

### Google Colab
1. Open the notebook in Google Colab.
2. Run all cells sequentially.
3. Observe the algorithm outputs and selected moves.
4. Review correctness tests and performance comparison graphs.

### Local Python Environment
Install Matplotlib:

```bash
pip install matplotlib
```

Run the Python script:

```bash
python adversarial_search.py
```

## Conclusion
This project demonstrates the application of adversarial search techniques in game-playing AI. It compares exhaustive search, pruning-based optimization, heuristic evaluation, and simulation-based search to understand their effectiveness in strategic decision-making.

---

**Domain:** Artificial Intelligence  
**Assignment:** Adversarial Search  
**Game:** Tic-Tac-Toe  
**Language:** Python
