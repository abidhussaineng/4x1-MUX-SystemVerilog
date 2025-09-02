# 4x1 Multiplexer in SystemVerilog

##  Project Overview
This project implements a **4x1 Multiplexer (MUX)** using **SystemVerilog**.  
A multiplexer selects one of several input signals and forwards the selected input to a single output line based on control (select) signals.

- **Inputs**: 4 (u, v, w, x)  
- **Select Lines**: 2 (s0, s1)  
- **Output**: 1 (m)

The project contains:
1. **MUX Module (Design File)** – Implements the 4x1 multiplexer logic.  
2. **Testbench** – Simulates and verifies correct functionality.  
3. **Top Module** – Connects everything and serves as the entry point for simulation.

 Project Structure

├── mux.sv # MUX design file
├── mux_tb.sv # Testbench file
├── top.sv # Top-level module
├── README.md # Project documentation


 How It Works
- The **select lines (s0, s1)** decide which input (u, v, w, x) is passed to the output `m`.  
- Truth table:

| s1 | s0 | Output (m) |
|----|----|------------|
|  0 |  0 | u          |
|  0 |  1 | v          |
|  1 |  0 | w          |
|  1 |  1 | x          |



Simulation
To run the simulation:
1. Open your preferred simulator (Xilinx Vivado**, or Icarus Verilog).  
2. Compile all files (`mux.sv`, `mux_tb.sv`, `top.sv`).  
3. Run the simulation.  
4. Check the waveform or console output to verify functionality.





