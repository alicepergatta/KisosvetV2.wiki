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

There is also encoders, buttons - for manual control, and status LED's.