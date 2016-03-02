# Welcome to the piServo wiki!

Version History  
1.0.0 - 3/1/2016  
Initial Public release.

This library contains one Class:  
**piServo(_void_)**  
**piServo(_addr_)** where _addr_ is the boards I2C address.

The following functions are available:  
**begin(_void_)**  
**begin(_addr_)**  where _addr_ is the boards I2C address.  
**begin(_addr_, _min_, _max_)**  where _addr_ is the boards I2C address, _min_ and _max_ are PWM settings.  
Setup connection to board and defaults for servos.  
reset(void)  
setPWMMFreq(freq) where freq is the PWM cycle frequency.  
setPWM(pin, on, off)  where pin is the servo connection to the board, on and off are start and stop points of + phase of cycle.  
setPin(pin, num)  where pin is the servo connection to the board and num is the PWM value.  
setAngle(pin, angle) where pin is the servo connection to the board and angle is the angle +-90.  
**overidePin(_pin_, _min_, _max_)**  where _pin_ is the servo connection to the board, _min_ and _max_ are PWM settings.
