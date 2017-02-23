# Schematic

## Block-scheme

This picture shows interaction of Kisosvet V2 components:

![Block-scheme](https://github.com/alicepergatta/KisosvetV2/blob/master/png-schematic/block-scheme.png)

Main module is **STM32**-based board, it connects to everything.It's a Kisosvet V2 "Brain".
Networking functionality provided by ESP8266, it connects with STM32 through USART.

**STM32** and ESP8266 exchanging data and commands, while user request some action using web-interface or android app.

 **ESP8266** send commands to STM32, and STM32 send status data and command answers to ESP8266.

**STM32** generates PWM signal for each PM, and set-up GPIO outputs to LOW or HIGH for enabling PM's.
**DS18B20** sends temperature to STM32, for fan control and overheat protection.Fan gets PWM signal for speed control.
**TP4056** charges internal backup battery, which used for waking up Kisosbet.

There is also encoders, buttons and status LED's - for manual control.

## Power Modules

![Power Module](https://github.com/alicepergatta/KisosvetV2/blob/master/png-schematic/Power%20Module.png)

**Power Module** consists of DC-DC converter and control circuitry.

**DC-DC** converter can be buck, boost, or even SEPIC - almost 100% of them use negative feedback to control output voltage.

**IC's** usually have **FB** pin, which connected to output voltage divider, so by changing voltage on that pin - we can change output voltage.
Digital resistors are not cheapest and accessible solution, so i developed circuit which based on low-pass filter and voltage follower: low-pass filter transforms PWM signal into DC voltage with amplitude proportional to PWM duty-cycle, and this DC voltage goes to NPN-BJT which opens and shunts **FB** pin voltage to ground.
I used **NPN-BJT** because of linear transfer characteristic and accessibility)

To turn off\on **DC-DC** we need another pin, called **EN**.
By applying logical level to it - we can turn voltage on and off.
Usually, in finished modules, there is a pull-up resistor - it pulls **EN** pin to input voltage, we need to remove it.
That resistor is a part of voltage divider, but we can leave lower resistor.
After checking datasheet for your **DC-DC** chip(is logic 1 will be enough? Is it safe?), we can connect **EN** to microcontroller's GPIO pin.
