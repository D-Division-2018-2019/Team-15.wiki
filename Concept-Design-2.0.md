# Objectives in Order of Priority
1. Stability
2. Wireless Connectivity
3. Ease of Use
4. Stability
5. Durability

# Weightage Table
S.No.| Objective | Weightage
-----|-----------|----------
1.|Safety| 9
2.|Wireless Connectivity| 7
3.|Ease of Use| 6
4.|Stablity| 4
5.|Durability| 3

# PUGH Chart 📈 
Objectives| Design 1|Design 2|Design 3|Design 4
----------|---------|--------|--------|--------
Safety| Datum |- | ++ |+
Wireless Connectivity| Datum |+ |+ |+
Ease of Use| Datum |- |+ |+
Stability| Datum |-- |++ |+
Durability| Datum |-- |++ |+
+Score| 0|7 |45 |29
-Score| 0|29 |0 |0
Total Score| 0|-22 |45 |29

### Selected Design 🏅 
As per the score of the PUGH Chart, the selected design is design no. 3

# Justification ⚖️ 
Design No.| Objectives | Score Given | Justification
----------|------------|-------------|--------------
1.| Safety |0 | Datum 
 -- | Wireless Connectivity |0 |Datum
  --| Ease of use|0 |Datum
--  |Stability |0 |Datum
 -- | Durability |0 |Datum
2.| Safety |- | The tube may burst and it may hurt the user
-- | Wireless Connectivity |+ |Bluetooth provides better connectivity
-- | Ease of use|- | It is very difficult to control the vehicle and it is nearly impossible to steer it
-- |Stability |-- | The vehicle won't be very stable as the air cushions are very bouncy
-- | Durability |-- | The air cushion and blower are not very durable and are very difficult to replace if damaged
3.| Safety |++ | The tracks are very safe and pipes hold the balls properly
-- | Wireless Connectivity |+ | It provides better connectivity and has a huge range
-- | Ease of use|+ |It is easy to control and the shooting mechanism is also simple
-- |Stability |++ |The tracks provide stability and it remains stable even while turning
-- | Durability |++ |The tracks are very durable and don't get damaged easily and paddles do not get damaged easily as compared to pistons and can be used for longer periods of time
4.| Safety |+ |The hybrid system makes it safe to use and provides better traction
-- | Wireless Connectivity |+ | It provides good connection and has connectivity over long ranges also
-- | Ease of use|+ | It provides better traction and is easy to use
-- |Stability |+ | The broad base of hind tracks provide proper stability and the vehicle becomes properly balanced
-- | Durability |+ | The tracks are very durable and the parts can be replaced easily

# Clustering of Sub-Systems
![screenshot 13](https://user-images.githubusercontent.com/42487913/45557258-d2eb3f00-b85a-11e8-971f-9033e7d55ec9.png)

# List of Sub Systems
- User Interface System
- Moving System
- Shooting System
- Reloading System
- Storage System

# Interaction Between Sub-System

### User Interface System
User Interface System| | Moving System| Shooting System| Reloading System| Storage System
---------------------|-|--------------|----------------|-----------------|---------------
-|Material| 0|0|0|0
-|Data|1|1|1|1
-|Energy|1|1|1|1
-|Spatial|0|0|0|0

- User Interface System to Moving System (Data)- user interface system sends data in form of commands from the user to the moving system
- User Interface System to Shooting System (Data)- user interface system sends commands to launch the projectile to the shooting system
- User Interface System to Reloading System (Data)- it sends commands to the reloading system to reload the projectiles
- User Interface System to Storage System (Data)- it commands the storage system to accept the balls and send them to the reloading system as and when needed.
- User Interface System controls the flow of energy to all the subsystems

### Moving System
Moving system| | User Interface System| Shooting System| Reloading System| Storage System
---------------------|-|--------------|----------------|-----------------|---------------
-|Material| 0|0|0|0
-|Data|1|0|0|0
-|Energy|1|0|0|0
-|Spatial|1|1|1|1

- Moving System and User Interface System (Data)- user interface system commands it to move
- Moving System and User Interface System (Energy)- it receives energy from the user interface system when needed.
- Moving System is in contact with all other subsystems.

### Shooting System
Shooting System| | User Interface System |Moving System| Reloading System| Storage System
---------------------|-|--------------|----------------|-----------------|---------------
-|Material| 0|0|1|0
-|Data|1|0|1|0
-|Energy|1|0|0|0
-|Spatial|1|1|1|1

- Shooting System and Reloading System (Material)- the reloading system reloads the balls into the shooting system
- Shooting System and User Interface System (Data)- it receives commands to shoot from the user interface system
- Shooting System and Reloading System (Data)- it transmits the commands to reload the balls.
- Shooting System and User Interface System (Energy)- it receives energy from user interface system when it needs to shoot.
- Shooting System is always in contact with all other subsystems

### Reloading System
Reloading System| |User Interface System |Moving System| Shooting System| Storage System
---------------------|-|--------------|----------------|-----------------|---------------
-|Material| 0|0|1|1
-|Data|1|0|1|1
-|Energy|1|0|1|1
-|Spatial|1|1|1|1

- Reloading System and Shooting System (Material)- it reloads the balls into the shooting system
- Reloading System and Storage System (Material)- it takes balls from the storage system
- Reloading System and User Interface System (Data)- it receives signals from the user interface system as per the user commands
- Reloading System and Shooting System (Data)- it loads the balls as per the signals received from the shooting system
- Reloading System and Storage System (Data)- it send signals to the storage system and takes balls from it as per the need
- Reloading System is always in physical contact with all other subsystems