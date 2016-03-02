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
**reset(_void_)**  
**setPWMMFreq(_freq_)** where _freq_ is the PWM cycle frequency.  
**setPWM(_pin_, _on_, _off_)**  where _pin_ is the servo connection to the board, _on_ and _off_ are start and stop points of + phase of cycle.  
**setPin(_pin_, _num_)**  where _pin_ is the servo connection to the board and _num_ is the PWM value.  
**setAngle(_pin_, _angle_)** where _pin_ is the servo connection to the board and _angle_ is the angle +-90.  
**overidePin(_pin_, _min_, _max_)**  where _pin_ is the servo connection to the board, _min_ and _max_ are PWM settings.

### Here is some sample code:  
`    #include "piServo.h"`  
`    #include "wiringPi.h"`  

`    int main() {`  
`        piServo servo(0x40);`  
`        servo.begin(0x40);`  
`        servo.setPWMFreq(50);`  
`        servo.setAngle(0);`  
`        delay(1000);`  
`        servo.setAngle(-90);`  
`        delay(1000);`  
`        servo.setAngle(90);`  
`        delay(1000);`  
`        servo.setAngle(0);`  
`    }`  
