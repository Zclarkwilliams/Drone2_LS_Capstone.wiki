# 1/15/2018

## This Week

Working on porting the Adafruit BNO055 I2C library for Arduino over to the FPGA
-  It works well in Arduino
-  Haven't had much luck getting I2C read on the FPGA
-  Haven't started I2C write, read should be easier?

### FPGA I2C:

-  Tried the embedded function block for I2C, it seems way more complicated than I want for a simple read/write.
-  Also testing out some of the Lattice reference designs.

### PWM Reader and PWM Generator:

-  Done to the point of functionality, haven't made the translated values match the range that we've talked about
-  +/- 4500 counts will translate to +/-  45.00 degrees (Centi- Degrees). This matches the ArduPilot project's code and may assist our team in porting their methods/concepts to our project.
-  Still needs to be fully parameterized

## Next Week

-  Continue with FPGA BNO055 driver
-  Build motor RPM mixing module, takes yaw, pitch, roll, and throttle values and translates to PWM value output values. The PWM generator module will be instantiated to create the PWM signal.

## Issues/Blocks

-  Continue figuring out the I2C components of the MachX03 board.
-  Maybe investiage the OpenCores I2C module, I found reference to it on the Lattice website, so it has to be somewhat decent.



# 1/22/2018


## This Week


- Figuring out original ESCs, one doesn't match the other 3
- Starting work on wrapper for OpenCores I2C module
- Blew up previous teams MachXO2 board, the power regulator was connected incorrectly, 12v went right to the board and blew up the components.
- - We'll use this one instead https://www.amazon.com/eBoot- LM2596- Converter- 3- 0- 40V- 1- 5- 35V/dp/B01GJ0SC2C


## Next Week


-  Continue work on i2c wrapper


## Issues/Blocks

- i2c wrapper is non functional so far, taking longer than expected

# 1/29/2018

## This Week

- Mentioned that we should research quaternions
- determine reqired bit lengths to acheive adequate precision of numbers
- PWM standard discussion, Should we use one- shot 42, one- shot 125, or standard PWM protocol. Standard PWM is probably fast enough.
- MATLAB might be useful to model the control system
- Gave up on Lattice's version of the OpenCores's i2c module. Seems that a lot of functionality is missing. WEnt right to the OpenCores site to get recent code.
- Currently at 1000 LUTs with Reveal inserted


## Next Week

-  Continue work on i2c wrapper


## Issues/Blocks

- i2c wrapper is non functional so far, taking much longer than expected


# 2/2/2018

## This Week

- Beginning to panic a bit with i2c progress. It should have been further along by now.
- -  Now using Primary I2C embedded function block in the Lattice FPGA, it works in some demo code, so we don't have to troubleshoot a broken implementation.
- -  Meeting with mini- sponsor to assist with troubleshooting.
- -  Found some issues with the code, still not at all functional, nothing on i2c bus
- -  After meeting with mini- sponser we were successful in getting the i2c slave address transmitted to the bus, but nothing else. Still a big win.





## Next Week

-  Continue work on i2c wrapper, work off of advancements made with sponsor


## Issues/Blocks

- i2c wrapper is non functional so far, taking so much longer than expecteds

# 2/12/2018

## This Week

- Considering whether existing 10k pull- up resistor is adequate for the 400kHz i2c rate we are using, reduced to 50Khz
- Contemplating slower clock rates for entire module and i2c clock, reduced to 10.2 MHz
- Converted all variables from camelCase to snake_case to match coding standards that the team agreed upon.
- Found several critical errors in i2c code. Getting slave address and i2c commands on bus, not yet reading, but big advancements.
- Read Lattice's synthesis manual, adding several synthesis flags to code. Coding to prevent FSM optimization. Makes debug in Reveal difficult since new encoding is different bit width.

- Had an emergency team meeting and code review
- - Trying to get more eyes on the code to see what's not right and come up with solutions.
- - Didn't yield any major AH- HAHs, but was a good review of the code in general.
- - Going to try code with a different i2c slave device, one that does not do clock stretching
- - - This is probably going to be the Arduino. There are simple i2c implementations already coded using that platform.

- Adding wait states for ~ACK following wait for ACK, we were afraid that several state transitions can happen at once if we don't wait for ~ACK
- - Later determined that this was false, current state determines options for nextState, so this fall- through is impossible. The synchronous assignment of current state prevents this.

- Now able to verify that i2c code is pausing when slave address is incorrect. There is no ack.
- Change slave address back to correct value and ack returns. Another advancement.
- Verified all sent commands and data by reading back written values, only small issue found, clock divider was one less than configured. Now manually configuring this in code instead of through module instantiation.
- Found an existing wrapper for the OpenCores i2c module that we're not using. The two implementations are similar though, so this wrapper might help shed some light on why our code isn't working.
- Writing register to access results in incorrect value written to bus, verified that correct value is still in transmit register though. It appears that something else is writting the data to the bus.

