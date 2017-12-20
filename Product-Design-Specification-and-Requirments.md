## Team
Authors: Kirk Hooper, Brett Creeley, Ethan Grinnell, and Zachary Clark-Williams<br>
Project Name: Drone2 SoC Demonstration Platform<br>
Project Number: 32<br>
Date Last Revised: 12-20-17<br>

## Description
The resulting project is to build an improved version of an existing drone using a single Lattice FPGA as the compute
engine. The current drone platform (Cheerson CX-20) has a MachXO3LF development board already built into the
system. The drone will be used as a demonstration platform for trade shows and customer visits as well as a reference
point for performing motor control and other peripheral functions with Lattice FPGAs.

## Deliverables
* Drone
* Remote (if applicable)
* RTL Source Code (thoroughly commented and documented)
* Any associated apps or software for controlling the drone
* User guide (Bonus - put documentation in Lattice documentation format)
* Block Diagram
* Schematics (if applicable)
* BOM

## Design Requirements
### Criticals
- Utilize at least one Lattice Semiconductor development board to perform computations, controls, and intelligence
- Achieve stable flight and perform basic flight maneuvers (e.g. hover, fly, turn, etc.)
- Finished product must appear clean (e.g. no visible wires, tape easy to assemble, etc.)
- Advanced features are necessary (e.g. ultrasonic, accelerometer, gyroscope, camera, etc.)
- Mechanical elements of the drone to be re-purposed from an existing low cost drone
- Final FPGA RTL design must be clean, user friendly and commented

### Non-Criticals
- Utilize Lattice Semiconductor's MachXO3FL FPGA for the control board
- All code should be written in Verilog
- Drone build directly on-top of previous version of drone platform and code (Drone used: Cheersion CX-20)

### Optionals
- Controlled through mobile app
- Integrate CV with VR capabilities
- Have both Verilog and VHDL versions of design
