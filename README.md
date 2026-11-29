# Chillr
A mini cooler fan that you put on top your work desk, cool enough to chill up your body during summer!
![IRL build](assets/irlassembly_on.jpeg)
[Check out the demo vid!](https://youtu.be/vlBljjKqb_Y?si=Y1zP0Ot_xMXt4krr)

## Background
Knowing the fact that my room is not a suitable candidate to install an AC, due to it often leaks from heavy rain and I'm going to move out next year for uni so nobody will use this room again after I'm gone. There was a time in summer when my room temperature reached 34 degree, let alone my laptop also emits heat that makes my room HOTTER. As a person who can't survive in 30+ celcius degree, I decided to buy a fan with cooler that is SAID can cool my room. However, it's not that easy to maintain the temperature on my room since I need to constantly changed the ice pack everytime it melts while the cooling effect that is has couldn't make me feel more comfortable. Those reason has led me to think creatively by making a small desk cooler with peltier named Chillr! Although the capability is limited compared to conventional AC, but its enough to cool the area around my desk in my room.

## How to Use
Plug in your 24V 6A AC-DC adaptor to the electrical outlet, then plug the jack output to the built in DC jack socket. After that, turn on the cooler by switching the switch button on and the LED indicator is lit up. The fan and peltier should work directly after the switch is turned on, but the mist maker needs some seconds before it start vaporizing. 
**Pro tip: you can spray some perfumes and let it fill your whole room with fragrance!**

**Note:**
1. Make sure your switch is turned off before plug in the power supply jack.
2. If the switch LED indicator doesn't light up, please check again the wirings if the wires are solderes in the right place and the current is flowing through the switch.
3. The buck converters will emit heat approximately 40-50 degree celcius based on research (haven't conducted any experiment), if it exceeds 60 degree, please turn it off immediately to prevent it from overheating.
4. Don't use this cooler for more than 5 continuous hours as it may overheat.

## How it Works
Peltier's therrmoelectric uses electricity to push heat from one side of the device to the other, leaving the first side cold but hot on the other side. To dissipate the heat it emits, I use CPU heatsink fan for more efficiency. The ultrasonic mist maker uses high-frequency sound waves to break water into microscopic droplets. Therefore, this cooler can also be a humidifier when the climate is arid.

## Repository Structure
1. `/CAD` Contains the 3D design files in `.step` and `.f3d` format, provided cooler's parts and assembly.
2. `/assets` Contains project's images.
3. `/Schematic` Contains project's schematic
4. `BOM.csv` Contains bill of materials for this project

## Build Instructions
You need:
1. All the components in [BOM](BOM.csv)
2. Soldering iron
3. Solder
4. Sciscor
5. Insulation tape
6. 550 gram ish PLA filament (if you gonna print it yourself)
7. Screwdriver
8. Super glue

## Steps
1. Print all the 3d parts. Make sure that your printer is accurate because I set no tolerance for the clipping mechanism so it won't loose. I recommend to look for 3d print service that use bambulab H2S, it has insane accuracy.
2. Attach the peltier with heatsink on both side, cold heatsink tunnel on the written TEC12705 side and the back attach with hot heatsink. Make sure you spread the thermal paste before attaching it and then glue it with super glue.
3. Screw tight the fans using the screwdriver. Use M3 18 mm screw for 2 fans in the [box2](CAD/step/box2.step) part and 1 fan that is not screwed with heatsink (right side) in the [boxtop1](CAD/step/boxtop1.step) part. Use M3 25 mm screw to screw the fan with heatsink, put the heatsink below the [boxtop1](CAD/step/boxtop1.step), so the [boxtop1](CAD/step/boxtop1.step) stays in the middle of the fan and the heatsink. Leave it approximately 1 cm from the heatsink. It's best if you can put a screw rubber hole so the cold won't transfer to the 3d prints.
[Step 2 explanation](assets/screwingheatsink.jpeg)
4. Glue the foil isolator on the 3 sides of the cold heatsink, only those which is not attached with the peltier.
5. Cut the foam isolator with 3 mm width 4 mm length 5 cm height 2 pieces and 3 mm width 4 mm height 4.6 cm heigth 1 piece. Attach it to the peltier space on the main [box](CAD/step/box.step). Don't let the peltier touch the 3d prints.
6. Attach the DC jack socket into the 8.2 mm hole and attach the KCD3 switch on [box2](CAD/step/box2.step).
7. Do the wirings according to this [schematics](Schematic/CoolerSchematic.png). For the XL4005 I stick it to the wall and I also tape the wires to the walls, but its optional only for the sake of looking neater. 
8. Before you turn on the device, check again all the wirings. 
9. You're done with everything!!

**Note:**
1. I suggest you to check the system with multimeter everytime you finish soldering wires, just making sure that you solder it correctly to minimalize errors in the future. 
2. Don't forget to set the voltage to 12V on both 2 buck converters before you solder it to the components. I set the XL4016E1 to 11.5V so the converter won't work have to work so hard hihi.
3. Use 18 AWG cables for power supply DC jack to the switch and switch to converters. 
4. For screws you need 12 pieces 18 mm and 4 pieces 25 mm

## Project Design Showcase

### IRL Build
![irl assembly](assets/irlassembly.jpeg)
![irl assembly](assets/irlassembly_on.jpeg)
![power system](assets/powersystem.jpeg)
Files on [assets](assets)

### Schematic
![schematic](Schematic/CoolerSchematic.png)
Files on [Schematic](Schematic/CoolerSchematic.png)

### 3D Models
![3d](assets/3d_assembly1.png)
![3d](assets/3d_assembly2.png)
Files on [CAD](CAD)

## LLM Usage Disclosure

I used Claude and ChatGPT merely to look for components, seeking advices, and ask them if I'm not sure about a certain thing.