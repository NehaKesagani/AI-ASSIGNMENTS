# Bayesian Networks – Rain and Wet Grass

## Overview
This project demonstrates the implementation of a Bayesian Network to model probabilistic relationships between weather conditions and wet grass.

It uses a directed acyclic graph (DAG) to represent dependencies between variables and conditional probability tables (CPTs) to perform probabilistic inference.

The project implements exact inference using enumeration and validates the results against the Variable Elimination algorithm provided by pgmpy.

## Objectives
- Construct a Bayesian Network using probabilistic dependencies.
- Represent relationships between weather variables using a DAG.
- Define conditional probability tables for each variable.
- Compute joint probabilities for different states.
- Perform exact probabilistic inference using enumeration.
- Handle evidence and conditional probability queries.
- Visualize the Bayesian Network.
- Validate inference results using pgmpy and Variable Elimination.

## Technologies Used
- Python
- NetworkX
- Matplotlib
- itertools
- math
- pgmpy
- Google Colab

## Bayesian Network Structure

The network contains four binary variables:

- Cloudy
- Rain
- Sprinkler
- WetGrass

### Dependencies

The Bayesian Network represents the following relationships:

- Cloudy influences Rain.
- Cloudy influences Sprinkler.
- Rain influences WetGrass.
- Sprinkler influences WetGrass.

The graph is a Directed Acyclic Graph (DAG).

## Conditional Probability Tables

The model uses conditional probabilities to represent the relationships between variables.

| Variable | Conditional Probability |
|---|---|
| Cloudy | P(Cloudy = True) = 0.5 |
| Rain | P(Rain = True \| Cloudy = False) = 0.2 |
| Rain | P(Rain = True \| Cloudy = True) = 0.8 |
| Sprinkler | P(Sprinkler = True \| Cloudy = False) = 0.5 |
| Sprinkler | P(Sprinkler = True \| Cloudy = True) = 0.1 |
| WetGrass | Depends on Rain and Sprinkler |

WetGrass probabilities:

- Neither Rain nor Sprinkler: 0.00
- Rain only: 0.90
- Sprinkler only: 0.90
- Both Rain and Sprinkler: 0.99

## Implementation

### 1. Network Construction
Creates a directed graph using NetworkX and verifies that the network is acyclic.

### 2. Conditional Probability Tables
Defines CPTs for all variables and their dependencies.

### 3. Joint Probability Calculation
Computes the joint probability of a complete variable assignment using the Bayesian Network factorization.

### 4. Exact Inference Using Enumeration
Enumerates all possible variable states, applies evidence, and calculates normalized probabilities for the queried variable.

### 5. Probabilistic Query Examples
Evaluates queries such as:

- Probability of Rain without evidence.
- Probability of WetGrass given Rain.
- Probability of Rain given WetGrass.
- Probability of Rain given WetGrass and Sprinkler.
- Probability of Rain given Cloudy.

### 6. pgmpy Validation
Constructs the same Bayesian Network using pgmpy and compares inference results with the custom enumeration implementation using Variable Elimination.

## Testing and Validation
The project includes correctness tests to verify:

- Joint probability distribution sums to 1.
- Prior probability of Rain.
- Conditional probability of Rain given Cloudy.
- WetGrass probability when neither Rain nor Sprinkler occurs.
- WetGrass probability when both Rain and Sprinkler occur.
- Inference consistency when evidence changes.

The implementation also verifies that the Bayesian Network structure and pgmpy model are valid.

## How to Run

### Google Colab
1. Open the notebook in Google Colab.
2. Run all cells sequentially.
3. Observe the Bayesian Network visualization.
4. Review the CPTs and probability inference results.
5. Run the correctness tests and pgmpy cross-validation.

### Local Python Environment
Install the required packages:

```bash
pip install networkx matplotlib pgmpy
```

Run the Python script:

```bash
python bayesian_networks.py
```

## Conclusion
This project demonstrates probabilistic reasoning using Bayesian Networks. It combines graphical modeling, conditional probability tables, joint probability computation, exact inference, and cross-validation with pgmpy to analyze uncertainty and dependencies in a weather-based example.

---

**Domain:** Artificial Intelligence  
**Assignment:** Bayesian Networks  
**Model:** Rain and Wet Grass  
**Language:** Python
