
# SWYNEX VLSI Internship - Task 1
## Digital Controller (Simulated)

### Objective
Specify the logic of a simulated digital controller.

### Tools
- Python
- Jupyter Notebook
- Pandas

### Logic
Y = NOT(reset) AND enable AND input_a AND input_b

### Assumptions
- Active-high reset.
- Rising-edge-triggered clock (assumed).
- Binary inputs: 0 and 1.
- Reset forces output to 0.

### Validation
- Original dataset: 16/16 matched.
- Normal input: PASS.
- Missing input: PASS.
- Invalid binary input: PASS.

### Limitations
Clock timing was assumed, not simulated.
This project uses fictional practice data.

### Deliverables
- truth-table.csv
- validation-results.csv
- clock-reset-assumptions.txt
