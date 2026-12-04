
## Animation Imports
One of the first components I aimed to set up is the animation blueprint - something key for the fluidity as player movement is essential to the gameplay loop. The key movements needed for now can be simply broken down into multi directional dodge rolling as well as basic walking and jumping, with the goal to be setting those up into an animation blueprint

![[AnimFolderPic.png|471]]

Animations were acquired off of Mixamo with each directional roll being rotated from the original. These were imported without skin in order for me to use the PlayerCharacter Skeletal mesh. For this iteration, I'm using root motion in order to accurately line up the players movement on a dodge roll with the animations themselves. 

## Blendspaces 

For now only one simple blend space is needed, tied to the players velocity allowing it to smoothly blend between idle <-> walking <-> running animations based on the players in-game velocity  
![[BS_IdleToWalk.png]]

## Animation Blueprint

![[AnimGrph.png]]

Above you can see the current final prototype version of the animation blueprint - something with very basic but functional framework that can be updated and expanded upon further in the future. This version simply transitions the player between its various states based on transition rules such as whether they're actively dodging, their current movement speed and if they're jumping etc.
![[Transition Rule.png]]
Example transition rule for going from idle to moving

Dodge rolling is a conduit node allowing for a rule to be met (in this case "IsDodging?") beofre transitioning to one of many animations based on what conditions are met (in this case "IsMoving?")

## Root motion
![[STR_Root_GIF.mp4]]

This method hasn't worked however - after two days dedicated to this method it seem root motion isn't the most optimal path for creating this type of motion and so I will have to create a new iteration of this overall. Whilst this method works when integrated with the animation blueprint it doesn't accurately allow for the player to maintain their position post-animation. It's been suggested I use [[GAS - Gameplay ability system]], will look further into that.