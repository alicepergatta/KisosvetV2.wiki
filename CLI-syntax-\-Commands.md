# Kisosvet V2 commands

Commands and their syntax are placed in this page.

## Parameters control Commands

### LED - change LED's parameters
    LED lednum ledstate ledpwmvalue

**LED** - command itself

**lednum** - which led('s) parameters we want change.

Availible values:

* ALL - all LED's

* number - any number that corresponds to existing LED


**ledstate** - ON\OFF led('s)

Availible values:

* ON - turn on

* OFF - turn off

* NC - not change state


**ledpwmvalue** - brightness value, 16-bit value which will be converted into PWM value according to calibration values for each LED.

Availible values:

* number - number from 0 to 65535

* MIN - minimum value which results in very low brightness

* MAX - almost maximum value

* +number - number can be from 1 to 4, this increments current value for 10, 100, 1000, or 10 000

* -number - number can be from 1 to 4, this decrements current value for 10, 100, 1000, or 10 000

**Warning**: You cant skip previous arguments, you need to keep argument placing.


Syntax example:

`LED ALL ON MAX` - turn on all led's, set all led's brightness to maximum

`LED ALL NC MAX` - led's state not changed(which were off - stay turned off, and so on), set all led's brightness to maximum

`LED 1 1` - just turn on LED number 1

`LED 1 0` - just turn off LED number 1

`LED 1 NC -3` - not change LED 1 state, decrement brightness for 1000

**Command reply:** if all values are correct, command execute requested action and answer is OK.
Otherwise, you will get error description.


### PSU - turn on\off external PSU
    PSU psustate

**PSU** - command itself

**psustate** - on or off

Availible values:

* ON - turn on

* OFF - turn off

**Warning**: You cant skip previous arguments, you need to keep argument placing.

**Warning**: fanpwm value is inverted, so 1 = maximum and 255 = minumum RPM

Syntax example:

`PSU ON` - turn on PSU

`PSU OFF` - turn off PSU

**Command reply:** if all values are correct, command execute requested action and answer is OK.
Otherwise, you will get error description.


### FAN - control cooling FAN
    FAN fanstate fanpwm

**FAN** - command itself

**fanstate** - on or off

**fanpwm** - PWM value which controls RPM

Availible **fanstate** values:

* ON - turn on

* OFF - turn off

Availible **fanpwm** values:

* number - from 0 to 255

* MIN - min value

* MAX - max value


**Warning**: You cant skip previous arguments, you need to keep argument placing.

**Warning**: fanpwm value is inverted, so 1 = maximum and 255 = minumum RPM

Syntax example:

`FAN ON` - turn on fan

`FAN OFF` - turn off fan

`FAN ON 1` - turn on fan, set maximum value

`FAN ON 255` - turn on fan, set minimum value

**Command reply:** if all values are correct, command execute requested action and answer is FAN has turned ON(OFF).
Otherwise, you will get error description.

### statleds - control status LED's
    statleds lednum ledstate

**statleds** - command itself

**lednum** - status LED number

**ledstate** - on or off

Availible **lednum** values:

* number - number which corresponds to existing led

Availible **ledstate** values:

* 1 - turn on

* 0 - turn off

**Warning**: You cant skip previous arguments, you need to keep argument placing.

Syntax example:

`statleds 1 1` - turn led #1 on

`statleds 1 0` - turn led #1 off

**Command reply:** currently command does'nt have reply