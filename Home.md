# Welcome to the piServo wiki!

Version History  
1.0.0 - 3/1/2016  
Initial Public release.

This library contains one Class:  
**piServo(_void_)**  
**piServo(_addr_)** where _addr_ is the boards I2C address.

The following functions are available:  
**begin(void)**  
**begin(addr)**  where addr is the boards I2C address.  
**begin(addr, min, max)**  where addr is the boards I2C address, min and max are PWM settings.  
     Setup connection to board and defaults for servos.