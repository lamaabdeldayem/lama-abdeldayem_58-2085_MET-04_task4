# Task 4: Synthesize the bookings

CSEN1095 Data Engineering · W26

- **Name:** Lama
- **ID:** _your ID_

`task4.ipynb` builds a small data synthesis model from the real bookings in `bookings.csv`. Bookings per day are a Poisson draw with mean `LAMBDA`. Each booking then gets a club (from the real club shares), a total (from that club's real totals) and a status (from the real cancel rate). Every draw comes from `np.random.default_rng(seed)` with `SEED = 42`.

| # | Question | Result |
|---|----------|--------|
| 1 | Learn the model | `LAMBDA` = 4.246/day, `CANCEL_RATE` = 0.097, Music the biggest club at 27.8% |
| 2 | Write the generator | `synthesize(42)` makes 249 bookings; the check passes |
| 3 | What the seed does | Same seed → identical DataFrame; seed 43 → 259 different bookings |
| 4 | Scorecard + daily chart | 8 of 8 facts within tolerance |
| 5 | What the model misses | Real variance ÷ mean = 1.69; 100 Poisson runs centre on 1.00 and none reaches it |

## Run it

```bash
uv venv --python 3.12 --seed          # or: python3.12 -m venv .venv
source .venv/bin/activate             # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Open `task4.ipynb`, select `.venv` as the kernel and run all cells.
