#    About

KisosvetV2 is smart LED-light for shoting photo, video, and comfort illumination in home)
By using efficient PWM regulation and STM32-based control circuitry it gives flexibility and functionality.
Instead of usual photo\video lights, Kisosvet has unique power modules circuitry, in which brightness controlled by PWM signal, and logic-level signal for enabling PM.
Those circuitry let you be confident in image and video quality, without flickering.

### Short coolstory of Kisosvet

Long time ago in far-far country called Ukraine i was sitting and thinking about making some videolight for shooting video to my Youtube channel, and i made Kisosvet version 1.

It has linear current regulation by using two big n-channel mosfets(with reserve) and simple voltage dividers at mosfet gates.
Upper arm of voltage divider is a potentiometer.
Gate voltage changes by changing voltage divider ratio...simply by rotating potentiometer knob)
There were two 10W LED's(WW + NW), and simple cirucitry including diode isolation of gate voltage dividers, and fan control circuit with NTC resistor as temperature sensor.
It was enough good...but not perfect
Once upon a time i connected Kisosvet V1 to 19V notebook PSU...and potentiometers knobs were set to maximum...
LED's were corrupted by overcurrent(

I decided to develop new Kisosvet, without those shortcomings.

**So i developed Kisosvet V2**

![Selfie with prototype](https://pp.vk.me/c837528/v837528061/6e18/Av2EDh5ELE0.jpg)
                                            
**Selfie with prototype^**

## Main functionality:

- 16-bit PWM brightness regulation, without any flickering
- Color temperature regulation, and white color calibration
- Different LED types for full spectre(WW + NW or WW + CW for example)
- Flickering-free power modules and control circuitry schemati
- Step-down based power modules, wich can work at voltage up to 35V - in car, at home, everywhere with 3S(or more) lithium battery pack.
- STM32 microcontroller as a "brain"
- ESP8266 for networking functionality
- DS18B20 as a temperature sensor for fan control logic
- Temperature & fan control with overheat protection
- Energy efficiency:each PM can be switched on\off, fan on\off + fan PWM, sleep\standby modes for main chips.
- Network control by web-interface or android application
- Wake-up from internal li-ion battery, and power on external PSU - perfect for use wih ATX PSU by pulling down PS_ON pin.
- Measuring power supply\main battery voltage - you exactly know when battery low.


### Coolstory part two
Firstly, i ordered cheap(for testing purposes) 10W LED.
And i had MP1584 step-down modules, which were ordered earlier for my electronics projects.
I decided that i can use one MP1584 module for one 10W LED - and i was right, it worked perfectly)
After that, i needed some way to change output voltage of step-down module.
Of course for using microcontroller)
Most microcontrollers can give only PWM signal, DAC availble only on more expensive chips.
So...output voltage must be controlled by PWM signal.
Solution came to me from my previous project - shunt voltage in negative feedback voltage divider, by some transistor with linear transfer characteristic.
I made a circuit with BC547 NPN-BJT as a voltage follower, and modified step-down board(removed few resistors).
Two-stage Low-pass filter converts PWM signal into DC voltage, then DC voltage comes to BC547 base, by this transistor opens proportionally to PWM value)

But, i needed 16-bit PWM to satisfate my perfectionism. Typical atmega328 microcontroller(used in Arduino boards) has only two 16-bit channels, of course with low frequncy.I decided to use STM32.