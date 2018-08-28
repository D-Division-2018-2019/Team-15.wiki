# Introduction
With the advancement of science and technology, standards of war have also advanced. All countries have their own missiles and consequently they have missile launchers, which arouses children's interest in this field and they also want to have a model of a missile launcher. It also helps as a visual aid to teach school and college students.

# Advantages :+1: 
The advantages of a wirelessly controlled missile launcher are as follows:
* It can be controlled wirelessly
* It can be used for a long period of time
* It can be used at night also
* It can launch missiles from anywhere
* It can move on any surface
* It can be used to teach children about the working of missile launchers
* It can be used as a prototype to demonstrate a real life missile launcher
* It's battery can be easily recharged
* It can be used easily by small children

# DIY Projects :robot: 

1. Wirelessly controlled robot- https://www.instructables.com/id/Wirelessly-Control-A-Robot-Using-Arduino-and-RF-Mo [6]

![Remote controlled robot](https://cdn.instructables.com/FPA/HMY2/HMVJ9LD6/FPAHMY2HMVJ9LD6.LARGE.jpg) [7]

This rover uses an Arduino chip and can be controlled wirelessly.

2. Military missile launcher made out of cardboard- https://www.youtube.com/watch?v=FLeVqeZHerE [1]

3. Anti-aircraft missile launcher- https://www.youtube.com/watch?v=P2BN2kDD0fI [2]

4. Automatic missile launcher angle controller- https://www.engineersgarage.com/contribution/automatic-missile-launcher-angle-controller  [8]

# Circuit operation of angle controller [9]

·   When the circuit power is switched ON, the stepper motor is at rest. This missile (mounted to the shaft of motor) position is marked as 0o or reference. 

·   The message is displayed on LCD as “Set target angle” and the circuit prompts user to enter desire missile launching angle. The user has to set the angle by pressing inc angle / dec angle push buttons

·   Each time when user presses inc angle or dec angle push buttons, the angle is incremented or decremented by 10o and it is displayed on LCD

·  Once desire angle is set, the user has to press rotate missile button. As the user presses this button, the micro controller starts sending pulses to motor to rotate it clockwise or anticlockwise. Also the set angle is displayed on LCD as “Target angle is set to XXo”

·  The micro controller calculates desired number of pulses to be given to motor to rotate it to exact degree of angle. If the new set angle is greater than previous angle of motor than motor rotates CW and vice versa

·  Motor stops rotating when micro controller stops applying pulses and it reaches the desired angle.

# Mechanisms

## Rocket launcher interface
The mechanism can be understood by referring to this [file](https://patentimages.storage.googleapis.com/71/92/26/50672b007515a9/USH405.pdf) [3]

## Launch Tube Antenna
An antenna mounted within a missile launch tube which acts as a communican link between the launcher and the missile. The launch tube is made of fiberglass with a metallic conductor embedded therein to provide radio frequency radiation. The antenna is in the form of a helical conductor and provides radiation in the tube's axial direction. [4]
For further reading, [read this file](https://patentimages.storage.googleapis.com/8e/d5/85/4423bab8a5a686/US4137819.pdf) [5]

# Table of components\parts: :wrench: 

S. No. | Components or parts used| Use
-------|-------------------------|-----------------------------
1|Wheels/Belts/Hybrid| Used for transportation
2|Retractable side support| Absorb recoil and keep the vehicle stable after launching the missile
3|12000 mAH power bank| Provides battery backup
4|Arduino uno chip| Controls the device
6|Proximity sensors| Used to prevent collisions as it informs the user about obstacles ahead
7|Infrared sensors| Used for night vision
8|Camera| Gives live-feed
9|Chassis| Holds the vehicle together
10|Angle controller| Controls the launching angle
11|Stepper motor| Used to adjust height
12|Connecting wire| Connect the circuits to the relevant parts
13|Arduino IDE| Used to program the Arduino chip
14|Solder| To solder the wires and circuit elements
15|LED screen| To display the angle while launching, and other relevant information
16|Switches| To open and close the circuits
17|Breadboard| For the controller pad
18|DC motors| Used to control the wheels
19|Transmitter and receiver| To wirelessly control the device

# Market Solutions Available
With the Advent of modern technology there have been many miniature versions of missile launchers for the children to play with. Just like everything, they too have their own set of flaws. Some of these models are too sophisticated to be used by small children. But a small and cheap model can be a perfect toy for children and can be used in schools and colleges to teach the students about the working of missile launchers. It can also be used as a prototype to describe the real life product. Moreover the products available in the market are quite expensive, very fragile and not easily usable.

# References :books: 

1. https://www.youtube.com/watch?v=FLeVqeZHerE
2. https://www.youtube.com/watch?v=P2BN2kDD0fI
3. https://patentimages.storage.googleapis.com/71/92/26/50672b007515a9/USH405.pdf
4. https://patents.google.com/patent/US4137819A/en?q=missile+launcher&assignee=The+United+States+Of+America+As+Represented+By+The+Secretary+Of+The+Army
5. https://patentimages.storage.googleapis.com/8e/d5/85/4423bab8a5a686/US4137819.pdf
6. https://www.instructables.com/id/Wirelessly-Control-A-Robot-Using-Arduino-and-RF-Mo/
7. https://cdn.instructables.com/FPA/HMY2/HMVJ9LD6/FPAHMY2HMVJ9LD6.LARGE.jpg
8,9. https://www.engineersgarage.com/contribution/automatic-missile-launcher-angle-controller
