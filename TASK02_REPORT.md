# Task 02 Report — Write Verilog

## 1. Project context
This is a simulated digital-controller practice project. The supplied task brief describes a fictional practice case, not a real client engagement. Only the supplied synthetic practice data is used.

## 2. Design objective
Implement a small synthesizable logic module using the supplied fields:
`reset`, `enable`, `input_a`, and `input_b`, with output `Y`.

## 3. Logic specification
The implemented Boolean expression is:

`Y = (~reset) & enable & input_a & input_b`

Decision:
- `reset=1` forces `Y=0`.
- `enable=0` forces `Y=0`.
- `Y=1` only when `reset=0`, `enable=1`, `input_a=1`, and `input_b=1`.
- All signals are single-bit values.

## 4. Input data and assumptions
- `practice-data.csv` is retained unchanged as the supplied 16-record input.
- `data-dictionary.csv` is retained unchanged.
- `case_id` is treated as a text identifier.
- Missing or non-binary values are not present in the supplied CSV.
- For simulation-only negative tests, `X` represents an unknown/missing signal and `Z` represents a high-impedance/out-of-domain condition. These values are not physical binary input levels.

## 5. Implementation
`digital_controller.v` contains a combinational continuous assignment. It uses synthesizable Verilog constructs and has no clocked state.

## 6. Validation
- The supplied 16 practice records were checked against the Boolean expression; all 16 expected outputs agree with the equation.
- `V01`: normal input based on supplied row T08; expected `1`, reference-model observed `1`.
- `V02`: `input_a=X` to represent a missing/unknown input in simulation; expected output `X`.
- `V03`: `input_b=Z` to represent a high-impedance condition in simulation; expected output `X`.
- `digital_controller_tb.v` provides corresponding directed HDL checks using case inequality (`!==`).

**Execution status:** The preparation environment did not have a Verilog simulator installed. Therefore the testbench is included but its simulator output has not been generated or represented as executed evidence. Run the commands in README.md in a Verilog simulator and retain the actual console output as evidence.

## 7. Limitations
- This is a small combinational logic exercise, not a complete real-world controller.
- The module does not include a clock, registered outputs, or a physical reset sequence.
- `X` and `Z` are simulation semantics, not extra physical input states.
- The design assumes the input pins are valid single-bit logic values during normal operation.

## 8. Reproducibility
Keep all files in the same folder. Open `digital_controller.v` and `digital_controller_tb.v` in a Verilog simulator, compile, and run using:
```sh
iverilog -g2012 -o task02_sim digital_controller.v digital_controller_tb.v
vvp task02_sim
```
