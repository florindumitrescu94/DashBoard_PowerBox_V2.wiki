# Project description
## Abstract 

This project was born out of the need to automate my astrophotography sessions. 
At the end of the night, I did not want to leave everything running (mount, dew heaters, camera, etc) and have them shut down as soon as the sequence in NINA ends. 

  This would require an ASCOM connected power box, capable of switching power outputs on and off and control two PWM outputs for my dew heaters. 
  I also wanted to be able to remotely monitor outside temperature and humidity, as well as the power usage of my setup. 
  Lastly, since I would already get the outside temperature and dew point, I wanted to also automate the power delivery to my dew heaters by monitoring their temperature and adjusting the power automatically, so that the dew heaters stay just a few degrees above the dew point.
  
  I have built this device around an Arduino Nano board, since it is easy to source, has a low price point and has an adequate number of GPIO pins, both digital and analog. 
  
## Requirements 

If you want to follow these instructions and create your own power box, you will need some skills and knowledge, in order to build and/or alter it to your needs. 

  -Reading schematics  
  -Soldering
  -PCB Etching and drilling (if diy)
  -3D printing (if diy)
  -Circuit measurements and diagnostics
  -Software debugging
  -Arduino programming
  -C# (if you wish to modify the driver)

You will also need the following tools: 

  -Soldering iron
  -3D printer (if you wish to build the box from the models provided)
  -Laser printer, transfer paper, etching solution and dremmel tool (if you wish to make the PCB yourself)
  -ESD safe tweezers
  -Flush cutter
  -Hobby knife or box cutter
  -Electronics vise (usefull to have)
  -Pliers 
  -Drill and drillbits
