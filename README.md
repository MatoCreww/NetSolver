# NetSolver

Network and facility optimization using Python, Pyomo, HiGHS, and NetworkX.

## About the project

NetSolver is an academic operations research project developed for the Operations Research course at Universidad Tecnológica Metropolitana (UTEM), Chile, in 2026.

It explores how mathematical optimization and graph analysis can support emergency service coverage, facility location, and distribution planning under capacity and operational constraints.

## Optimization problems

1. **Emergency station coverage:** minimize the number of open stations while ensuring that all six municipalities are covered within a specified response time. Analyze reduced response times and station unavailability using Pyomo and undirected graphs.
2. **Capacitated facility location:** select plant locations and sizes, and determine shipment quantities to four demand zones while minimizing installation, production, and distribution costs.
3. **Scenario analysis and LP relaxation:** evaluate a 70% supply diversification constraint, the unavailability of Talagante, and the lower bound obtained by relaxing binary installation decisions.
4. **Minimum-cost flow:** optimize distribution using directed graphs with fixed facilities and compare the results with the full facility location model.

## Key results

### Emergency station coverage

| Scenario | Open stations | Minimum number |
| --- | --- | ---: |
| 20-minute response limit | 2, 4 | 2 |
| 15-minute response limit | 2, 3, 4, 5 | 4 |
| Station 2 unavailable (20 minutes) | 1, 4, 5 | 3 |

### Facility location and distribution

| Scenario | Total cost (thousand monetary units) | Change vs. base |
| --- | ---: | ---: |
| Base model (Pyomo) | 16,100 | — |
| Diversification (Pyomo) | 17,030 | +5.78% |
| Talagante unavailable | 16,300 | +1.24% |
| LP relaxation (lower bound) | 14,858.33 | −7.71% |
| Fixed facilities, no quota (NetworkX) | 16,100 | 0.00% |
| Fixed facilities, 70% quota (NetworkX) | 17,150 | +6.52% |

In the recorded base solution, large plants in Talagante and Los Andes meet the total demand at minimum cost. With a diversification constraint, the full optimization model achieves a lower cost than the fixed-facility network because it can reconsider installation decisions.

## Technologies

- Python
- Pyomo — mathematical optimization models
- HiGHS (`highspy`) — LP and mixed-integer optimization solver
- NetworkX — graph analysis and minimum-cost flow
- Pandas — tabular results
- Matplotlib — visualizations
- Jupyter Notebook / VS Code — interactive execution

## Repository structure

```text
netsolver/
├── .gitignore
├── NetSolver.ipynb
├── Problem_Statement.pdf
├── README.md
└── requirements.txt
```

## Getting started

Open or clone this repository, then run the following commands from its root directory. On Windows, use PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Open `NetSolver.ipynb` in VS Code with the Python and Jupyter extensions installed. Select the `.venv` Python kernel and choose **Run All**. The notebook includes all input data; no external datasets are required.

The notebook is written in Spanish. The saved execution reports Python 3.14.6; dependencies are not version-pinned.

**Reproducibility note:** the tables show the recorded solver results. Multiple optimal configurations exist for the facility location base case. A solver may select a different configuration with the same objective value, which may affect the fixed-facility analysis. In particular, the alternative optimum with a small plant in Los Andes cannot meet the 70% quota with the base facilities fixed. The recorded results use large plants in Talagante and Los Andes.

## Academic context and attribution

Developed by (Matias Garrido) for the Operations Research course at Universidad Tecnológica Metropolitana, Chile.

The original assignment, *Cobertura y localización capacitada: Modelación con Pyomo y análisis con NetworkX*, was prepared by Dr. Jaime Carrasco-Barra. It is included in Spanish with the instructor's permission: [Original problem statement (PDF)](Problem_Statement.pdf).

## Project status

Completed academic project.