- After additional changes the correct data is getting written to the wire now.
- - The big issue was the choice of slave address for the embedded block. It was set to match the slave address of the IMU except for the last two bits.
- - This puts the fpga configuration controller at the same address as the IMU.
- - The incorret data seen on the bus was the reply from the fpga configuration controller, not the embedded function block, or the IMU. 


## Next Week

-  Continue work on i2c wrapper, read 2 bytes and write single byte works now
-  Single byte read isn't working though, is this not supported?
-  Need to impliment driver that uses this wrapper now. 


## Issues/Blocks

- Just continuing work on IMU driver over the now working i2c wrapper.
- Figure out single byte read on i2c.

# 2/19/2018

## This Week

- Single byte read is supports by i2c
- - The EFB imposes a delay for the first read which results in the stop command not happening in time and an extra byte being read.
- - I'll just read two bytes and discard the last if a single byte read is attempted.
- Determined that the IMU uses 4 bits for fractional angle values, The smallest angle is 0.0625°.
- Building a driver that will initialize imu and continuously read calibration status codes. This will drive the 8 LEDs so we can see if the IMU is calibrated.
- IMU chip- ID read was successful, but getting stuck on next I2C access.
- - Found a coding error, was waiting on receiving a byte, but this access was a write, so no byte would have been read.
- - Actually got IMU into NDOF (Nine Degrees Of Freedom) measurement mode and reading status.

- Working on getting measurement data out of the IMU now.
- Finding intermittent failures of i2c code, seems to have regressed now that I made changes.
- - Getting stuck in the middle of read
- - Added more states to wait for timing delays and status register conditions.


## Next Week

- Get i2c working reliably
- Conmtinue work on reading measurement data


## Issues/Blocks

- i2c module is notworking reliably

# 2/26/2018

## This Week

- Fixing bugs, still having more issues with i2c read.
- - Seeing bogus values in status register.
- - I think this is an issue of reading it when there is no i2c transaction in progress, and leaving a stranded byte in the receive data register.

- Finally got these issues worked out. I had to remove most of the extra states I'd added. Just waiting for status register to assert transmit ready now. No more fixed time delays or waits for other flags.

- Left IMU running over night, it was still going in the morning. Looking good!

- Piped all of the measurement data to the output of the IMU driver module.
- Implemented a "valid" bit to indicate when the data becomes valid. Will be de-asserted when i2c read transaction is in progress
- Also added an imu_good" bit, which indicates that the IMU is not in error or startup states.
- Added a 30ms watchdog timeer that performs a hardware reset of the EFB and IMU.
- Made a i2c simulation wrapper, pretends that I2c is working, and allows reads of data from the i2c module based on an array of test data.

- Submitted pull request to merge the working i2c code into master

## Next Week

- Implement changes requested by team from pull request
- Merge code into master.


## Issues/Blocks
None - Yay!

# 3/5/2018

## This Week
- Changed code as requested and merged into master.
- Running extended reliability test of i2c code. Planning to run for several weeks until after finals.


## Next Week
- Continue extended reliability testing


## Issues/Blocks
- None

# 3/12/2018

## This Week
- Extended reliability testing
- After a week IMU lost calibration, but continued communicating.
- Was able to calibrate it online.
- Had to do this again the next day, possibly normal for this IMU for not moving for so long, maybe related to wathdog timer though. Can't be certain since it's so intermittent.


## Next Week
- Continue extended reliability testing


## Issues/Blocks
- None


# 3/19/2018

## This Week
- Extended reliability testing


## Next Week
- Continue extended reliability testing


## Issues/Blocks
- None


# 3/25/2018

## This Week
- Extended reliability testing
- Starting work to connect arduino and IMU driver, need to read out data to validate that it is indeed running the measurements


## Next Week
- Continue work validating data output

## Issues/Blocks
- None

# 04/01/2018

## This Week
- Completed data write out to Arduino. Verified that Euler angles correspond to actual motions.
- I have not validated that the axis are mapped correctly, it looks like Z and X might be swapped.
- Axis seem reasonable for acceleration data though.


## Next Week
- Determine correct axis mapping

## Issues/Blocks
- None

# 04/08/2018

## This Week
- Corrected Euler angle sequence, Bosch documentation error lead to incorrect interpretation of data
- Found that I was reading rotational acceleration in Arduino code instead of linear acceleration, corrected.
- All axis mapping verified correct
- Reduced LUT usage by 1788 by changing a the logic of a single if statement. Total usage is now 1827 with Drone2 code as it exists in Github.

## Next Week
- Work on documentation

## Issues/Blocks
- None


# 04/16/2018

## This Week
- Spent a lot of time creating state transition and data flow diagrams for IMU and I2C code.

## Next Week
- Work on more documentation

## Issues/Blocks
- None