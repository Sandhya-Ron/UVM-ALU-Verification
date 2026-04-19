# UVM-ALU-Verification
UVM-based functional verification of 8-bit ALU using SystemVerilog


## Overview
This project focuses on the functional verification of an 8-bit Arithmetic Logic Unit (ALU) using SystemVerilog and UVM methodology. The goal is to ensure correctness across all operations through coverage-driven verification techniques.

## Key Features
- Complete UVM testbench architecture (sequencer, driver, monitor, scoreboard, coverage collector)
- Constrained-random and directed test stimulus generation
- Functional coverage implementation for all ALU operations
- Assertion-based verification (SVA) for data integrity
- Debugging using waveform analysis and simulation logs

## Methodology
A coverage-driven verification approach was used to systematically validate ALU functionality. An adaptive stimulus strategy was implemented to identify under-covered scenarios and improve verification efficiency.

## Results
- Achieved **95%+ functional coverage**
- Verified **16 ALU operations** including arithmetic, logical, and shift operations
- Reduced simulation iterations by approximately **35%**
- Successfully validated corner cases such as overflow, carry propagation, and edge conditions

## Tools & Technologies
- SystemVerilog
- UVM (Universal Verification Methodology)
- Siemens Questa / EDA Playground

