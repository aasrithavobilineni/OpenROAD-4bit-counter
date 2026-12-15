## 4-Bit Synchronous Counter — RTL-to-GDSII ASIC Flow
This project implements a complete open-source RTL-to-GDSII digital ASIC design flow for a 4-bit synchronous counter (counter_4bit) with clock (clk), synchronous reset (rst), enable (en), and 4-bit output (count[3:0]), targeting the SkyWater sky130hd standard cell library.

## 🛠️ Toolchain & Flow
Linting: Verilator

 Functional Simulation: Icarus Verilog (iverilog/vvp) & GTKWave

 Logic Synthesis: Yosys (mapped to sky130hd)

 Static Timing Analysis (STA) & Physical Design: OpenROAD-flow-scripts (Docker)

 ## 📊 Key Specifications & Results
Target PDK: SkyWater sky130hd

Clock Period: 1.5 ns (~666.7 MHz) with 20% I/O delay constraints

Timing Result: 0.66 ns positive setup slack (Timing MET)

Final Output: Clean physical layout generated through 6_final.gds and 6_final.odb

## 🖼️ Project Screenshots
Functional Simulation (GTKWave)
<img width="960" height="510" alt="Screenshot 2026-12-14 222100" src="https://github.com/user-attachments/assets/ad47e900-f5cc-4eef-9860-227c7069a307" />


Synthesized Gate-Level Netlist (Yosys)
<img width="662" height="698" alt="Screenshot 2026-12-14 223416" src="https://github.com/user-attachments/assets/0d1e3b81-2eea-45d3-908a-2afd0f39e0e1" />


Final Physical Layout (OpenROAD GUI)
<img width="1920" height="1020" alt="Screenshot 2026-12-14 233557" src="https://github.com/user-attachments/assets/b42e0fba-7a12-4479-bb7d-3926cc110c03" />
