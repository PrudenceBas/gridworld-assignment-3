# 🚀 Gridworld Reinforcement Learning – SARSA & Q-Learning

This project implements classic **Reinforcement Learning (RL)** algorithms — **SARSA** and **Q-learning** — on a custom **5x5 Gridworld environment**. It includes:

- An interactive GridWorld with walls, rewards, and terminal states
- On-policy SARSA and off-policy Q-learning algorithms
- Epsilon-greedy exploration
- Visualizations of learned policies and episode rewards

---

## 🔧 How to Run the Project

### ✅ Recommended Setup (VS Code with Python & Jupyter extensions)

### 1. Clone the Repository

```bash
git clone https://github.com/PrudenceBas/gridworld-assignment-3.git
cd gridworld-assignment-3
```

### 2. Create a Virtual Environment (Optional but Recommended)

```bash
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
```

### 3. Install Requirements

```bash
pip install -r requirements.txt
```

### 4. Launch the Notebook

```bash
jupyter notebook
```

Then open the notebook file:

```
Gridworld_Assignment_3.ipynb
```

Make sure the Python interpreter is set to your virtual environment (`.venv`).

---

## ▶️ Running the Simulation

- The notebook is structured to walk you through:
  - Environment setup
  - SARSA and Q-learning implementations
  - Training for multiple episodes
  - Plotting rewards per episode
  - Visualizing the learned policies

Run the notebook **cell by cell** using the ▶️ button or use **"Run All"** from the Jupyter interface.

---

## 📊 Output

The notebook produces:

- A **line plot** showing the total rewards per episode for SARSA vs. Q-learning
- **Policy visualizations** (arrow grid) for each method
- A brief **report/summary** of the learning behavior

---

## 📦 Requirements

Installed via `requirements.txt`:

```
numpy==1.26.4
matplotlib==3.8.4
seaborn==0.13.2
jupyter==1.0.0
```

---

## 📁 Files

- `Gridworld_Assignment_3.ipynb`: Main notebook with code, plots, and explanations
- `requirements.txt`: Python package dependencies

---

## 📌 Notes

- The SARSA algorithm is **on-policy**, learning from the actions it actually takes.
- Q-learning is **off-policy**, learning from the best action possible regardless of current behavior.
- This project demonstrates how exploration strategies and learning methods affect long-term performance.

---

## 🙋 Need Help?

- Ensure Jupyter is properly installed (`pip install notebook`)
- If you're using VS Code, make sure the **Jupyter extension** is enabled.
- Restart the kernel if plots don’t display.
- Use `Run All` for a full walkthrough.

---

## 🔗 Online Repository

[📂 View on GitHub](https://github.com/PrudenceBas/gridworld-assignment-3.git)

---
