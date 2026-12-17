# SWYNEX VLSI Internship — Task 02: Write Verilog

## Project
A simulated digital controller implemented as a small synthesizable Verilog combinational logic module.

## Files
- `digital_controller.v` — synthesizable design source.
- `digital_controller_tb.v` — directed Verilog testbench.
- `practice-data.csv` — original supplied 16-record practice input.
- `data-dictionary.csv` — supplied field definitions.
- `validation-template.csv` — original blank validation template.
- `validation-results.csv` — completed three-case validation record.
- `TASK02_REPORT.md` — design decisions, setup, validation, and limitations.

## Logic
`Y = (~reset) & enable & input_a & input_b`

The output is high only when reset is inactive and enable, input_a, and input_b are all high.

## Run the testbench
Use a Verilog simulator such as Icarus Verilog:
```sh
iverilog -g2012 -o task02_sim digital_controller.v digital_controller_tb.v
vvp task02_sim
```
The testbench includes one normal case, one missing-input simulation case (`X`), and one out-of-domain/high-impedance simulation case (`Z`).

## Important validation note
The CSV practice data has 16 records. Its expected outputs match the stated Boolean equation for all 16 rows. The directed testbench is supplied for simulator execution. A simulator was not available in the preparation environment, so no claim is made that the HDL testbench was executed here. `X` and `Z` are Verilog simulation values used to expose unknown/high-impedance conditions; they are not physical binary input values.
