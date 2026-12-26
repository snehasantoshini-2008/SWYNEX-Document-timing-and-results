# SWYNEX-Document-timing-and-results
# SWYNEX Task 04: Document Timing and Results

This repository contains the Verilog RTL design, testbench, simulation records, waveform data, and validation documentation prepared for **Task 04 – Document Timing and Results** as part of my SWYNEX internship.

## 1. Overview & Original-to-Output Workflow

This task focuses on documenting the behavioural timing characteristics of the digital controller and analysing its simulation results.

**Workflow:**

1. **Input Data:** Used the original practice data and reference files (`practice-data.csv`, `data-dictionary.csv`, and `validation-template.csv`) to understand the supplied test scenarios.
2. **RTL Design & Testbench:** Used `controller_logic.v` and `controller_logic_tb.v` to implement and verify the synchronous digital controller.
3. **Simulation & Waveform Generation:** Executed the testbench on EDA Playground using Icarus Verilog 12.0 and generated the waveform dump (`screenshot(9)`).
4. **Timing Analysis:** Inspected clock, reset, enable, input, and output signal transitions using the EPWave waveform viewer.
5. **Validation & Documentation:** Recorded expected and observed behaviour and documented the timing characteristics of the design.

---

## 2. Tools & Reproduction Steps

* **Simulation Platform:** EDA Playground
* **HDL:** Verilog
* **Simulator:** Icarus Verilog 12.0
* **Waveform Viewer:** EPWave
* **Waveform File:** `screenshot(9)`

**Simulation Steps:**

1. Opened the Verilog design and testbench in EDA Playground.
2. Selected Icarus Verilog as the simulator.
3. Executed the simulation to generate the output log.
4. Generated the VCD waveform file using `$dumpfile("wave.vcd")` and `$dumpvars`.
5. Opened the waveform in EPWave to examine the signal behaviour.

---

## 3. Behavioral Timing & Waveform Assumptions (No Physical Signoff)

* **Timing Scope:** The timing observations are based on behavioural RTL simulation and waveform inspection. No physical timing signoff is claimed.
* **Clock Initialization:** The clock signal is initially assigned `1'b0`.
* **Clock Generation:** The clock toggles every `#3` simulation time units using `always #3 clk = ~clk;`, resulting in a 6-unit clock period.
* **Input Application:** Input signals (`r`, `e`, `a`, and `b`) are updated at the falling edge (`negedge clk`).
* **Output Sampling:** The output is checked one simulation time unit after the rising clock edge (`posedge clk`) to allow the non-blocking assignment to take effect.
* **Synchronous Reset:** The controller uses an active-high synchronous reset. When `r = 1`, the output is assigned `0`.
* **Normal Operation:** When `r = 0`, the output follows the logic expression `(~r) & e & a & b`.
* **Unknown Input Handling:** The testbench applies an unknown value (`1'bx`) to an input in T17 to observe unknown-state propagation at the output.
* **Synthetic Constraint Case:** T18_SYN documents an input-domain constraint violation involving a value outside the binary range `{0,1}`.

---

## 4. Summary of Validation & Synthetic Cases

| Case ID | Scenario | Expected Behaviour |
|---|---|---|
| T01–T07 | Normal inactive and active input combinations | Output remains `0` |
| T08 | Normal active condition (`r=0, e=1, a=1, b=1`) | Output becomes `1` |
| T09–T16 | Active-high reset conditions | Output remains `0` |
| T17 | Unknown input propagation (`b=1'bx`) | Output becomes `x` |
| T18_SYN | Synthetic constraint violation (`input_a=2`) | Identified as outside the binary input range |

The testbench covers 18 documented cases, including 16 original practice scenarios and two additional synthetic scenarios.

---

## 5. Limitations

* **Behavioural Simulation Only:** The timing observations represent RTL simulation behaviour and do not include actual hardware propagation delays.
* **No Physical Timing Signoff:** Static timing analysis (STA), setup and hold analysis, clock skew analysis, and physical implementation have not been performed.
* **Single-Bit Design:** The verification is limited to the single-bit digital controller module.
* **Synthetic Constraint Case:** T18_SYN is a documented constraint-violation scenario and is not an actual 2-bit input simulation through the 1-bit RTL port.

---

**Conclusion:** This task provided practical experience in documenting RTL timing behaviour, analysing clock-edge-based operations, inspecting waveform transitions, and recording verification results using Verilog simulation tools.
