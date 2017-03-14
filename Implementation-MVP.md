## Ship Movement
* Ship movement is handled by a script attached to the root ship object. 
* The script moves the ship in the direction the nose of the ship is pointed, at a rate of (10 units per second), when the appropriate trigger is held down. 
* When the thumbstick is pushed in a direction the ship rotates, at a rate of (10 degrees per second), to match the direction the thumbstick is pointed.
* The script decides which input to use based on the int variable **playerInput**. If the int is equal to 0 then there is no controller input, if the int is equal to 1 it uses the input of player one on that ship, and if the int is equal to 2 then the script uses the input of player two on that ship.
* The int variable is updated in the update() function to be equal to the value of the int **playerControlled **in the Nav room object

## Side Guns

## Front Gun

## Rooms

## Damage System
