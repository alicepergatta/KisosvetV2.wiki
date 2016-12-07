#  FAQ

### Glossary

**LED** - Lighting-emitting diode

**PM** - Power module(DC-DC converter + low-pass filter based control cirucit)

**CLI** - command-line interface

**LDO** - low-dropout(LDO regulator)

**NW** - neutral white(LED)

**WW** - warm white(LED)

**CW** - cold white(LED)

**PSU** - power supply unit

**PWM** - pulse width modulation

**NPN-BJT** - NPN bipolar junction transistor

**step-down** - DC-DC converter type wich lowers voltage (aka buck-converter)

**step-up** - DC-DC converter type wich increases voltage (aka boost-converter)

**SEPIC** - DC-DC converter type which can work as step-up and step-up converter, output voltage is stable independently of input voltage(it can be lower either higher of voltage we need)


### Typical questions

**Q**: Can i build own Kisosvet but with different LED's and PM's?

**A**: Yes! You just need to reconfigure hardware initialization(manually or in STM32CubeMX) add variables for new LED's\PM's, and if your LED's are less or more powerful - you need to change PM's circuitry(replace DC-DC converter for different type, or maximum power)
If you want much bigger LED quantity - you need more powerful microcontrollers, with more timers and more pins.

**Q**: Which DC-DC type converters can be used for PM's?

**A**:  You can use step-up, step-down, and even SEPIC.
Almost all DC-DC converters have same negative feedback voltage control.
Control circuitry, which i made in Kisosvet suitable for any DC-DC converters with negative feedback voltage control)
(maybe you will need rewrite PWM values calculation, it can be inverted)

**Q**: Which LED types can i use?

**A**: Any) It depends on power modules circuitry(DC-DC converter type), and cooling possibilities(heatsink, fan, and thermal grease).

**Q**: How can you describe a typical Kisosvet build configuration?

**A**: I prefear 10W 12V LED's, 4 pieces placed in chess order(like subpixels). This allows me to use lithium battery pack and typical ATX PSU. Also, i made a 10W PM circuit(see schematic) based on cheap step-down converter.
Despite it's cheapness - it's enough powerfull for 10W LED)

### Hardware question

**Q**: Tell me a part list for making Kisosvet V2 in typical(your) configuration?

**A**: You will need a:
- MP1584 step-down board 4 pcs.
- N-channel mosfets logic level, for example IRLML0060
- BC547 NPN-BJT 4 pcs.
- 10W 12V LED's 4 pcs.
- Ceramic capacitor(10V):0,1 uf, 1 uf, 10 uf
- Resistors, see chematic
- Heatsink and fan
- Thermal grease
- STM32F103C8T6 board
- ESP8266 ESP-12 board
- Wires, flux, solder, heatshrink etc.
- Linear regilators or step-down boards
- TP4056 board
- Litle li-ion battery for "waking up"
- Materials for case
- Screws, nuts.

You can get all materials from aliexpress\ebay\gearbest, some materials better and easier to get from local hardware store.
Or from own supplies)
Also you need tools like ST-link V2, USB-TTL converter, soldering iron, multimeter, oscillosope(if you wish measure something else), taps, drill bits, drill, dremel-like rotary tool, sandpaper.

**Q**: I'm using different power module or different anything, and in my opinion your low-pass filter component values are incorrect or i want to use different values.
What can i do?

**A**: See schematic, in PM schematic page there is a note with formulas you need.
Also, you can google online calculators.

**Q**: I want to build a typical Kisosvet V2, what heatsink you can recomend?

**A**: I used old CPU coolers(without heat pipes), they compact enough and have big flatness(instead of present-day coolers).So LED's are mounted on flatness, which earlier was contacted with CPU.
Don't forget to clean and lubricate fan!

**Q**: Where should i place temperature sensor?

**A**: Not in your butt, obviously. Near LED's, maximum closely.

**Q**: How should i make ground wiring?

**A**: Star grounding


### Software



### Android application

**Q**:When it will be availible?

**A**: Коли рак на горі свисне, а так то when i will write networking code for ESP8266 and make normal CLI for UART, and my personal Android-developer-chan will get API.
