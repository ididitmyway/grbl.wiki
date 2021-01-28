# Hello
Welcome to the Eggbot grbl wiki!

As far as I know in the moment. It should very Easy. This Git is currently in Progress.
This is a Fork and I will made changes. 
You can Identify my changes with the comment //Ben

You can get the latest Version of grbl currently here -> https://github.com/gnea/grbl

# Me
www.ididitmyway.de

## Materials.
I use an Arduino. 
A CNC Shield V3
Polulu Drivers, you can use any driver you like.

You can go to thingiverse and use any Eggbot design you like. 

## Eggbot Elektronic Sheet Paper
![Eggbot Sheet](https://github.com/ididitmyway/grbl/blob/master/doc/CNCShield.png?raw=true)
I use the DRV8824 Stepper driver -> Current Limit = VREF x 2.
You have to calibrate your drivers, otherwise bad things can happen, trust me I tried! :-D
You can Find anything you need to know here, but in short, you take the max Ampere value, that is printed on your Stepper, in my case 2A and 2.5A, and divide it in my case by 2. This Voltage have to be mesured from Potentiometer to ground, as you can see in the Picture VREF abouve.
-> https://www.pololu.com/product/2133
A4988
-> https://www.pololu.com/product/1182

## Eggbot Design Files at Thingiverse
https://www.thingiverse.com/ben_3d/collections/eggbot

## Extra Links (FYI)

https://github.com/cprezzi/grbl-servo
https://www.diymachines.co.uk/arduino-cnc-drawing-machine
https://blog.protoneer.co.nz/arduino-cnc-shield/#ExtraReading
https://www.omc-stepperonline.com/nema-17-bipolar-59ncm-84oz-in-2a-42x48mm-4-wires-w-1m-cable-and-connector.html?search=17hs19-2004s1
Build Your Own CNC Machine – By James Floyd Kelly and P. Hood-Daniel
CNC Machining Handbook: Building, Programming, and Implementation– By Alan Overby
Pololu Stepper Motor Drivers – http://www.pololu.com/catalog/category/120
Pololu FQA covering how to connect stepper motors – http://www.pololu.com/catalog/product/1182/faqs
GRBL Wiki including upload, setup and running – https://github.com/grbl/grbl/wiki/_pages
GRBL Supported G-Codes – www.shapeoko.com/wiki/index.php/Grbl