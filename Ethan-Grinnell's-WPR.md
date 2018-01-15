# 12/23/2017

4-axis PID controller in Verilog and C http://www.controlsystemslab.com/doc/b4/servosim.pdf
DC motor speed control PID http://controlsystemslab.com/dc-motor-speed-control-part-ii-pid-feedback/
Failed FPGA implementation of quadcopter controller 2014 from MIT http://web.mit.edu/6.111/www/f2014/projects/gkravit_Project_Final_Report.pdf Gregory Kravit gkravit@mit.edu

Servo PWM controll based on PID control system https://www.digikey.com/en/articles/techzone/2012/mar/creating-a-miniaturized-analog-controlled-servo
ProportionalTerm = 10; // Set proportional value
PWMOutput=(int(ProportionalTerm*(AnalogControl-AnalogFeedback));

In Japanese: An FPGA implementation of the PLL/PWM positon servo system
https://www.jstage.jst.go.jp/article/jacc/48/0/48_0_169/_article

Counter based PWM servo controller
https://www.allaboutcircuits.com/projects/a-pwm-driver-for-fpga-and-soc-design-using-verilog-hdl/

Lattice reference designs:

Includes I2C function and closed loop power control
http://www.latticesemi.com/en/Products/DesignSoftwareAndIP/IntellectualProperty/ReferenceDesigns/ReferenceDesigns01/ClosedLoopPowerSupplyTrimming.aspx

USART
http://www.latticesemi.com/en/Products/DesignSoftwareAndIP/IntellectualProperty/ReferenceDesigns/ReferenceDesign03/UARTWISHBONECompatible.aspx

LVDS Video Interface
http://www.latticesemi.com/en/Products/DesignSoftwareAndIP/IntellectualProperty/ReferenceDesigns/ReferenceDesign04/71LVDSVideoInterfaceXO2XO3ECP5.aspx

Embedded I2C slave function
http://www.latticesemi.com/en/Products/DesignSoftwareAndIP/IntellectualProperty/ReferenceDesigns/ReferenceDesigns02/I2CSlavePeripheralusingEmbeddedFunctionBlock.aspx

Simple Sigma Delta ADC
http://www.latticesemi.com/en/Products/DesignSoftwareAndIP/IntellectualProperty/ReferenceDesigns/ReferenceDesign03/SimpleSigmaDeltaADC.aspx


Thoughts:
1) Maybe use the onboard PLL to control the PWM signals to the servos. The input to the PLL would be a scaled and converted measurement in some sort of PWM duty cycle units

# 12/24/2017:
Worked on documentation for control system - Uploaded to GIT


# 12/30/2017:
Researching arduipilot.org code. Their Inertial Control algorithm takes angles, converts to motor accelerations, which then goes to the PWM converter and out to servos

The "Cheerson CX-20 Open Source" version uses this code. The banggood.com website also includes default parameters for the arduipilot code at: http://imgmgr.banggood.com/images/upload/2015/05/%E5%BC%80%E6%BA%902014.param


From this we can see that all STB (Stabilization) PID groups have only P terms non-zero. The rest have I and D terms at 0. From this we can deduce that our stability control algorithm should also include only P terms.

