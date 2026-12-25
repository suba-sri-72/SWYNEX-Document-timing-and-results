# SWYNEX-Document-timing-and-results
VLSI Internship Task 04 - Simulation Report, Timing Assumptions and Validation Results
# SWYNEX VLSI Internship – Task 04
## Document Timing and Simulation Results

### 1. Project Overview

This project is part of the SWYNEX VLSI Internship program.

Task 04 focuses on documenting simulation results, timing assumptions, and validation outcomes for a digital controller.

The main objective is to record the observed simulation behavior, compare expected and observed results, and maintain proper project documentation.

### 2. Objective

- Document simulation results.
- Understand signal behavior through waveform analysis.
- Record timing assumptions and limitations.
- Validate normal, unknown, and invalid input conditions.
- Maintain reproducible project documentation.

### 3. Tools Used

| Tool | Purpose |
|---|---|
| Synopsys VCS | Verilog compilation and simulation |
| GTKWave | Waveform visualization |
| GitHub | Version control and project documentation |

### 4. Validation Results

The following test cases were verified using the available simulation console output.

| Test Case | Description | Expected Result | Observed Result | Status |
|---|---|---|---|---|
| T01 | Normal input condition | 1 | 1 | PASS |
| T02 | Unknown input (X propagation) | X | X | PASS |
| T03 | Invalid input value (2) | Rejected | Rejected | PASS |

#### T01 – Normal Input
The design was tested with valid input conditions. The expected output was 1, and the observed output was also 1.

**Result: PASS**

#### T02 – Unknown Input
An unknown logic value (X) was applied to an input. The simulation produced an unknown output (X), matching the expected result for this test condition.

**Result: PASS**

#### T03 – Invalid Input
An invalid input value of 2 was provided. The input validation logic rejected the invalid value.

**Result: PASS**

### 5. Timing Assumptions

- Timing observations are based on simulation waveforms.
- Signal transitions are examined using GTKWave.
- The documented assumptions describe simulation behavior.
- No physical timing signoff is performed as part of this task.

Refer to `report/timing_assumptions.md` for further details.

### 6. Project Structure

```text
SWYNEX-VLSI-Task-04/
│
├── README.md
│
├── report/
│   ├── simulation_report.md
│   └── timing_assumptions.md
│
└── validation/
    ├── README.md
    └── validation-template-completed.csv
```

### 7. Evidence

Simulation waveform and console output were generated during the previous simulation task.

The existing simulation evidence is referenced rather than duplicated in this repository.

### 8. Limitations

- Results are based on simulation-level verification.
- Physical implementation timing is not evaluated.
- No static timing analysis or physical timing signoff is claimed.
- Validation results represent the documented test cases only.

### 9. Conclusion

Task 04 documents the simulation behavior, timing assumptions, and validation results of the digital controller.

All three documented validation cases passed according to the available simulation console output.

This task improves understanding of simulation analysis, result documentation, and validation reporting.

---

**Internship:** SWYNEX VLSI  
**Task:** 04 – Document Timing and Results  
**Domain:** VLSI Design and Verification
