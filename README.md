# Modeling reinforcement learning and risk behavior in cognitive tasks based on Barakchian et al. (2022) and Suzuki et al. (2016)

It covers modeling and analysis for two studies:

* **Barakchian et al. (2022)** — contextual effects and *Opposing Learning* in partial vs. complete feedback RL. 
* **Suzuki et al. (2016)** — contagion of risk-preference via observation; neural encoding of risk. 

The assignment brief defines the required problems, data, and submission format. 

---

## Repository Contents

```
Barakchian.ipynb      # Modeling & analyses for Barakchian et al.
Suzuki.ipynb          # Modeling & analyses for Suzuki et al.
Barakchian/data and Barakchian/data       # Provided dataset (used by the notebooks)
assignment.pdf
Barakchian/Implicit-Counterfactual-Effect-in-Partial-Feedback-Reinforcement-Learning-Behavioral-and-Modeling-Approach.pdf
Suzuki/Behavioral-contagion-during-learning-about-another-agent’s-risk-preferences-acts-on-the-neural.pdf
README.md
```

---

## What’s Implemented

* **Problem 1 (Barakchian):** Analysis on two provided datasets, reproducing behavioral metrics and model fits relevant to partial vs. complete feedback learning.  
* **Problem 2 (Modeling):** Utility-based modeling across sessions **1, 3, 5**, including:

  * $U(X) = E(X) + \alpha V(X)$
  * $U(X) = p^{r \rho}$

  Parameter estimation, fits, and session-wise comparisons are included in the notebooks. 


For Suzuki (2016), I model the behavioral **contagion of risk-preference** and summarize links to neural findings (caudate risk signal, dlPFC coupling). 

---

## Setup

Use Python 3.10+:

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS/Linux
source .venv/bin/activate

pip install numpy pandas scipy matplotlib jupyter
```

> If you fit RL models, you may also need: `pip install scikit-learn statsmodels`.

---

## How to Run

Interactive (recommended for grading checks):

```bash
jupyter notebook
# Open and run:
# 1) Barakchian.ipynb
# 2) Suzuki.ipynb
```


Notebooks read **`T.csv`** from the repo root (adjust paths if moved).


---

## References

* Barakchian Z. et al., 2022 — *Implicit Counterfactual Effect…* Frontiers in Neuroscience. 
* Suzuki S. et al., 2016 — *Behavioral contagion…* PNAS. 
