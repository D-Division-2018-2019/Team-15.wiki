# Introduction
With the advancement of science and technology, standards of war have also advanced. All countries have their own missiles and consequently they have missile launchers, which arouses children's interest in this field and they also want to have a model of a missile launcher. It also helps as a visual aid to teach school and college students.

# DIY Projects :robot: 

1. Wirelessly controlled robot- https://www.instructables.com/id/Wirelessly-Control-A-Robot-Using-Arduino-and-RF-Mo [6]

![Remote controlled robot](https://cdn.instructables.com/FPA/HMY2/HMVJ9LD6/FPAHMY2HMVJ9LD6.LARGE.jpg) [7]

This rover uses an Arduino chip and can be controlled wirelessly.

2. Military missile launcher made out of cardboard- https://www.youtube.com/watch?v=FLeVqeZHerE [1]
In this video a missile launcher is made out of cardboard pieces. This model is in the shape of a truck and can launch several missiles.

3. Anti-aircraft missile launcher- https://www.youtube.com/watch?v=P2BN2kDD0fI [2]
A stationary missile launcher is made in DIY video, using a wood block as its base. It works on 2.4 GHz 3 channels wireless module.


4. Automatic missile launcher angle controller- https://www.engineersgarage.com/contribution/automatic-missile-launcher-angle-controller  [8]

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

5. Mini missile launcher DIY- https://www.instructables.com/id/Make-a-Mini-Missile-Launcher [9]

6. Paper rocket launcher- https://www.instructables.com/id/100-Yard-Paper-Rocket-Launcher [17]
![Paper rocket launcher](https://cdn.instructables.com/FZ3/E04R/GYQFMVYZ/FZ3E04RGYQFMVYZ.LARGE.jpg) [18]
 Here a paper rocket is made which is launched by using compressed air. It uses valves and batteries.

7. Automatic missile launcher with UDM radar- https://www.engineersgarage.com/contribution/automatic-missile-launcher-udm-radar [19]
This model automatically launches missiles as soon as it detects any object in its range. It uses radar to detect objects

8. how to make coca cola spy gun - https://www.youtube.com/watch?v=1FeMYcCk_t8 [20]
  In this video a gun is made which uses launching mechanism to shoot the projectiles.

9. Making an iron man missile launcher - https://www.youtube.com/watch?v=GabCkxm9_FE&t=1s [21]
  In this video a handheld missile launcher is made using spring mechanism.

10. Making a water rocket launcher- https://makezine.com/projects/water-rocket-launcher [22]
Here, a water powered rocket is made from household items. 

# Mechanisms

## Rocket launcher interface
The mechanism can be understood by referring to this [file](https://patentimages.storage.googleapis.com/71/92/26/50672b007515a9/USH405.pdf) [3]

## Launch Tube Antenna
An antenna mounted within a missile launch tube which acts as a communican link between the launcher and the missile. The launch tube is made of fiberglass with a metallic conductor embedded therein to provide radio frequency radiation. The antenna is in the form of a helical conductor and provides radiation in the tube's axial direction. [4]
For further reading, [read this file](https://patentimages.storage.googleapis.com/8e/d5/85/4423bab8a5a686/US4137819.pdf) [5]

# Table of components\parts: :wrench: 

S. No. | Components or parts used| Mechanism| Links
-------|-------------------------|--------------------------------------|-----------
1|Wheels/Belts/Hybrid| Rolling function of wheels and moving belts help in the motion of the launcher|
2|Retractable side support| Absorb recoil and keep the vehicle stable after launching the missile|
3|12000 mAH power bank| Provides battery backup|
4|Arduino uno chip| Arduino is a microcontroller kit that can be used to control various devices| https://www.elprocus.com/arduino-basics-and-design/ [10]
6|Proximity sensors| It works by creating an electromagnetic field and detecting disturbances| https://en.wikipedia.org/wiki/Proximity_sensor [11] 
9|Chassis| Holds the vehicle parts together|
11|Stepper motor| Used to adjust height| It works on the principle of electromagnetism and moves in steps rather than moving continuously| http://www.wikiforu.com/2011/11/stepper-motor-construction-working-and.html [12]
12|Connecting wire| Connect the circuits to the relevant parts|
13|Arduino IDE| Used to program the Arduino chip| https://www.arduino.cc/en/Main/Software [13]
14|Solder| Soldering is a process of joining metals or wires by using a metal of a low melting point |http://metalworkinginfo.blogspot.com/p/principles-and-techniques-in-soldering.html [14]
15|LED screen| LED screens are made by arranging a series of LED lights very closely|
16|Switches| It controls the circuits by opening and closing the circuits when needed|
17|Breadboard| It is a construction base on which connections can be made|
18|DC motors| It works on the principle that current carrying conductors experience motion inside a magnetic field|https://www.electricaleasy.com/2014/01/basic-working-of-dc-motor.html [15]
19|RF Modules| It has a RF transmitter and receiver which helps for wireless communication|https://www.electronicshub.org/wireless-transmitter-and-receiver-using-rf-modules [16]

# Market Solutions Available
With the Advent of modern technology there have been many miniature versions of missile launchers for the children to play with. Just like everything, they too have their own set of flaws. Some of these models are too sophisticated to be used by small children. But a small and cheap model can be a perfect toy for children and can be used in schools and colleges to teach the students about the working of missile launchers. It can also be used as a prototype to describe the real life product. Moreover the products available in the market are quite expensive, very fragile and not easily usable.

# References :books: 

[1] https://www.youtube.com/watch?v=FLeVqeZHerE
[2] https://www.youtube.com/watch?v=P2BN2kDD0fI
[3] https://patentimages.storage.googleapis.com/71/92/26/50672b007515a9/USH405.pdf
[4] https://patents.google.com/patent/US4137819A/en?q=missile+launcher&assignee=The+United+States+Of+America+As+Represented+By+The+Secretary+Of+The+Army
[5] https://patentimages.storage.googleapis.com/8e/d5/85/4423bab8a5a686/US4137819.pdf
[6] https://www.instructables.com/id/Wirelessly-Control-A-Robot-Using-Arduino-and-RF-Mo/
[7] https://cdn.instructables.com/FPA/HMY2/HMVJ9LD6/FPAHMY2HMVJ9LD6.LARGE.jpg

[8] https://www.engineersgarage.com/contribution/automatic-missile-launcher-angle-controller
[9] https://www.instructables.com/id/Make-a-Mini-Missile-Launcher

[10] https://www.elprocus.com/arduino-basics-and-design/
[11] https://en.wikipedia.org/wiki/Proximity_sensor
[12] http://www.wikiforu.com/2011/11/stepper-motor-construction-working-and.html
[13] https://www.arduino.cc/en/Main/Software
[14] http://metalworkinginfo.blogspot.com/p/principles-and-techniques-in-soldering.html
[15] https://www.electricaleasy.com/2014/01/basic-working-of-dc-motor.html
[16] https://www.electronicshub.org/wireless-transmitter-and-receiver-using-rf-modules/
[17] https://www.instructables.com/id/100-Yard-Paper-Rocket-Launcher/
[18] https://cdn.instructables.com/FZ3/E04R/GYQFMVYZ/FZ3E04RGYQFMVYZ.LARGE.jpg
[19] https://www.engineersgarage.com/contribution/automatic-missile-launcher-udm-radar
[20] https://www.youtube.com/watch?v=1FeMYcCk_t8
[21] https://www.youtube.com/watch?v=GabCkxm9_FE&t=1s
[22] https://makezine.com/projects/water-rocket-launcher