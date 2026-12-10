# Optimal stopping

When should you stop? Two classic optimal stopping problems, solved by backward induction and checked by simulation.

- **Dice game**: roll a fair die up to N times and keep the last value when you stop. Optimal thresholds g(n, N) computed by dynamic programming, compared with a naive strategy and an oracle
- **Optimal parking**: drive along a street where each spot is free with probability p and decide when to take a spot to get as close as possible to your destination

Everything is in [`optimal_stopping.ipynb`](optimal_stopping.ipynb) (written in French).

## Run
```bash
pip install numpy matplotlib jupyter
jupyter notebook optimal_stopping.ipynb
```
