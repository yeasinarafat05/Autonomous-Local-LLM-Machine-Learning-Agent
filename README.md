# Autonomous-Local-LLM-Machine-Learning-Agent
# Autonomous Local LLM Machine Learning Agent

**Course:** CSE 445  
**Assignment:** Assignment 3  
**Student Name:** Yeasin Arafat

## 1. Project Overview

This project implements an Autonomous Local LLM Machine Learning Agent that uses a locally running Large Language Model (LLM) to perform machine learning tasks.

The agent follows the ReAct (Reasoning and Acting) approach. It analyzes user queries, selects appropriate machine learning tools, executes actions, and generates responses based on the available observations.

The project also includes a Q-Learning implementation for a simple Grid World environment.

## 2. Objectives

- Build an autonomous agent using a local LLM.
- Implement the ReAct reasoning and acting framework.
- Integrate machine learning tools.
- Perform classification and model evaluation.
- Apply hyperparameter tuning and feature reduction.
- Implement a basic Q-Learning algorithm.

## 3. Technologies Used

- **Programming Language:** Python
- **LLM Runtime:** Ollama
- **LLM Model:** Llama 3.2 (3B)
- **Machine Learning:** Scikit-learn
- **Deep Learning:** PyTorch
- **Data Processing:** NumPy, Pandas
- **Agent Architecture:** ReAct
- **Reinforcement Learning:** Q-Learning

## 4. Project Structure

```text
Autonomous-Local-LLM-Machine-Learning-Agent/
│
├── src/
│   ├── react_agent.py
│   ├── ml_tools.py
│   ├── benchmark_runner.py
│   ├── qlearning.py
│   └── requirements.txt
│
├── logs/
│   ├── log1.txt
│   └── benchmark_log.txt
│
├── report/
│   └── CSE445_Assignment3_Report.pdf
│
├── README.md
└── .gitignore
```

## 5. Main Components

### ReAct Agent
The agent uses a Reasoning and Acting loop to understand tasks, select tools, execute actions, and generate responses.

### Machine Learning Tools
The project includes:
- Iris, Wine, and Breast Cancer datasets.
- Decision Tree.
- Logistic Regression.
- Random Forest.
- Support Vector Classifier (SVC).
- Cross-validation.
- Hyperparameter tuning.
- PCA and Sequential Feature Selection.
- PyTorch-based MLP classifier.

### Benchmark Runner
The benchmark runner executes predefined machine learning tasks and records the agent's responses.

### Q-Learning
A simple 2×2 Grid World environment demonstrates reinforcement learning using a Q-table.

## 6. Installation and Setup

### Step 1: Install Python

Install Python 3.10 or later.

### Step 2: Install Ollama

Download Ollama from:

https://ollama.com/

### Step 3: Download the LLM Model

```bash
ollama pull llama3.2:3b
```

### Step 4: Start Ollama

```bash
ollama serve
```

Keep the Ollama server running.

### Step 5: Install Project Dependencies

Open another terminal:

```bash
cd src
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## 7. How to Run

Run the ReAct agent:

```bash
python react_agent.py
```

Run the benchmark tasks:

```bash
python benchmark_runner.py
```

Run the Q-Learning implementation:

```bash
python qlearning.py
```

## 8. Execution Logs

Execution logs are available in the `logs/` directory.

- `log1.txt`: ReAct agent execution.
- `benchmark_log.txt`: Benchmark task execution.

These logs provide examples of the agent's execution and responses.

## 9. Limitations

- The agent depends on the availability of the local Ollama server.
- Model responses may sometimes be inconsistent.
- Not every benchmark task has a verified successful execution.
- Benchmark results should be validated against actual tool outputs before being treated as measured results.

10. Conclusion

This project demonstrates how a locally hosted LLM can interact with machine learning tools through an autonomous ReAct architecture. It combines LLM-based reasoning, traditional machine learning, deep learning, and reinforcement learning in a single experimental project.
