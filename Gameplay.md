# Mechanics 

Each ship will start out with basic weapons and health values for each room as described on the combat page. Now the game needed some kind of system that influences the ships to move around, which we plan to implement in three ways, through the collection of scrap parts, additional or "power-up" guns and change in weather. 
## Scraps 

Scraps will spawn on the map on random (x,y) coordinates, that when the ships swim over them they will be awarded a random amount of points based on the value of the scrap object. Ships will collect the scraps through the use of colliders connected to the scrap object and the ship.
## Power Ups 

A torpedo power-up may randomly spawn that when collected will switch the front gun of the ship from the default weapon to the torpedo. This will change the damage value of the gun to (50) and allow the bullet to bypass obstacles for a free shot by not having a collider. 

---
# Controls
The game can be played by 2-4 players and also with 4 xbox controllers.
* Thumbstick - moves player/controls aim of guns/moves ship
* Bumper - Select/Deselect current room's equipment
* Trigger - Fire gun/Ship throttle
