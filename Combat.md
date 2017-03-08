# Damage
Every room and hallway in the ship will have a set amount of health (100). Each room will have its own collider on the ship, the ship itself will not have a collider but the rooms should roughly fill the space of the ship. When the collider for a room, collides with a projectile object or an explosion effect the room will lose health equal to the damage value of the projectile/effect. After a room has reached a threshold (50%) it will start to take on water. Every point above the threshold (50%) will will cause the rate the room fills with water to increase by 1 point of water per second. Each room will have a maximum amount of water that it can hold based on the size of the ship (50 units per character side square) and will stop taking on water once that capacity is reached. Once the ship is (50%)
full of water the ship will sink and the team that sunk will lose their ship with any upgrades it had and respawn in a few seconds (10) in a location that is roughly half the diagonal of the map away. 

# Healing

# Side Guns
There will be one side gun on the left and right side of the ship. When a player is manning one of these guns, a cursor appears off the bow. The player controls the cursor with their thumbstick. The guns can only rotate (50) degrees left and (50) degrees, and the cursor will only move within that range and can only move within a (100) radius around the gun. These guns have a script that will spawn an explosive projectile, which is fired in a parabola. The vertical angle is determined by taking the arccos of the distance between the firing gun and the location of the cursor when fired divided by two times the force of the projectile. That should cause the projectile land on the location of the cursor when the gun was fired. When the cursor lands, it creates an explosion effect that has a radius of (5). The projectile will not collide with anything besides the flak cannon explosions while it is not on the same y axis as the ships, land, and water. As such the player may shoot over land and other objects and hit the opposing team.



# Flak Cannon
The flak cannon is a defensive tool. It is placed at the center of the ship where a player can man it from the appropriate room. Unlike the other guns this one can rotate 360 degrees, however it can only rotate (15) degrees per second. This gun will make a protective shield of explosions (50) units away from the ship in a (30) degree curve. Any side gun projectiles that pass the y axis of the explosions will be instantly deleted. Projectiles from the front gun will pass through unimpeded. The explosions do not deal damage. 

# Front Gun
The front gun does not rotate requiring the ship to move in order to line up a shot. In addition it shoots in a straight line and will be blocked by land. The front gun has a script that will spawn of balistic projectile

# Projectile Super Class
The projectile is a simple object that is spawned by a gun, it has a set amount of damage it deals