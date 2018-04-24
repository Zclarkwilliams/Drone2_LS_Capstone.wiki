# Weekly Progress Report <br>
 
## Week 1 - 01/10/2018 <br>

### Completed This Week <br>
 - This week I characterized the original receiver that came with the Cheerson CX-20 drone.  <br>
    - Setting up and understanding the changing PWM outputs of each of the 7 channels of the receiver <br>
        - Throttle - from stick position 0% to max 100% (steps of 17%) <br>
        - Pitch, Roll and Elevator - from stick position full left to neutral center to full right (steps of 30%) <br>
        - AUX1/AUX2 - Starting from neutral (0) to a full positive right (+3) to a full negative left (-3) <br>
        - SWA/SWB - Starting from SWA = 0 / SWB = 0, and cycling through all combinations <br>
 - As well I researched and learned more about the IMU MP-9250 to assess viability as our drones stability sensor <br>

### Issues Encountered This Week  <br>
 - I ran in to no issues this week through my work  <br>

### Next Weeks Tasks <br>
 - Set up an initialization, calibration, and interface program for the MPU-9250 <br>
 - Understand the I2C IP Block <br>
 - Complete a Product Design Specification <br>
 
## Week 2 - 01/19/2018 <br>

### Completed This Week <br>
 - This week I wrote the Product Design Specification for this project <br>
 - There was research and development done into the process of developing the code for the I2C interface module <br>
 - This also was started from the developing how to interface the MPU-9250 IMU with the MachXO3FL <br>

### Issues Encountered This Week  <br>
 - The PDS needs more detail and specification, so I will be elongating the document to meet grading rubric specs  <br>

### Next Weeks Tasks <br>
 - I will be finishing the I2C interface module <br>
 - I will be finishing the IMU interface with the MachXO3 <br>


## Week 3 - 01/25/2018 <br>

### Completed This Week <br>
 - Finalized the Product Design Specification<br>
 - Research and Developing how to interface the MPU-9250 IMU with the MachXO3FL <br>
 - Worked on developing the I2C module to interface with the IMU <br>

### Issues Encountered This Week  <br>
 - The I2C implementation is confusing and need more work to properly work <br>
 - Whats a quaternion and can we work with it or do we need to convert it? <br>

### Next Weeks Tasks <br>
 - I will be continuing working on the I2C module <br>
 - I will be continuing working on the IMU interface with the MachXO3 module <br>

## Week 4 - 02/02/2018 <br>

### Completed This Week <br>
 - Continued to work on the I2C embedded function block IMU interface module <br>

### Issues Encountered This Week  <br>
 - The I2C implementation is jumping around the state machine randomly and seems to be sending random data <br>

### Next Weeks Tasks <br>
 - I will be continuing working on the I2C module <br>
 - I will be continuing working on the IMU interface with the MachXO3 module <br>

## Week 5 - 02/08/2018 <br>

### Completed This Week <br>
 - Continued to work on the I2C embedded function block IMU interface module <br>

### Issues Encountered This Week  <br>
 - Still having issues controlling the state transitions with no random data sending out the bus <br>

### Next Weeks Tasks <br>
 - I will be continuing working on the I2C module <br>
 - I will be continuing working on the IMU interface with the MachXO3 module <br>

## Week 6 - 02/15/2018 <br>

### Completed This Week <br>
 - Nothing was completed this week, I have been unable to get I2C to interface with the MPU9250 <br>

### Issues Encountered This Week  <br>
 - Still having issues controlling the state transitions with no random data sending out the bus <br>

### Next Weeks Tasks <br>
 - I will be continuing working on the I2C module by integrating Ethan's module process into mine <br>
 - I will be continuing working on the IMU interface with the MachXO3 module <br>

## Week 7 - 02/22/2018 <br>

### Completed This Week <br>
 - I have consolidated the i2c module efforts of Ethan G. and mine due to his working module <br>

### Issues Encountered This Week  <br>
 - Need to verify working module of i2c consolidated <br>

### Next Weeks Tasks <br>
 - Verifying the newly integrated I2C module <br>
 - Build MPU module to be control the I2C module communicating with MPU <br>

## Week 8 - 04/5/2018 <br>

### Completed This Week <br>
 - Worked with the I2C module <br>
 - Built the initial operation of the MPU module <br>

### Issues Encountered This Week  <br>
 - This is taking a long time to get the timing, bit changes, and other <br>
   information correctly operating from the MachXO3. Since Bosch IMU <br>
   module works, I will leave the pursuit of getting the MPU9250 interface and develop the motor_mixer. <br>
   I will return to the MPU if time allows after the drone is up and flying. <br>

### Next Weeks Tasks <br>
 - Build motor_mixer module and its calculator module to calculate each motor separate from the mixer control flow. <br>

## Week 9 - 04/12/2018 <br>

### Completed This Week <br>
 - motor_rate_calculator module developed and working with inputs to outputs. <br>
 - Built a non-exhaustive test bench that checks input and output capabilities and sizes. <br>

### Issues Encountered This Week  <br>
 - What will the Inputs to the motor_mixer be? <br>
      -  2's compliment <br>
      -  signed <br>
      -  16 bit <br>
      -  NEED to validate these assumptions
 - Expected outputs to be 8bit from motor mixer, I see coming issues of granularity. <br>

### Next Weeks Tasks <br>
 - Build exhaustive test bench with self checking equations and all. <br>
 - Build motor_mixer module to control the calculator sending it the appropriate values for each motor. <br>

## Week 10 - 04/19/2018 <br>

### Completed This Week <br>
 - motor_rate_calculator exhaustive test bench built and validated module as operationally correct after some modifications. <br>
 - Built the motor_mixer module. <br>
 - Built the exhaustive-as-possible test bench for the motor_mixer. <br>

### Issues Encountered This Week  <br>
 - Expected outputs to be 8bit from motor mixer, issues of granularity each bit now accounts for 2 so we lose a lot of data. <br>
 - Need to standardize all inputs and outputs as well as define vs. parameters vs. localparams for each variable/constant. <br>

### Next Weeks Tasks <br>
 - System test of the motor_mixer module unit connected to the angle_controller module. <br>
 - Standardize, clean, and comment up all motor_mixer code, including test benches. <br>
 - Ascertain seesaw for flight/balance testing before we mount all hardware, software, and props to actual drone. <br>