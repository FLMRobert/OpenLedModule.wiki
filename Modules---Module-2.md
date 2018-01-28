# Module 2 Overview

![Module 2 Schematic](https://github.com/FLMRobert/OpenLedModule/blob/master/Module2/Images/OpenLedModule02_Schematic.png)
![Module 2 PCB](https://github.com/FLMRobert/OpenLedModule/blob/master/Module2/Images/OpenLedModule02_Prototype01.JPG)
![Module 2 Assembled](https://github.com/FLMRobert/OpenLedModule/blob/master/Module2/Images/OpenLedModule02_PrototypeBestueckt01.JPG )  

_Module 2: schematic, circuit board and assembled module_ 

The idea for Module 2 was to use it for standard LED lamp projects. The module can be used for creating a LED lamp that replaces two 60 W light bulb (i.e. a "standard ceiling light") or to replace four 60 W light bulbs (i.e. the "standard living room ceiling light").

Module 2 is designed to work with a constant current source of 350 mA or 700 mA.

Using a 350 mA current source corresponds ot the "two 60 W light bulb" mode: With a 350 mA current source, you need to chain Module 2 five times in order to get the correct electrical current per LED.

Using a 700 mA current source corresponds ot the "four 60 W light bulbs" mode: With a 700 mA current source, you need to chain Module 2 sevent times in order to get the correct electrical current per LED.

You should stick to these recommendations in order to not destroy the LEDs.

## LED
* [Osram Duris E5 GW JDSTS2.EM](https://github.com/FLMRobert/OpenLedModule/wiki/LEDs-OSRAM-Duris-E5)

## Bill of Material
Quantity | Image | Name | Manufacturer ID | PCB ID | Description | Supplier | Cost | Total Cost
--- | --- | --- | --- | --- | --- | --- | --- | ---
8 | ![SMD LED](https://github.com/FLMRobert/OpenLedModule/blob/master/Module1/Images/SMDLED_icon.png) | SMD LED | GW JDSTS2.EM | D1 - D4 | Osram DURIS E5, 4000K | [led1.de](https://www.led1.de/shop/osram-duris-e5-led-neutralweiss-4000k-gw-jdsts2em-hrht-xx55-1.html) | 0,53 € | 4,24 €
1 | ![SMD Resistor](https://github.com/FLMRobert/OpenLedModule/blob/master/Module2/Images/SMDResistor30_icon.png) | SMD Resistor | RC3216F300CS | R1 | e.g. Samsung, 1206, 30 Ohm, 0,25 W | [conrad.de](https://www.conrad.de/de/dickschicht-widerstand-30-smd-1206-025-w-1-100-ppm-samsung-electro-mechanics-rc3216f30r0cs-rc3216f300cs-1-st-435545.html) | 0,02 € | 0,02 €
2 | ![Pin Header](https://github.com/FLMRobert/OpenLedModule/blob/master/Module1/Images/PinHeader_icon.png) | Pin Header | PSS 254/2W | CONN1, CONN2 | Pin Header, 2 Pin, 90 degree | [reichelt.de](https://www.reichelt.de/Platinen-Steckverbinder/PSS-254-2W/3/index.html?ACTION=3&LA=446&ARTICLE=14908&GROUPID=7525&artnr=PSS+254%2F2W&SEARCH=PSS%2B254%252F2W&trstct=pos_0) | 0,02 € | 0,04 €

## Assembly Instructions

1. Clean the Module 2 circuit board
2. Fix the Module 2 circuit board e.g. on a piece of cardboard
3. Fix the Module 2 stencil on the piece of cardboard
4. Spread soldering paste accross the Module 2 stencil
5. Carefully lift the stencil from the Module 2 circuit board
6. Check whether the soldering paste was properly applied to the soldering pads
7. Use tweezers to place SMD resistor R1 on Module 2
8. Place the SMD LEDs D1 - D8 on Module 2. Make sure that the polarity of the LEDs is correct!
9. Carefully check the location of all SMD components
10. Solder Module 2 in a reflow soldering oven
11. Test the circuit board functionality
12. Turn Module 2 upside down and solder the pin headers CONN1 and CONN2 on the circuit board
13. Shorten the pin headers at the circuit board bottom with a wire cutter
14. Clean the circuit board
15. Test the circuit board functionality

## Module Applications
* [40FLATLED (LED Panel)](https://github.com/FLMRobert/OpenLedModule/wiki/Lamps-40FLATLED)
* [1MLED (LED Light Strip)](https://github.com/FLMRobert/OpenLedModule/wiki/Lamps-1MLED)