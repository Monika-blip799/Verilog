# Verilog Combinational Circuits on Gowin FPGA

Basic digital building blocks written in Verilog and implemented on a Gowin FPGA using Gowin EDA.

## Modules
| Module | Description |
|---|---|
| Basic gates | AND, OR, NOT, NAND, NOR, XOR, XNOR |
| Adder | Half adder, full adder |
| Subtractor | Half subtractor, full subtractor |
| Multiplexer | 2:1 and 4:1 MUX |
| Demultiplexer | 1:4 DEMUX |
| Encoder | 4:2 encoder |
| Decoder | 2:4 decoder |
| Router |

## Tools and Hardware
- HDL: Verilog
- IDE: Gowin EDA (Gowin FPGA Designer)
- Board: Sipeed Tang Nano 9K
- FPGA device: Gowin GW1NR-LV9QN88PC6/I5 (GW1NR-9, 8,640 LUT4)

## How to Run
1. Clone the repo.
2. Open the module's project in Gowin FPGA Designer.
3. Synthesize, then Place and Route.
4. Load the bitstream with Programmer.

## Results
Each module was verified with truth tables / timing diagrams
(see /docs). [Add: tested on board using switches and LEDs.]

## Author
Monika V | ECE, R P Sarathy Institute of Technology
