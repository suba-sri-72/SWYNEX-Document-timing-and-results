# Timing Assumptions

## Design Type
Combinational Digital Controller

## Clock
No clock signal is used in this design.

## Reset
Reset is active HIGH.
When reset = 1, output is forced to 0.

## Enable
The output is enabled when enable = 1.

## Input Conditions
`input_a` and `input_b` must both be 1 for the output to become 1.

## Timing Assumptions
1. Inputs are assumed to be stable before observing the output.
2. The output changes according to input changes.
3. No clock-based timing is applicable.
4. No physical timing signoff is performed.

## Limitation
This is a functional simulation only.
