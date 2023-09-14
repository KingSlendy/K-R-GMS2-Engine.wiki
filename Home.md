This is just like a general page to help keep track of potential issues to fix / ideas that would be cool to add.


# Player
Transforming has a 1f delay for your sprite, and looks really ugly. (Minor)

Fix bullets hstringing through objects like buttons or shoot refreshers. (Minor)



# Blocks
Dynamic blocks don't have adequate Corner collision detection. (Major)

Push blocks should be able to go sideways. Preferably, their gravity_direction can be set as a definition. (Major)

Hopefully, we can add slopes. (Very Major)



# Platforms
A Disappearing Platform can be bhopped off of. (Minor)



# Triggers
gravity_direction is still weird with triggers. (Depends, but it is annoying)



# Gimmicks
Ladders could do with slight modifications in the player movement to make the movement against blocks smoother. (Minor)

BubbleWater and ConveyorWater should be made interchangeable somehow, though I haven't quite figured out how yet. Will prob do eventually. (Major)

Vines are going to need to be modified to account for being sideways. Vertical vines shouldn't be interactable when sideways, and vice versa with sideways vines and being upright. It might also be worth looking into ways to modify how the code for vines is parsed so that packages can add to the vine behavior seamlessly. (Very Major)

There is a bug when you turn directly into a ceiling with a gravity arrow that displaces you on the opposite side of NOT the block, or in otherwords, the room itself. (Major)

Turning gravity can very easily get you stuck inside of a block. (Major)

Sheep Blocks can be landed on without activation. (Minor)

Wanaans should be triggerable from all relative faces. (Minor)

Platform Cherries don't set the position of their platform in a good way. Also, it'd be good if the platform can rotate with them. (Minor)



# System
Make the options menu available when pausing. (Minor)

Finding ways to automate the functionality of packages on to the player, if possible. (Very Major)