Breakdown of parameter meanings and how to tune detailed here: http://files.meetup.com/4691362/Flying%20in%20Tune.pdf
Complete Ardupilot parameter list http://ardupilot.org/copter/docs/parameters.html
[Cheerson CX-20 Open Source Default PIDs](https://github.com/Zclarkwilliams/Drone2_LS_Capstone/blob/master/wikiFiles/grinnell/.txt)

Interesting snippets from ArduPilot's control PID and IntertialNav code
[ArduPilot Interesting Code](https://github.com/Zclarkwilliams/Drone2_LS_Capstone/blob/master/wikiFiles/grinnell/ArduPilot_InterestingCode.txt)

# 12/31/2017


> 1. Copied code from previous team, mapped pins to MachX03FL board.
> 1.1 J3 is all of the inputs and J4 is all of the outputs.
> 1.2 Added two sets of pins for the camera turret rotation and elevation, whether we decide to use it or not. The turret PWM in is mapped directly to the PWM output. At a later date it could be run through a stabilization algorithm so that the turrent is servo stabilized by the Gyro/Accelerometers
> 1.3 Most of the outputs are grouped so that each PWM has a signal, 5V, and GND. Turret elevation input doesn't have a GND at that location, need to wire in GND to the pin. all of the 5V pins need external power. The FPGA cannot provide enough current for the motor ESC's


```
pitch_pwm B5
roll_pwm E6 
yaw_pwm E8 
throttle_pwm A5
switch_pwm C4 
turret_rot_pwm_in  E9 
turret_elev_pwm_in B12
turret_elev_gnd    I01 WiredGndPin <- Note: This one has to  be wired in

motor1_pwm D16
motor1_5v  E16 Wired5vPin
motor2_pwm H16
motor2_5v  J16 Wired5vPin
motor3_pwm K14 
motor3_5v  L15 Wired5vPin
motor4_pwm C15 
motor4_5v  E14 Wired5vPin
turret_rot_pwm_out G15 
turret_rot_5v      H15 Wired5vPin
turret_elev_pwm_out K16 
turret_elev_5v      L16 Wired5vPin

LED1 -> LatticeName LED0 H11 
LED2 -> LatticeName LED1 J13
LED3 -> LatticeName LED2 J11
LED4 -> LatticeName LED3 L12
LED5 -> LatticeName LED4 K11
LED6 -> LatticeName LED5 L13
LED7 -> LatticeName LED6 N15
LED8 -> LatticeName LED7 P16
```

> 2. Changed LED   to match breakout board, LED1 becomes LED0, LED2 becomes LED1 and so on.
> 3. LEDs are now a bus of 8 bits instead of 8 individual signals
> 4. The LED output is now inverted. LEDs on this board are driven by negative logic. This way no imput still lights the LEDs. The value inversion is a single line that can be removed if needed.
> 5. Replaced repeating additions of the same value with multiplication i.e. y+x+x+x = y+3x
> 6. Swapped the order of all lines in reciever_offset_generators.v so that it reads Motor 1, Motor 2, Motor 3, Motor  4 all of the time. The previous team had frustrating sequences like: M1, M2, M4, M3. Inconcistency is so frustrating to me, I find that it leads to a lot of mistakes.


# 1/5/2018
The replacement MachX03FL boards are being shipped and will arrive on Wednesday 1/10/18

I found a few good URLs for PID control and programming of the ESC's that are on our drone already:

[BLHeli firmware Programming for MFL1218 ESC](https://www.youtube.com/watch?v=EACa18e8kzU)

[Programming ESC - BLHeli Tutorial](http://www.olliw.eu/2012/owsilprog-tutorials/)

[Anternate firware for MFL1218](https://saturn.ffzg.hr/rot13/index.cgi?action=display_html;page_name=mfl1218)


[Simple PID Control C-Code](https://www.embedded.com/design/prototyping-and-development/4211211/PID-without-a-PhD)
```Listing 1: PID controller code


typedef struct
{
  double dState;      	// Last position input
  double iState;      	// Integrator state
  double iMax, iMin;  	
  // Maximum and minimum allowable integrator state
  double	iGain,    	// integral gain
        	pGain,    	// proportional gain
         	dGain;     	// derivative gain
} SPid;
double UpdatePID(SPid * pid, double error, double position)
{
  double pTerm,
  dTerm, iTerm;
  pTerm = pid->pGain * error;   
  // calculate the proportional term
  // calculate the integral state with appropriate limiting
  pid->iState += error;
  if (pid->iState > pid->iMax) pid->iState = pid->iMax;
  else if (pid->iState < pid->iMin) pid->iState = pid->iMin;
  iTerm = pid->iGain * iState;  // calculate the integral term
  dTerm = pid->dGain * (position - pid->dState);
  pid->dState = position;
  return pTerm + iTerm - dTerm;
}
```
ArduiPilot PID Control Diagram:
![ArduiPilot PID Control Algorithm](https://discuss.ardupilot.org/uploads/default/original/2X/a/ade0cf9d0e025ee79bc580915fccc2a42246c5cf.png)
Source: https://discuss.ardupilot.org/t/technique-to-expand-roll-and-pitch-rate-pid-gains-without-instabilities/12982/21

Ordered a few parts to tinker with from Mouser. These don't have to be the final ones, once we settle on hardware we c an request that Rahul purchases it.

1) Altitude/Pressure Sensor Breakout - MPL3115A2 https://www.sparkfun.com/products/11084

2) SparkFun IMU Breakout - MPU-9250 9-Axis Gyro/Accel/Mag https://www.sparkfun.com/products/13762

   http://www.mouser.com/ds/2/813/MPU9250REV1.0-1022848.pdf

3) BOSCH BNO055 9-Axis Gyro/Accel/Mag https://learn.adafruit.com/adafruit-bno055-absolute-orientation-sensor/overview

4) Because it's handy to have, USB->Serial Breakout board https://www.sparkfun.com/products/12731


# 1/6/2018

Tested the Bosch BNO055 sensor with the Adafruit demo code on the Arduino platform. It immediately worked and gave the Euler Angles for X, Y, and Z rotation. I added a bit to give the raw accelerometer outputs. It works well. I haven't tested the accuracy of the system. I'll do that tomorrow, and start on the Verilog code.

The velocity will have to come from a continuous measurement of acceleration with the equation V=v0+a*t

# 1/7/2018

I spent a lot of time today working on the Arduino code for the BOSCH BNO055 sensor calibration and velocity calculation. The calibration was difficult to perform for the accelerometer. The magnetometer and gyro calibrations were very easy. The accelerometer calibration requires rotating the sensor along one axis in 45 degree increments while pausing for a few seconds at each location. The other two axis should remain unchanged. I'm not sure why this was difficult, but I had to rotate a lot to get it calibrate.

The most worrisome aspect of this is that it needs to be done at every power-on or after a hardware reset, so this is something that we'll have to do with the fully assembled drone.

I also worked on code to determine the X, Y, and Z velocities. It works OK, but I had to set a noise floor on acceleration. Otherwise the Zero-deviation of the acceleration axis lead to wildly incorrect velocities. Here's the basic code:

```

void updateVelocity(float * xVel, float * yVel, float * zVel, imu::Vector<3> accel) {
  #define ACCEL_ZERO_LIMIT 0.5
  float xAccel = 0;
  float yAccel = 0;
  float zAccel = 0;
  if ( abs(accel.x()) > ACCEL_ZERO_LIMIT ) xAccel = accel.x();
  if ( abs(accel.y()) > ACCEL_ZERO_LIMIT ) yAccel = accel.y();
  if ( abs(accel.z()) > ACCEL_ZERO_LIMIT ) zAccel = accel.z();
  *xVel = *xVel + xAccel*(float(BNO055_SAMPLERATE_DELAY_MS)/float(1000));
  *yVel = *yVel + yAccel*(float(BNO055_SAMPLERATE_DELAY_MS)/float(1000));
  *zVel = *zVel + zAccel*(float(BNO055_SAMPLERATE_DELAY_MS)/float(1000));
}

```

I'm not positive that the sign of the velocities is correct. With the sample rate being 100ms it was difficult to see the velocity for that time interval since each interval was printed as a new line on the terminal screen.

[BOSCH BNO055 Arduino Code](https://github.com/Zclarkwilliams/Drone2_LS_Capstone/blob/master/wikiFiles/grinnell/BNO055_Testing.ino)

We might be able to get around recalibrating the sensor by storing the calibration data and restoring it on boot, per this example:

[Store/Restore Calibration Offset](https://github.com/adafruit/Adafruit_BNO055/blob/master/examples/restore_offsets/restore_offsets.ino)


Really Simple Fixed Point Library
[Open Cores Fixed Point ](https://github.com/Zclarkwilliams/Drone2_LS_Capstone/blob/master/Source-Code/OpenCoresFixedPointLibrary/fixed_point_arithmetic_parameterized_latest.tar.gz?raw=true)


# 1/8/2018

After reading several forum posts on the Adafruit support forum I noticed that one user commented that the library has all of the calibration offset data types as uint16_t, this is incorrect. The offsets are all signed integers. They are offsets +/- some value from 0. Interpreting this as an unsigned int gives false values. I modified Adafruit_BNO055.h starting at line 45 to:

```
typedef struct
{
    int16_t accel_offset_x;
    int16_t accel_offset_y;
    int16_t accel_offset_z;
    int16_t gyro_offset_x;
    int16_t gyro_offset_y;
    int16_t gyro_offset_z;
    int16_t mag_offset_x;
    int16_t mag_offset_y;
    int16_t mag_offset_z;

    int16_t accel_radius;
    int16_t mag_radius;
} adafruit_bno055_offsets_t;

```

Now the sensor offset values make sense. I also read why calibration restore still required all sensor calibrations, it seems to be an issue of timing. The calibration restore has to be initiated only a few ms after bno.begin(), otherwise the auto-calibration will have already started and it won't use the loaded parameters. That's a huge win. Now the sensors can use a stored calibration and not force user calibration after every power-on before giving accurate measurements. Magnetometer calibration is still suggested, which is OK, that is a very easy calibration to complete, just wave the sensor around a bit.

Sigh... I was going to report this on their github page and saw that it had been reported over 6 months ago with no action. I added a comment to that issue. I also noticed another unresolved issue that the setSensorOffsets() function incorrecly mapped the calibration registers, so the calibration's aren't restored correctly. I applied the changes to my local copy of the library. The sequence should be: accel, mag, gyro, accel_rad, mag_rad. They had: accel, gyro, mag, accel_rad, mag_rad. My fixed code is below, it could have been fixed by swapping the indices, but I like it being in the order that the registers are in instead of an arbitrary order. I modified Adafruit_BNO055.cpp starting at line 465 with:

```
void Adafruit_BNO055::setSensorOffsets(const uint8_t* calibData)
{
    adafruit_bno055_opmode_t lastMode = _mode;
    setMode(OPERATION_MODE_CONFIG);
    delay(25);

    /* A writeLen() would make this much cleaner */
    write8(ACCEL_OFFSET_X_LSB_ADDR, calibData[0]);
    write8(ACCEL_OFFSET_X_MSB_ADDR, calibData[1]);
    write8(ACCEL_OFFSET_Y_LSB_ADDR, calibData[2]);
    write8(ACCEL_OFFSET_Y_MSB_ADDR, calibData[3]);
    write8(ACCEL_OFFSET_Z_LSB_ADDR, calibData[4]);
    write8(ACCEL_OFFSET_Z_MSB_ADDR, calibData[5]);

    write8(MAG_OFFSET_X_LSB_ADDR, calibData[6]);
    write8(MAG_OFFSET_X_MSB_ADDR, calibData[7]);
    write8(MAG_OFFSET_Y_LSB_ADDR, calibData[8]);
    write8(MAG_OFFSET_Y_MSB_ADDR, calibData[9]);
    write8(MAG_OFFSET_Z_LSB_ADDR, calibData[10]);
    write8(MAG_OFFSET_Z_MSB_ADDR, calibData[11]);

    write8(GYRO_OFFSET_X_LSB_ADDR, calibData[12]);
    write8(GYRO_OFFSET_X_MSB_ADDR, calibData[13]);
    write8(GYRO_OFFSET_Y_LSB_ADDR, calibData[14]);
    write8(GYRO_OFFSET_Y_MSB_ADDR, calibData[15]);
    write8(GYRO_OFFSET_Z_LSB_ADDR, calibData[16]);
    write8(GYRO_OFFSET_Z_MSB_ADDR, calibData[17]);

    write8(ACCEL_RADIUS_LSB_ADDR, calibData[18]);
    write8(ACCEL_RADIUS_MSB_ADDR, calibData[19]);

    write8(MAG_RADIUS_LSB_ADDR, calibData[20]);
    write8(MAG_RADIUS_MSB_ADDR, calibData[21]);

    setMode(lastMode);
}
```

At the end of the day, I never got the restore calibration profile working well. It restored, but still required manual calibration. However, I discovered that setting the clock to use the external clock made calibration much quicker and gave a lower noise floor on the accelerometer. The onboard clock varies by as much as 3%, apparently the off chip clock is much better.

https://www.pololu.com/blog/17/servo-control-interface-in-detail