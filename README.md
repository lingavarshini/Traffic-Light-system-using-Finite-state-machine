
# Traffic Light Controller using FSM (Verilog)

## Overview
This project implements a Traffic Light Controller using a Finite State Machine (FSM) in Verilog. The system cycles through Red, Yellow, and Green states in a fixed sequence.

The design is based purely on clock-driven state transitions and does not use counters for timing control.

---

## System Operation
The traffic light follows a repeating sequence:

Green → Yellow → Red → Green → ...

Each transition occurs on a clock edge.

---

## Features
- FSM-based design  
- Clock-driven state transitions  
- Simple sequential control logic  
- No use of counters or timers  
- Simulation using testbench  

---

##  How It Works
- Each traffic light condition is represented as a state  
- On every clock pulse, the FSM transitions to the next state  
- Outputs (Red, Yellow, Green) depend on the current state  
- The system continuously cycles through the sequence  

---

## Tools & Technologies
- Verilog HDL  
- Xilinx Vivado  
- Digital Design (FSM concepts)  

---

## Project Structure
- `traffic_light_fsm.v` → Main Verilog module  
- `testbench.v` → Simulation testbench  

---

## How to Run
1. Open project in Vivado  
2. Add Verilog file and testbench  
3. Run simulation  
4. Observe state transitions in waveform  

---

## Example Sequence

---

## What I Learned
- FSM design using Verilog  
- State transition logic  
- Moore machine implementation  
- Modeling real-world systems using digital logic  

---

##  Limitations
- No real-time delay (each state lasts one clock cycle)  
- Not suitable for real traffic systems without timing control  

---

## Future Improvements
- Add counters to control timing duration  
- Implement multi-road traffic system  
- Deploy on FPGA hardware  

---

## Author
Linga
