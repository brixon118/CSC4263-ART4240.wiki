## Inputs
* For the MVP player 1 will be controlled with the left half of a xbox 360 controller and player 2 will be controlled by the right half of the controller.
* The thumbsticks control the directionals and movement of the player character inside the ship. 
* The bumpers switch between controlling the player character and control over a room.
* The triggers fire the guns in a gun room or increases speed in the navRoom .

## Ship Movement
* Ship movement is handled by a script attached to the root ship object. 
* The script moves the ship in the direction the nose of the ship is pointed, at a rate of (30 units per second), when the appropriate trigger is held down. 
* When the thumbstick is pushed in a direction the ship rotates, at a rate of (10 degrees per second), to match the direction the thumbstick is pointed.

* The script decides which input to use based on the int variable **playerInput**. 
* If **playerInput** is equal to 0 then there is no controller input
* If **playerInput** is equal to 1, the script uses the input of player one of that ship
* If **playerInput** is equal to 2, the script uses the input of player two of that ship.
* **playerInput** is updated in the update() function to be equal to the value of the public int **playerControlled** in the NavRoom object.

## Projectiles
### * General
* A projectile is an object that is spawned by a script, typically attached to a gun, that has a set velocity applied at spawn.
* They typically have damage damage value that they subtract from a colliding object's health.

### * Ballistic
* This projectile is shot by the front gun.
* This projectile has a collider. 
* When this projectile collides with an object and if it collided with a room object <the parent class that hallways, navRoom, rightGunRoom, leftGunRoom, and frontGunRoom inherits>, it applies damage to that room. 

### * Explosive
* This projectile is shot by both of the side guns.
* Unlike the ballistic projectile this one does not have a collider. 
* Instead of colliding, when it reaches a z-axis position equal to or less than 0 it will deal damage to all room objects within a (5) unit radius. <This can be achieved with an appropriately sized trigger.
* Also unlike the ballistic projectile it will not be shot in a straight line, it will be arced. As such it will require gravity physics unlike most other objects.
* Note: This object require a physics3D component NOT physics2D

## Side Guns
* The side guns can rotate (50) degrees left and (50) degrees right.
* While the gun is being controlled, a crosshair is visible. This crosshair is controllable with the thumbstick an cannot move beyond (50) units from the gun an cannot move beyond the (100) degree limit of the gun.
* When the controlling player pushes the trigger it will spawn an explosiveProjectile above the gun with a rotation matching the gun along with an upwards rotation of the arcCos of the distance between the gun and the location of the cursor divided by two times the force of the projectile. 
* This should result in the projectile landing at the point of the cursor. It will also cause every shot to take the same amount of time regardless of distance. 

* The script decides which input to use based on the int variable **playerInput**. 
* If **playerInput** is equal to 0 then there is no controller input
* If **playerInput** is equal to 1, the script uses the input of player one of that ship
* If **playerInput** is equal to 2, the script uses the input of player two of that ship.
* **playerInput** is updated in the update() function to be equal to the value of the public int **playerControlled** in the leftGunRoom or rightGunRoom object.

## Front Gun
* This gun spawns a balisticProjectile.
* This gun does not move so the only input it uses is the trigger for firing.

* The script decides which input to use based on the int variable **playerInput**. 
* If **playerInput** is equal to 0 then there is no controller input
* If **playerInput** is equal to 1, the script uses the input of player one of that ship
* If **playerInput** is equal to 2, the script uses the input of player two of that ship.
* **playerInput** is updated in the update() function to be equal to the value of the public int **playerControlled** in the frontGunRoom object.

## Rooms

## Damage System
