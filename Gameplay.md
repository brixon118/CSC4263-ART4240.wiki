# Mechanics 

Each ship will start out with basic weapons and health values for each room as described on the combat page. Now the game needed some kind of system that influences the ships to move around, which we plan to implement in three ways, through the collection of scrap parts, additional or "power-up" guns and change in weather. 
## Scraps 

Scraps will spawn on the map on random (x,y) coordinates, that when the ships swim over them they will be awarded a random amount of points based on the value of the scrap object. Ships will collect the scraps through the use of colliders connected to the scrap object and the ship.
## Power Ups 

A torpedo power-up may randomly spawn that when collected will switch the front gun of the ship from the default weapon to the torpedo. This will change the damage value of the gun to (50) and allow the bullet to bypass obstacles for a free shot by not having a collider. 
## Weather 

The third and most complex feature is weather effects. Periodically, a hurricane type weather system will take place noted by a graphical change on the screen through the use of a shader, that will force the ships to congregate in one area. If the ships do not escape the weather effects, a small, certain amount of damage (10) will affect their entire ship based on the amount of seconds that the ship object is colliding with the weather effect. We plan on doing this to force combat and add some complexity to the game.

---
# Controls
The game can be played by 2-4 players and also with 2-4 xbox controllers.
* Thumbstick - moves player/controls aim of guns/moves ship
* Bumper - Select/Deselect current room's equipment
* Left Trigger - Fire gun/Ship throttle
