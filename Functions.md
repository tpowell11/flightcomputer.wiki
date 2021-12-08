This page houses the documentation for all of the nonmember functions in the project.
# `void setup()`
This function preforms the necessary setup and initialization of the onboard components.
1. If the `DEBUG` flag is set to 1, a USB connection will be established to a host computer.
2. The I2C bus is initialized
3. The ICM20649 is then initialized, its acceleration range is set to 30G, and the gyroscope range is set to 2000 degrees per second.
4. The altimeter is activated and if its activation is successful 10 measurements of the temperature and pressure will be taken. These will then be measured and stored in the variables t0 and p0, respectively.
5. Finally, any auxiliary pin configurations are done.
# `void loop()`
This function contains the main application loop for the flight computer. This is still under heavy development, so it will be documented at a later date.
# altitude.h, `float pa(float p)`
Converts the altimeter's readings into pascals (native units of the barometric formula)
# altitude.h, `float k(float t)`
Converts Celcius to Kelvin 
# altitude.h, `barometric(float P, float P_b, float T)`
This function is responsible for the conversion of a temperature and a pressure in to the change in altitude from launch. This function is based on the [Barometric Formula](https://en.wikipedia.org/wiki/Barometric_formula). 

