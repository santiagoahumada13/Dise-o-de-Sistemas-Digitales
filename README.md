# Digital Systems Design — RTL Architectures & FPGA Prototyping

Modular, synthesizable Register-Transfer Level (RTL) designs written in **SystemVerilog**, verified through behavioral simulation in **Xilinx Vivado XSim**, and implemented on a **Digilent Basys 3 (Xilinx Artix-7)** FPGA board.

---

## Target Hardware & EDA Toolchain
* **HDL:** SystemVerilog (IEEE 1800)
* **FPGA Platform:** Digilent Basys 3 (`xc7a35tcpg236-1` Artix-7)
* **EDA Suite:** Xilinx Vivado Design Suite (XSim behavioral simulation, synthesis, placement & routing, Static Timing Analysis, power/utilization reporting, and bitstream generation)

---

## Repository Structure

    ├── actividad3/
    │   └── fp_add/                 # Modular Floating-Point Adder (RTL + Testbench + XDC)
    ├── actividad5/
    │   ├── project_1/              # Synchronous Mealy & Moore Edge Detectors (RTL + Testbenches)
    │   └── project_2/              # Hardware Debouncer, Universal Binary Counter & 7-Seg Mux Driver
    ├── actividad6/
    │   └── project_1/              # Greatest Common Divisor (GCD) Hardware Accelerator (Full Bitstream)
    └── actividad7y6/    # Full-Duplex UART TX/RX Controller & Moser/Padovan Accelerators

---

## Project Breakdown

### 1. Modular Floating-Point Adder (`actividad3/fp_add`)
Hierarchical floating-point addition datapath decomposed into specialized combinational stages using custom SystemVerilog data types:
* **`fp_pkg.sv`**: Shared package defining floating-point bit-field structures and parameters.
* **`fp_sorter.sv`**: Exponent comparator and operand ordering stage.
* **`fp_alignment.sv`**: Mantissa barrel-shifting logic for exponent equalization.
* **`fp_sum_frac.sv`**: Fractional mantissa arithmetic addition/subtraction unit.
* **`fp_leading_zeros.sv`**: Priority-encoded Leading-Zero Detector (LZD) for post-addition shift calculation.
* **`fp_norm.sv`**: Result normalization and exponent adjustment stage.
* **`fp_add.sv` & `fp_add_sim.sv`**: Top-level structural integration and directed simulation testbench validating arithmetic edge cases, synthesized for the Basys 3 target.

### 2. GCD Hardware Accelerator (`actividad6/project_1`)
* **`gdc_top`**: Hardware implementation of the Greatest Common Divisor (GCD) algorithm structured around a dedicated datapath and Finite State Machine (FSM) controller.
* **Implementation & Sign-Off**: Executed end-to-end Vivado implementation (`opt_design`, `place_design`, `phys_opt_design`, `route_design`), passing DRC checks and generating post-route Static Timing Analysis (STA), bus skew, clock utilization, power reports, and physical `.bit` deployment.

### 3. Synchronous FSMs, Hardware Debouncing & Display Multiplexing (`actividad5/`)
* **Mealy vs. Moore Edge Detectors (`project_1`)**:
  * **`edge_detect_mealy.sv` & `edge_detect_moore.sv`**: Comparative RTL implementations of synchronous rising-edge detectors highlighting single-cycle latency differences.
  * **`edge_detect_tb.sv`, `edg_mealy_tb.sv`, `edg_moore_tb.sv`**: Cycle-accurate testbenches verifying state transitions and output pulse width.
* **Debounced Event Counter & 7-Segment Controller (`project_2`)**:
  * **`debouncing.sv`**: Hardware anti-bounce filter eliminating mechanical switch noise before synchronous logic ingestion.
  * **`universal_bin_counter.sv` & `counter.sv`**: Parameterized synchronous binary counting logic.
  * **`disp_mux.sv` & `debounce_count_top.sv`**: Time-multiplexed 7-segment display driver integrated with the debouncer and Mealy edge detector, verified in simulation (`debounce_count_tb.sv`) and deployed via bitstream.

### 4. UART Serial Controller & Numeric Sequence Accelerators
* Designed a full-duplex **UART TX/RX** serial communication interface from scratch in SystemVerilog and integrated it with dedicated RTL datapaths computing **Moser** and **Padovan** mathematical sequences for real-time hardware I/O on the Basys 3 board.

---

## How to Run (Xilinx Vivado)
1. Open the corresponding `.xpr` project file inside each activity directory using **Xilinx Vivado**.
2. Run **Behavioral Simulation (`Run Simulation -> Run Behavioral Simulation`)** to inspect waveforms via XSim (`*_tb.sv` / `*_sim.sv`).
3. Run **Synthesis**, **Implementation**, and **Generate Bitstream** using the included `Basys-3-Master.xdc` pin/clock constraints to program the Basys 3 FPGA over JTAG.

---

## Author
**Santiago Ahumada Sierra**  
B.Eng. in Telecommunications, Systems, and Electronics Engineering — UNAM  
[LinkedIn](https://www.linkedin.com/in/santiago-ahumada-sierra-53935735a/) | [GitHub](https://github.com/santiagoahumada13)
