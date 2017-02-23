# Purpose
Move the player with standard inputs from the keyboard



#Attribute List

Attribute | Description
-----|-----
Movement Speed | How fast the player should move 
Jump Speed | How much velocity should be applied in the upwards direction when jumping
Ground Sensor | Should be a GameObject that has a Transform inside the player that will be used as the center of a circle for ground sensing
Respawn Transform | Should be an X, Y, Z of the position you want the player to spawn if it hits the kill zone
Considered Ground | This is a drop down of all of the layers that you will consider ground that the ground sensor check for


#Attribute Defaults

Attribute | Description
-----|-----
Movement Speed | 300 
Jump Speed | 600
Ground Sensor | The ground sensor GameObject that is an empty in the player
Respawn Transform | (Set to where the start of the level is)
Considered Ground | the layer ground