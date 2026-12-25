# Task 04 – Simulation Report
## Document Timing and Results

### 1. Project overview
This report documents functional simulation evidence for the fictional digital-controller practice exercise. The supplied practice data contains 16 synthetic records with the fields `case_id`, `reset`, `enable`, `input_a`, `input_b`, and `expected_output`.

### 2. Design and logic basis
The supplied practice data has one record with an expected output of 1: T08 (`reset=0`, `enable=1`, `input_a=1`, `input_b=1`). The remaining records have an expected output of 0.

The following combinational expression is inferred from that pattern:

`y = (~reset) & enable & input_a & input_b`

This is an inference from the supplied practice data, not a separately supplied design specification.

### 3. Simulation environment and evidence
- Simulator shown in console evidence: Synopsys VCS, compiler/runtime version 0-2018.09.
- Waveform viewer shown: GTKWave.
- The console screenshot reports simulation finish time 20.
- The waveform screenshot displays `reset`, `enable`, `input_a`, `input_b`, and `y` over a displayed range from 0 to 20 seconds.

Evidence files:
- `validation_output.webp` – VCS console output.
- `waveform.webp` – GTKWave waveform view.

### 4. Timing assumptions
- The design is treated as combinational; no clock signal is shown in the supplied waveform.
- Reset is assumed active-high based on the inferred expression.
- Inputs are assumed to be stable before the output is evaluated.
- The output is expected to respond to changes in the input conditions.
- No clock period, setup time, hold time, propagation-delay measurement, or physical timing signoff is claimed.

### 5. Validation results

| Test | Expected | Observed | Status | Evidence / note |
|---|---|---|---|---|
| T01 – Normal input | 1 | 1 | PASS (console-reported) | VCS console screenshot shows `T01:Expected=1 Observed=1` and `T01:PASS`. |
| T02 – Unknown input / X propagation | X | X | PASS (console-reported) | VCS console screenshot shows `T02:Expected=x Observed=x`. The test checks that an unknown (`X`) input condition propagates to an unknown output. |
| T03 – Constraint violation | Invalid input rejected | Invalid value 2 rejected | PASS (console-reported) | VCS console screenshot states `Invalid input value 2 - rejected by input validation` and `T03:PASS-Invalid input rejected`. |

Statuses above are based on the supplied console screenshot. No additional simulation has been run for this report.

### 6. Limitations
- The waveform screenshot is a visual record; it does not provide measured propagation delays or physical timing signoff.
- T02 is treated as an unknown-input (X-propagation) test, as clarified for this design. In four-state simulation, an unknown input can produce an unknown output when the other logic conditions do not mask it.
- The console screenshot contains test output but does not show a separate detailed expected/observed record for every one of the 16 practice-data rows.
- The inferred logic should be confirmed against the intended design specification if one is provided.

### 7. Conclusion
The available console evidence supports the normal case (T01), unknown-input/X-propagation case (T02), and invalid-value rejection case (T03). The waveform screenshot documents the displayed signal activity. T02 is recorded as an X-propagation test, not as a numeric constraint-violation test.
