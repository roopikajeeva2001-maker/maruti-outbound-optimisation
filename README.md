# Moving Maruti Suzuki's cars from factories to states at lowest cost

Cars are built at 4 plants in Gujarat and Haryana but sold across India. This project works out which plant should supply which state, and whether to send cars by road or rail.

**Individual project, Quantitative Methods II, IIM Jammu.**

## Result
| Network | Yearly freight cost in the model |
|---|---|
| Road only | Rs 742.6 crore |
| Road and rail | Rs 645.2 crore |

Quick rules of thumb (heuristics) came within 0.9% to 3% of the exact answer on the road and rail network.

## Files
- `maruti_solver_model.xlsx`: the linear programming model in Excel Solver, with sensitivity reports
- `maruti_heuristics.ipynb`: the same model in Python, plus the heuristics

## Limits
This is a student model built from public figures and assumed cost rates. It is not Maruti Suzuki data or advice, and the project is not linked to the company.
