# Module 1 Overview

![Module 1 Schematic](https://github.com/FLMRobert/OpenLedModule/blob/master/Module1/Images/OpenLedModule01_Schematic.png)
![Module 1 PCB](https://github.com/FLMRobert/OpenLedModule/blob/master/Module1/Images/OpenLedModule01_Prototype02.jpg)
![Module 1 Assembled](https://github.com/FLMRobert/OpenLedModule/blob/master/Module1/Images/OpenLedModule01_PrototypeBestueckt02.jpg) 

_Module 1: schematic, circuit board and assembled module_ 

The idea behind Module 1 was to use it for workshops where you can learn how to build your own LED lamp by using a reflow soldering oven. So Module 1 is a good starting point if you want to build your first LED lamp.

Of course you can also use Module 1 for building your very personal torch light if you want.

Module 1 is designed to work with battery power (6 AA rechargeable batteries). You need to chain Module 1 three times in order to get the correct electrical current per LED.

Don't use less than three modules, otherwise you will destroy the LEDs. Don't use more than three modules, ortherwise your LEDs will remain dark. Use three of them. Really. It's true.

## LED
* [Osram Duris E5 GW JDSTS2.EM](https://github.com/FLMRobert/OpenLedModule/wiki/LEDs-OSRAM-Duris-E5)

## Bill of Material

Quantity | Image | Name | Manufacturer ID | PCB ID | Description | Supplier | Cost | Total Cost
--- | --- | --- | --- | --- | --- | --- | --- | ---
4 | ![SMD LED](https://github.com/FLMRobert/OpenLedModule/blob/master/Module1/Images/SMDLED_icon.png) | SMD LED | GW JDSTS2.EM | D1 - D4 | Osram DURIS E5, 4000K | [led1.de](https://www.led1.de/shop/osram-duris-e5-led-neutralweiss-4000k-gw-jdsts2em-hrht-xx55-1.html) | 0,53 € | 2,12 €
2 | ![SMD Resistor](https://github.com/FLMRobert/OpenLedModule/blob/master/Module1/Images/SMDResistor15_icon.png) | SMD Resistor | RC3216F150CS | R1, R2 | e.g. Samsung, 1206, 15 Ohm, 0,25 W | [conrad.de](https://www.conrad.de/de/dickschicht-widerstand-15-smd-1206-025-w-1-100-ppm-samsung-electro-mechanics-rc3216f15r0cs-rc3216f150cs-1-st-433955.html) | 0,02 € | 0,04 €
2 | ![Pin Header](https://github.com/FLMRobert/OpenLedModule/blob/master/Module1/Images/PinHeader_icon.png) | Pin Header | PSS 254/2W | CONN1, CONN2 | Pin Header, 2 Pin, 90 degree | [reichelt.de](https://www.reichelt.de/Platinen-Steckverbinder/PSS-254-2W/3/index.html?ACTION=3&LA=446&ARTICLE=14908&GROUPID=7525&artnr=PSS+254%2F2W&SEARCH=PSS%2B254%252F2W&trstct=pos_0) | 0,02 € | 0,04 €

## Assembly Instructions

1. Clean the Module 1 circuit board
2. Fix the Module 1 circuit board e.g. on a piece of cardboard
3. Fix the Module 1 stencil on the piece of cardboard
4. Spread soldering paste accross the Module 1 stencil
5. Carefully lift the stencil from the Module 1 circuit board
6. Check whether the soldering paste was properly applied to the soldering pads
7. Use tweezers to place SMD resistors R1 and R2 on Module 1
8. Place the SMD LEDs D1 - D4 on Module 1. Make sure that the polarity of the LED is correct!
9. Carefully check the location of all SMD components
10. Solder Module 1 in a reflow soldering oven
11. Test the circuit board functionality
12. Turn Module 1 upside down and solder the pin headers CONN1 and CONN2 on the circuit board
13. Shorten the pin headers at the circuit board bottom with a wire cutter
14. Clean the circuit board
15. Test the circuit board functionality

## Module Applications
* [25CMLED (LED Battery Torch Light)](https://github.com/FLMRobert/OpenLedModule/wiki/Lamps-25CMLED)
