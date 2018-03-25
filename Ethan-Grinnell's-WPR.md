# 1/15/2018

## This Week
Working on porting the Adafruit BNO055 I2C library for Arduino over to the FPGA
- It works well in Arduino
- Haven't had much luck getting I2C read on the FPGA
- Haven't started I2C write, read should be easier?

### FPGA I2C:
- Tried the embedded function block for I2C, it seems way more complicated than I want for a simple read/write.
- Also testing out some of the Lattice reference designs.

### PWM Reader and PWM Generator:
- Done to the point of functionality, haven't made the translated values match the range that we've talked about
- +/-4500 counts will translate to +/- 45.00 degrees (Centi-Degrees). This matches the ArduPilot project's code and may assist our team in porting their methods/concepts to our project.
- Still needs to be fully parameterized

## Next Week

- Continue with FPGA BNO055 driver
- Build motor RPM mixing module, takes yaw, pitch, roll, and throttle values and translates to PWM value output values. The PWM generator module will be instantiated to create the PWM signal.

## Issues/Blocks

- Continue figuring out the I2C components of the MachX03 board.
- Maybe investiage the OpenCores I2C module, I found reference to it on the Lattice website, so it has to be somewhat decent.



# 1/22/2018

## This Week


## Next Week


## Issues/Blocks


# 1/29/2018

## This Week


## Next Week


## Issues/Blocks

# 2/2/2018

## This Week


## Next Week


## Issues/Blocks

# 2/12/2018

## This Week


## Next Week


## Issues/Blocks

# 2/19/2018

## This Week


## Next Week


## Issues/Blocks

# 2/26/2018

## This Week


## Next Week


## Issues/Blocks


# 3/5/2018

## This Week


## Next Week


## Issues/Blocks


# 3/12/2018

## This Week


## Next Week


## Issues/Blocks


# 3/19/2018

## This Week


## Next Week


## Issues/Blocks

# 3/26/2018

## This Week


## Next Week


## Issues/Blocks

