# Welcome to the STM_Projects wiki!

Motor control testing using STMicroelectronics EVAL-VNH5019-P1. This project is designed to drive 5 motors cycling between 2 limit switches with timeout and cycle count function.

![](http://i.imgur.com/qhSO6rS.png)

### Required signals:
* INA: Direction A
* INB: Direction B
* PWM: Pulse Width Modulation for motor speed control 
* VDD: Power supply to motor driver (2.5 - 5 V)
* GND: Ground

### Pinout configuration

![](http://i.imgur.com/AMfC7UL.jpg)

* DIR_UP: INA signal
* DIR_DWN: INB signal
* SW_UP: Upper limit switch
* SW_DWN: Lower limit switch
* PWM: Pulse Width Modulation for motor speed control 
* SIG_TRIG: Trigger high signal to increment counter when motor successfully reaches both limit switches in a given time. Resets on next limit switch trigger.



