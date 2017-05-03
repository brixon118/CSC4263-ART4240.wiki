# Mechanics 

Each ship will start out with basic weapons and health values for each room as described on the combat page. Now the game needed some kind of system that influences the ships to move around, which we plan to implement in three ways, through the collection of scrap parts, additional or "power-up" guns and engaging in combat to gain more scrap. 
## Scraps 

Scraps will spawn on the map on random (x,y) coordinates, that when the ships swim over them they will be awarded a random amount of points based on the value of the scrap object. Ships will collect the scraps through the use of colliders connected to the scrap object and the ship.
## Power Ups 

A gun power-up may spawn that when collected will switch a side gun of the ship from the default weapon to the gun power-up. Gun power-ups include a shotgun power-up (spread shot that deals more damage but has a limited range), a machine gun power-up (has a faster rate of fire but deals less damage), and a sniper power-up (increased range and increased damage, but a reduced rate of fire). These power ups will change the damage rate, the speed, the range, and number of projectiles.

---
# Controls
The game can be played by 4 players and also with 4 Xbox controllers.
* Thumb-stick - moves player/controls aim of guns/moves ship
* Bumper - Select/Deselect current room's equipment
* Trigger - Fire gun/Ship throttle
