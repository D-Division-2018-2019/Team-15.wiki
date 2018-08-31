# Introduction
With the advancement of science and technology, standards of war have also advanced. All countries have their own missiles and consequently they have missile launchers, which arouses children's interest in this field and they also want to have a model of a missile launcher. It also helps as a visual aid to teach school and college students.

# Existing solutions to the given problem

Some of the existing solutions to the given problem are mentioned below:

## Squash Ball Machine [1]
Squash ball machine is a device that can launch squash balls at different angles. It can also launch balls at different speeds. It is used by squash players for their training.
![Squash ball machine](http://www.cz-squash.net/wp-content/uploads/2015/04/15-04-22-ball-squash-machine-02-800-400.jpg) [2]

                                             Fig.1-Squash Ball Machine

## MZKT-6922 [3]
It is a Russian 6X6 transporter erector launcher.
![MZKT-6922](http://www.ausairpower.net/PVO-SV/Buk-M2E-MZKT-6922-TELAR-1S.jpg)

                                      Fig.2- MZKT-6922 [4]

## Ping Pong Ball Launcher
These launchers use motors to launch ping pong balls at great speeds. They are either in form of a big machine or in form of a gun.
![Ping pong launcher](http://www.glendongood.com/wp-content/uploads/2013/03/ping.pong_.launcher.slider.jpg)

                               Fig.3- Ping Pong Ball launcher [5]


# DIY Projects :robot: 

1. Wirelessly controlled robot- https://www.instructables.com/id/Wirelessly-Control-A-Robot-Using-Arduino-and-RF-Mo [6]

![Remote controlled robot](https://cdn.instructables.com/FPA/HMY2/HMVJ9LD6/FPAHMY2HMVJ9LD6.LARGE.jpg) 

                                  Fig.4-Remote Controlled Robot [7]

This rover uses an Arduino chip and can be controlled wirelessly.

2. Military missile launcher made out of cardboard- https://www.youtube.com/watch?v=FLeVqeZHerE [8]
In this video a missile launcher is made out of cardboard pieces. This model is in the shape of a truck and can launch several missiles.

3. Anti-aircraft missile launcher- https://www.youtube.com/watch?v=P2BN2kDD0fI [9]
A stationary missile launcher is made in DIY video, using a wood block as its base. It works on 2.4 GHz 3 channels wireless module.


4. Automatic missile launcher angle controller- https://www.engineersgarage.com/contribution/automatic-missile-launcher-angle-controller  [10]

#### Circuit description:
The circuit is built using micro controller AT89C52, stepper motor driver chip ULN2003, LCD and few additional components like push buttons, crystal, capacitors, resistors etc.

·  Three push buttons are connected to port P1 pins P1.0 to P1.2 as shown. When push button is pressed, the pin is connected to ground so it will get logic 0 input when switch is pressed

·  Port P3 pins P3.4 – P3.7 drives stepper motor through ULN2003 chip. These pins are connected to inputs of ULN and outputs of ULN are connected to motor coil terminals. Because its 4 pol unipolar motor it has 4 input terminals.

·  The common terminal of ULN and two common terminals of stepper motor are connected to supply as shown

·  Port P0 drives data bus D0 – D7 of LCD. Two control pins Rs and En of LCD are connected with port P2 pins P2.7 and P2.6 respectively. Third control pin RW is connected to ground to make LCD write always enable

·  One pot is used to vary the brightness of LCD. Its sliding terminal is connected to Vee pin of LCD to provide it variable voltage. Other two fixed terminals of pot are connected with Vcc and Gnd

·  A 12 MHz crystal is connected between crystal input terminals XTAL1 and XTAL2 to provide basic clock signal to micro controller for all its internal operation. Two 33 pF capacitors are connected with crystal as shown for biasing and stability

#### Circuit operation of angle controller

·   When the circuit power is switched ON, the stepper motor is at rest. This missile (mounted to the shaft of motor) position is marked as 0o or reference. 

·   The message is displayed on LCD as “Set target angle” and the circuit prompts user to enter desire missile launching angle. The user has to set the angle by pressing inc angle / dec angle push buttons

·   Each time when user presses inc angle or dec angle push buttons, the angle is incremented or decremented by 10o and it is displayed on LCD

·  Once desire angle is set, the user has to press rotate missile button. As the user presses this button, the micro controller starts sending pulses to motor to rotate it clockwise or anticlockwise. Also the set angle is displayed on LCD as “Target angle is set to XXo”

·  The micro controller calculates desired number of pulses to be given to motor to rotate it to exact degree of angle. If the new set angle is greater than previous angle of motor than motor rotates CW and vice versa

·  Motor stops rotating when micro controller stops applying pulses and it reaches the desired angle.

5. Mini missile launcher DIY- https://www.instructables.com/id/Make-a-Mini-Missile-Launcher [11]

6. Paper rocket launcher- https://www.instructables.com/id/100-Yard-Paper-Rocket-Launcher [12]
![Paper rocket launcher](https://cdn.instructables.com/FZ3/E04R/GYQFMVYZ/FZ3E04RGYQFMVYZ.LARGE.jpg) 

                                                    Fig.2- Paper Rocket Launcher [13]

Here a paper rocket is made which is launched by using compressed air. It uses valves and batteries.

7. Automatic missile launcher with UDM radar- https://www.engineersgarage.com/contribution/automatic-missile-launcher-udm-radar [14]
This model automatically launches missiles as soon as it detects any object in its range. It uses radar to detect objects

8. how to make coca cola spy gun - https://www.youtube.com/watch?v=1FeMYcCk_t8 [15]
  In this video a gun is made which uses launching mechanism to shoot the projectiles.

9. Making an iron man missile launcher - https://www.youtube.com/watch?v=GabCkxm9_FE&t=1s [16]
  In this video a handheld missile launcher is made using spring mechanism.

10. Making a water rocket launcher- https://makezine.com/projects/water-rocket-launcher [17]
Here, a water powered rocket is made from household items. 

11. Make a mini missile launcher- https://www.youtube.com/watch?v=YOhpduBL_Bo [18]
In this video a missile launcher is made which works on the principle of pistons

12. Bluetooth controlled robot with wireless spy camera- https://www.instructables.com/id/Bluetooth-Controlled-Robot-With-Spy-Wireless-Camer [19]

![Bluetooth robot](https://cdn.instructables.com/FEU/OTB6/IPJZO92S/FEUOTB6IPJZO92S.LARGE.jpg)

                                            Fig.3- A Robot Controlled Wirelessly via Bluetooth [20]

In this project a robot is made which works wirelessly on Bluetooth and gives live feed through cameras.

![Schematics](https://cdn.instructables.com/F30/PDUU/IPK1Q37H/F30PDUUIPK1Q37H.LARGE.jpg) 

                                             Fig.4- Schematics of the above mentioned robot  [21]

### Schematics
As shown in the figure,we have connected two Dc Motors in parallel combination for turning the robot. For turning to right. left side Motors will be on and for turning left. right side motors will be on.
connect ultrasonic sensor vcc pin to digital pin 12 
trigger to pin 8
echo to pin 9.
connect tx of arduino to rx of Bluetooth module and rx of arduino to tx of Bluetooth module.
During uploading the program disconnect Bluetooth module.
as shown in figure for running Dc Motors supply external 12v power supply.
for arduino you can use regulated 5v 

13. Model rocket launcher controller- https://www.instructables.com/id/Model-Rocket-Launch-Controller/ [22]
![missile launcher controller](https://cdn.instructables.com/FHQ/GN7A/FTY4CHCN/FHQGN7AFTY4CHCN.LARGE.jpg)

                                            Fig.5- A Controller for a Missile Launcher [23]

In this project a controller is made for a miniature missile launcher.

14. Use a wireless keyboard to control a missile launcher- http://www.raspberry-pi-geek.com/Archive/2016/15/Use-a-wireless-keyboard-to-control-a-mobile-missile-launcher [24]

![Missile launcher](http://www.raspberry-pi-geek.com/var/rpi/storage/images/archive/2016/15/use-a-wireless-keyboard-to-control-a-mobile-missile-launcher/figure-1/21780-1-eng-US/Figure-1_lightbox.png)

       Fig.6- Missile Launcher which can be controlled using a keyboard [25]

In this project a controller is made to control the missile launcher. Raspberry pi is used to control its working.

15. Model rocket launch controller- https://www.electroschematics.com/9983/model-rocket-launch-controller/ [26]

#### Circuit description
Initially, when 12VDC supply is fed to the circuit, the green indicator (LED1) lights up to signal that input power is of right polarity and the battery is healthy. When the key lock switch (S1) is turned to position 1 (from its off position), input dc supply is extended to only some parts of the circuit. Now it is possible to do a continuity test by depressing the continuity test push button switch (S2). If the connected igniter is okay, then the yellow indicator (LED2) lights up. Moving S1 to position 2 will “arm” the launch controller. This condition is indicated by the red indicator (LED3). What’s next? If you are ready, just lift the launch switch (S3) cover and flip the switch to the up position. Yes, the rocket flight begins!

# Mechanisms

## Rocket launcher interface
The mechanism can be understood by referring to this [file](https://patentimages.storage.googleapis.com/71/92/26/50672b007515a9/USH405.pdf) [27]

## Launch Tube Antenna
An antenna mounted within a missile launch tube which acts as a communican link between the launcher and the missile. The launch tube is made of fiberglass with a metallic conductor embedded therein to provide radio frequency radiation. The antenna is in the form of a helical conductor and provides radiation in the tube's axial direction. [28]
For further reading, [read this file](https://patentimages.storage.googleapis.com/8e/d5/85/4423bab8a5a686/US4137819.pdf) [29]

# Table of components\parts: :wrench: 

S. No. | Components or parts used| Mechanism| Links
-------|-------------------------|--------------------------------------|-----------
1|Wheels/Belts/Hybrid| Rolling function of wheels and moving belts help in the motion of the launcher|
2|Retractable side support| Absorb recoil and keep the vehicle stable after launching the missile|
3|10000 mAH power bank| Provides battery backup|
4|Arduino uno chip| Arduino is a microcontroller kit that can be used to control various devices| https://www.elprocus.com/arduino-basics-and-design/ [30]
6|Proximity sensors| It works by creating an electromagnetic field and detecting disturbances| https://en.wikipedia.org/wiki/Proximity_sensor [31] 
9|Chassis| Holds the vehicle parts together|
11|Stepper motor| It works on the principle of electromagnetism and moves in steps rather than moving continuously| http://www.wikiforu.com/2011/11/stepper-motor-construction-working-and.html [32]
12|Connecting wire| Connect the circuits to the relevant parts|
13|Arduino IDE| Used to program the Arduino chip| https://www.arduino.cc/en/Main/Software [33]
14|Solder| Soldering is a process of joining metals or wires by using a metal of a low melting point |http://metalworkinginfo.blogspot.com/p/principles-and-techniques-in-soldering.html [34]
15|LED screen| LED screens are made by arranging a series of LED lights very closely|
16|Switches| It controls the circuits by opening and closing the circuits when needed|
17|Breadboard| It is a construction base on which connections can be made|
18|DC motors| It works on the principle that current carrying conductors experience motion inside a magnetic field|https://www.electricaleasy.com/2014/01/basic-working-of-dc-motor.html [35]
19|RF Modules| It has a RF transmitter and receiver which helps for wireless communication|https://www.electronicshub.org/wireless-transmitter-and-receiver-using-rf-modules [36]

# Description of components used

## Arduino Uno [37]

Arduino is one of the most widely used microcontroller chips and kits. Arduino boards have sets of digital and analogue input and output pins. These microcontrollers can be programmed for several purposes.

![Arduino chip](https://upload.wikimedia.org/wikipedia/commons/3/38/Arduino_Uno_-_R3.jpg)

                      Fig.7- Arduino Uno SMD R3 [38]

##  Proximity Sensor [39]

Proximity sensor emits an electromagnetic field and detects any disturbance in the field to check for obstacles nearby. The maximum distance that this sensor can detect is defined "nominal range". Some sensors have adjustments of the nominal range or means to report a graduated detection distance. Some know these processes as "thermosensation". 
![Proximity sensor](https://upload.wikimedia.org/wikipedia/commons/2/27/Sharp_GP2Y0A21YK_IR_proximity_sensor_cropped.jpg)

                                                 Fig.8- Infrared Proximity Sensor [40]

##  Servo motor [41]

A servo motor is a device which can push or rotate an object. If you want to target at some specific angles or distance, 
then you use servo motor in missile launcher.this motor is run through servo mechanism. We can get a very high torque servo motor in a small and light weight packages.
Due to these functions of motors, they are being used in many applications like toy car, RC helicopters and planes, Robotics, Machine etc.

![Servo motor](https://www.hiwin.com/images/100w_r_large.jpg)

                                            Fig.9- Servo Motor [42]

##  DC motor [43]

A DC motor is a device that converts electrical energy into mechanical energy.
It is of vital importance for the industry today and is also important for engineers to look into the working principle of DC motor.It runs on direct current power. It works on the principle of electromagnetism.
It consists of a current carrying coil which rotates under the influence of an electromagnetic field.

![DC Motor](http://slideplayer.com/slide/5977324/20/images/5/a+Description+of+DC+motor+components.jpg)

                                                 Fig.10- Parts of a DC Motor [44]

## LCD display [45]
 LCD screen is an electronic module. It uses liquid crystal to display visual images. 

### Important codes
S.No.| Hex code| Command
-----|---------|--------
1.|01| Clear display
2.|02|Return home
3.|04|Shift cursor to left
4.|06|Shift cursor to right
5.|05|Shift display right
6.|07|Shift display left
7.|08|Display off, cursor off
8.|0A|Display off, cursor on
9.|0C|Display on, cursor off
10.|0E|Display on, cursor blinking
11.|0E|Display on, cursor blinking
12.|10|Shift cursor position to left
13.|14|Shift cursor position to right
14.|18|Shift the entire display to left
15.|1C|Shift the entire display to right
16.|80|Force cursor to beginning (first line)
17.|c0|Force cursor to beginning (second line)
18.|38|2 lines and 5X7 matrix

# Market Solutions Available 👍 👎 
The solutions available in market right now are as follows:

1. https://www.amazon.in/Toxso-Model-Launcher-Tactical-Missile/dp/B011DXZT0S/ref=sr_1_8?ie=UTF8&qid=1535458450&sr=8-8&keywords=missile+launcher  [46]

It is a 1/72 scale model of a Soviet tactile missile launcher

2. https://www.amazon.in/Ebigvalue-2-4Ghz-Military-Missile-Launcher/dp/B075XDV7QD/ref=sr_1_31?ie=UTF8&qid=1535458563&sr=8-31&keywords=missile+launcher  [47]

It is a 1/14 scale model of a cargo army truck with a missile launcher and it can be controlled by a remote.

3. https://www.amazon.com/Marky-Sparky-Missile-Launcher-Shoots/dp/B07DKFM3P9/ref=sr_1_6?s=toys-and-games&ie=UTF8&qid=1535458854&sr=1-6&keywords=missile+launcher&dpID=41IHT73557L&preST=_SY300_QL70_&dpSrc=srch [48]

It is a blast pad missile launcher and uses compressed air to launch missiles.

4. https://www.amazon.com/Nerf-N-Strike-Thunderblast-Discontinued-manufacturer/dp/B00TDP7R5E/ref=sr_1_8?s=toys-and-games&ie=UTF8&qid=1535458887&sr=1-8&keywords=missile+launcher&dpID=51%252B6pm7AvfL&preST=_SX300_QL70_&dpSrc=srch  [49]

This is a Nerf gun which demonstrates the launching of a projectile.

5. https://www.alibaba.com/product-detail/Plastic-Missile-Model-Kit-1-72_60736913179.html?spm=a2700.7724857.normalList.81.259f24b2JqJF2L [50]

This is a 1/72 model of SS-25 Intercontinental Ballistic missiles.

# Cost 💰 
S.No. | Component | Price | Links
------|-----------|-------|-----
1| Wheels | 295 | https://www.amazon.in/Roinco-Rubber-Robotics-Vehicles-65mmX30mm/dp/B077SPD8XH/ref=sr_1_2_sspa?ie=UTF8&qid=1535460152&sr=8-2-spons&keywords=wheel&psc=1
2| Power bank | 799 | https://www.amazon.in/Mi-10000mAH-Li-Polymer-Power-Black/dp/B077RV8CCY/ref=sr_1_4?s=electronics&ie=UTF8&qid=1535460124&sr=1-4&keywords=power+bank
3| Arduino uno | 355 | https://www.amazon.in/CentIoT-Arduino-UNO-R3-SMD/dp/B01N0XBX0Q/ref=sr_1_2_sspa?ie=UTF8&qid=1535459946&sr=8-2-spons&keywords=arduino+uno&psc=1
4| Proximity sensor module for Arduino | 140 | https://www.amazon.in/OLatus-Infrared-Proximity-Obstacle-Detecting/dp/B072F761CR/ref=sr_1_2_sspa?ie=UTF8&qid=1535459980&sr=8-2-spons&keywords=proximity+sensor&psc=1
5| Arduino IDE| Free | https://www.arduino.cc/en/Main/Software
6| LCD display | 120 | https://www.amazon.in/Silicon-TechnoLabs-Alphanumeric-Display-JHD162A/dp/B00XT53RI0/ref=sr_1_2?ie=UTF8&qid=1535473437&sr=8-2&keywords=16+2+lcd+display+module+for+arduino
7| Joystick | 129 | https://www.amazon.in/Tinxy-Dual-axis-Joystick-Arduino-Raspberry/dp/B079TLX6DQ/ref=sr_1_1_sspa?ie=UTF8&qid=1535473640&sr=8-1-spons&keywords=arduino+joystick&psc=1
8| Breadboard | 78 | https://www.amazon.in/Generic-Elementz-Solderless-Piecesb-Circuit/dp/B00MC1CCZQ/ref=sr_1_4?s=industrial&ie=UTF8&qid=1535473733&sr=1-4&keywords=breadboard
9| RF Module | 350 | https://www.amazon.in/Roinco-Module-434-MHz-Transmitter-receiver/dp/B0784RZDCD/ref=sr_1_1_sspa?ie=UTF8&qid=1535473818&sr=8-1-spons&keywords=rf+module&psc=1
10| Miscellaneous | 1000 |

#### Total Cost = 3266

# References :books: 
[1] https://en.wikipedia.org/wiki/Squash_ball_machine

[2] http://www.cz-squash.net/wp-content/uploads/2015/04/15-04-22-ball-squash-machine-02-800-400.jpg

[3] https://en.wikipedia.org/wiki/MZKT-6922

[4] http://www.ausairpower.net/PVO-SV/Buk-M2E-MZKT-6922-TELAR-1S.jpg

[5] http://www.glendongood.com/wp-content/uploads/2013/03/ping.pong_.launcher.slider.jpg

[6] https://www.instructables.com/id/Wirelessly-Control-A-Robot-Using-Arduino-and-RF-Mo/

[7] https://cdn.instructables.com/FPA/HMY2/HMVJ9LD6/FPAHMY2HMVJ9LD6.LARGE.jpg

[8] https://www.youtube.com/watch?v=FLeVqeZHerE

[9] https://www.youtube.com/watch?v=P2BN2kDD0fI

[10] https://www.engineersgarage.com/contribution/automatic-missile-launcher-angle-controller

[11] https://www.instructables.com/id/Make-a-Mini-Missile-Launcher

[12] https://www.instructables.com/id/100-Yard-Paper-Rocket-Launcher/

[13] https://cdn.instructables.com/FZ3/E04R/GYQFMVYZ/FZ3E04RGYQFMVYZ.LARGE.jpg

[14] https://www.engineersgarage.com/contribution/automatic-missile-launcher-udm-radar

[15] https://www.youtube.com/watch?v=1FeMYcCk_t8

[16] https://www.youtube.com/watch?v=GabCkxm9_FE&t=1s

[17] https://makezine.com/projects/water-rocket-launcher

[18] https://www.youtube.com/watch?v=YOhpduBL_Bo

[19] https://www.instructables.com/id/Bluetooth-Controlled-Robot-With-Spy-Wireless-Camer/

[20] https://cdn.instructables.com/FEU/OTB6/IPJZO92S/FEUOTB6IPJZO92S.LARGE.jpg

[21] https://cdn.instructables.com/F30/PDUU/IPK1Q37H/F30PDUUIPK1Q37H.LARGE.jpg

[22] https://www.instructables.com/id/Model-Rocket-Launch-Controller/

[23] https://cdn.instructables.com/FHQ/GN7A/FTY4CHCN/FHQGN7AFTY4CHCN.LARGE.jpg

[24] http://www.raspberry-pi-geek.com/Archive/2016/15/Use-a-wireless-keyboard-to-control-a-mobile-missile-launcher

[25] http://www.raspberry-pi-geek.com/var/rpi/storage/images/archive/2016/15/use-a-wireless-keyboard-to-control-a-mobile-missile-launcher/figure-1/21780-1-eng-US/Figure-1_lightbox.png

[26] https://www.electroschematics.com/9983/model-rocket-launch-controller/

[27] https://patentimages.storage.googleapis.com/71/92/26/50672b007515a9/USH405.pdf

[28] https://patents.google.com/patent/US4137819A/enq=missile+launcher&assignee=The+United+States+Of+America+As+Represented+By+The+Secretary+Of+The+Army

[29] https://patentimages.storage.googleapis.com/8e/d5/85/4423bab8a5a686/US4137819.pdf

[30] https://www.elprocus.com/arduino-basics-and-design/

[31] https://en.wikipedia.org/wiki/Proximity_sensor

[32] http://www.wikiforu.com/2011/11/stepper-motor-construction-working-and.html

[33] https://www.arduino.cc/en/Main/Software

[34] http://metalworkinginfo.blogspot.com/p/principles-and-techniques-in-soldering.html

[35] https://www.electricaleasy.com/2014/01/basic-working-of-dc-motor.html

[36] https://www.electronicshub.org/wireless-transmitter-and-receiver-using-rf-modules/

[37]https://en.wikipedia.org/wiki/Arduino#Official_boards

[38] https://upload.wikimedia.org/wikipedia/commons/3/38/Arduino_Uno_-_R3.jpg

[39] https://en.wikipedia.org/wiki/Proximity_sensor

[40] https://upload.wikimedia.org/wikipedia/commons/2/27/Sharp_GP2Y0A21YK_IR_proximity_sensor_cropped.jpg

[41] https://circuitdigest.com/article/servo-motor-basics

[42] https://www.hiwin.com/images/100w_r_large.jpg

[43] https://www.elprocus.com/dc-motor-basics-types-application

[44] http://slideplayer.com/slide/5977324/20/images/5/a)+Description+of+DC+motor+components.jpg

[45] https://electronicsforu.com/resources/learn-electronics/16x2-lcd-pinout-diagram

[46] https://www.amazon.in/Toxso-Model-Launcher-Tactical-Missile/dp/B011DXZT0S/ref=sr_1_8?ie=UTF8&qid=1535458450&sr=8-8&keywords=missile+launcher

[47] https://www.amazon.in/Ebigvalue-2-4Ghz-Military-Missile-Launcher/dp/B075XDV7QD/ref=sr_1_31?ie=UTF8&qid=1535458563&sr=8-31&keywords=missile+launcher

[48] https://www.amazon.com/Marky-Sparky-Missile-Launcher-Shoots/dp/B07DKFM3P9/ref=sr_1_6?s=toys-and-games&ie=UTF8&qid=1535458854&sr=1-6&keywords=missile+launcher&dpID=41IHT73557L&preST=_SY300_QL70_&dpSrc=srch

[49]  https://www.amazon.com/Nerf-N-Strike-Thunderblast-Discontinued-manufacturer/dp/B00TDP7R5E/ref=sr_1_8?s=toys-and-games&ie=UTF8&qid=1535458887&sr=1-8&keywords=missile+launcher&dpID=51%252B6pm7AvfL&preST=_SX300_QL70_&dpSrc=srch

[50] https://www.alibaba.com/product-detail/Plastic-Missile-Model-Kit-1-72_60736913179.html?spm=a2700.7724857.normalList.81.259f24b2JqJF2L