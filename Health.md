# Purpose
A data structure that can hold on to health values and change the values




Constructor | Description
---|---
Health(int maxHealth) | sets the the maxHealth value and sets the Health to 100%
Health(int maxHealth, int health) | sets the maxHealth value and sets the Health to the value specified


# Methods Included

Method | Return Value | Description
---|---|---
setHealth(int Health) | Returns true if the object is alive and false if the object is dead | sets health to specified value. If the value is above maxHealth, health will be set to maxHealth 
getCurrentHealth() | returns health | used to get the current amount of health the object
setMaxHealth(int maxHealth) | Returns true if the object is alive and false if the object is dead | changes the maxHealth of the object to a new value. If the current health is more the new the new maxHealth, set the health to the new maxHealth
getMaxHealth() | returns the maxHealth | used to get the current maxHealth
changeHealth(int deltaHealth) | Returns true if the object is alive and false if the object is dead | changes the health by the specified amount, can be positive or negative.
kill() | Returns true if the object is alive and false if the object is dead | sets the objects health to 0
getIsAlive() | Returns true if the object is alive and false if the object is dead | used to see if the object is dead or alive     


