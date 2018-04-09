## 1/14/2018

**This Week**

* Created a high level block diagram of how the previous team had the CX-20 Drone and MachXO2 wired.
* Started diving deeper into PID control and starting to understand how we need to use it for our system.
* Found resources on how to implement PID control that allows us to avoid excessive multiplication and any division.
    * The method makes an assumption that the PID control block always runs at a set interval (i.e. every 1ms).  This is used as the integration interval and the derivate dt.
    * This is important because it will speed up and simplify our PID control and the MachXO3 doesn't support division.
    * If this doesn't work PID will be much more complicated.
* Met with the team to break up some responsibilities and discuss some of our thoughts.
* Spent a small amount of time exploring Lattice Diamond software and simulation.
* Started skimming through my Verilog book from ECE351 to get up to speed.

**Next Week**

* Start working on preliminary/detailed schedule.
* Continue research on PID control.
    * Try and build a basic PID block and see if it is synthesizable and run it through a test bench.
* Work on the Software architecture.
* Proofread/help with the PDS.
* Proofread/help with the Proposal.

**Issues/Blocks**
* It is going to be important to figure how to scale the output from the receiver (set-points) to the same level as the output from the IMU (process variables) so they can be used to determine the error for PID control.

## 1/21/2018

**This Week**
* Started work on preliminary schedule by creating an outline.
* Proofread the PDS.
* Met with team to come up with initial software design architecture.
* Skimmed over Lattice Semiconductor MachXO3 debugging tool reference document.
* Implemented simple pwm_to_value algorithm.

**Next Week**
* Create Lattice Diamond skeleton project to be stored under Source-Code in the repo.  This will allow for everyone to be on the same page when we push/pull code.
* Create a .gitignore file so no unnecessary Lattice Diamond files are uploaded to the Github.
* Finish preliminary schedule.
* Start final schedule in M$ Project.
* Continue researching PID especially how Arducopter does it because we have decided to model our PID controller after theirs.

**Blocks**
* None

## 1/28/2018

**This Week**
* Created all of our top level modules and connected them.
    * Simulated/Synthesized successfully.
* Wrote a Tcl script to configure the project automagically.
    * Allows for the project configuration to remain consistent over different dev machines.
* Finished creating an initial Lattice Diamond project for Drone2.
    * Merged into master under Source-Code/Drone2

**Next Week**
* Write the internals of the Receiver module.
    * Allows us to see how granular the receiver pwm really is by adjusting trim values 1 by 1 and seeing what granularity this module can provide.
* Finish project schedule with Daniel.
* Review the Project Proposal.
* Review the power point presentation that we are presenting to Rahul.

***Blocks**
* We are still not completely clear on how wide the buses need to be between modules.
    * More of a TODO than a block.

## 2/19/2018

**This Week**
* Finished implementing and testing for synthesis (still needs more simulation work) receiver module in verilog.
    * Finished and thoroughly (synthesis and simulation) pwm_reader module in verilog.
    * Finished thoroughly tested (synthesis and simulation) pwm_to_value module in verlog.
* Worked with Daniel to hook the receiver module up to the pwm_generator module on the MachX03 FPGA.
    * Compared output of the physical receiver (pwm signal) to our verilog implementation and it was identical with some minor adjustments to trims.
    * Had some issues with initializing/starting the remote controller (seems to be some weird startup sequence).
* Successfully merged all receiver (and submodules) and pwm_generator (and submodules) into main Drone2 master branch.
    * Project is compiling and synthesizing.
    * Still missing the inner connections (PID, pid_mixer, and imu).
* Updated the project_setup.tcl script to now recognize new files in the impl/source folder and adds them to the project accordingly.

**Next Week**
* Collaborate with Daniel and Kirk and start working on pieces of the P/PID controllers.
* Update my engineering design log (have fallen behind).
* Setup a VM on my new workstation to improve development speed.
    * Currently working on a much slower laptop that takes ages to synthesize projects.
* Start working on Software Design Document because we have implemented pieces of our design.

***Blocks**
* The remote controller for the Drone seems to have an inconsistent start up method, or maybe we don't know the exact method.  We had issues getting it to constantly start up and the instructions don't shed much light.

## 4/2/2018

**This Week**
* Updated Schedule.
    * Marked all completed tasks as such.
    * Noted in design log which tasks are complete and which tasks still need to be done.

**Next Week**
* Refactor receiver/pwm reader module to output correct range of values.
* Start working on Angle Controller and Body Frame Controller.
* Start working on the Software Design Document.