# AGENTS.md

## Cursor Cloud specific instructions

This is a pure-Python research codebase for computing election margins in Instant Runoff Voting (IRV). It compares branch-and-bound algorithms (Our, Blom, Magrino) using Gurobi as the ILP solver.

### Dependencies

The only external dependency is `gurobipy`. All other imports are Python standard library. The update script handles `pip install gurobipy`.

### Running the application

The intended entry point is `main.py`, but `run.py` has module-level code (lines 220-223) that executes on import, causing `main.py` to fail with `FileNotFoundError` because it references a relative path `"USIRV"` instead of `"Data/USIRV"`. To run the algorithms, invoke the functions directly:

```python
python3 -c "
from ProcessInput import readInput
from Utils import IRV
from OurMargin import OurMargin
from BlomMargin import BlomMargin
from LRM import LRM

B, C, n, maxBLen = readInput('Data/USIRV/Aspen_2009_Mayor.txt')
pi = IRV(B, C)
cw = pi[n-1]
margin = OurMargin().marginOurs(C, B, cw)
print('Margin:', margin)
"
```

### Gurobi license limitation

The free/restricted Gurobi license limits model size. Datasets with many candidates (e.g. Aspen 2009 City Council with 11 candidates, or SanFran 2007 Mayor with 18) will hit `GurobiError: Model too large for size-limited license`. Datasets with ~5 or fewer candidates work fine with the free license. A full Gurobi license (or academic license) is needed for larger models.

### Data

Election data is in `Data/NSW/` (Australian) and `Data/USIRV/` (US). Files are `.txt` with candidates on line 1, then ballot tuples with counts.

### No automated tests

There is no test suite or linter configured. Correctness is verified by running both algorithms (OurMargin and BlomMargin) on the same dataset and checking that they agree.
