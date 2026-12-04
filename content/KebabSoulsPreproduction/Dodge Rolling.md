
The Dodge rolling system within this project is built through gases gameplay ability components this allows me to put all of the logic for Dodge rolling in a separate blueprint rather than overloading the player's blueprint with all of the logic. Whereas in a standard project I'd have to tile of the logic to an input event in this case I can take the input event to whether the player is able to use the ability. Implementation as well as the ability to have multiple actions tied to the same input. This also allows me to directly tie the ability to execute this gameplay ability to the player's current stamina attribute.

![[Activate Dodge roll.png]]

As you can see upon activating the input for Dodge rolling the blueprint checks against the current stamina attribute to see whether the player has enough stamina above the minimum threshold to activate the ability. Then using GAS's custom node to activate ability by class I can then call the logic for activating the Dodge Roll which is held in a separate blueprint.

![[GA Dodge part one.png]]

In the first part the Dodge rolling logic you can see that it checks the Z velocity of the player to see whether it equals 0, this is to stop them activating the dodge roll whilst jumping or mid-air. The second part of the logic takes the variable is dodging to be true to disable the ability to jump whilst dodge rolling as well as activate the check for the animation blueprint of the player. This also commits the ability cooldown ensuring that the player cannot just spam the Dodge Roll button before the action has finished taking place.

![[Dodge roll macro check.png]]

Next it runs a macro to check the player's current velocity as well as their forward vector in order to accurately apply the correct dodge direction depending on where they're moving or whether they're stood still. It is what allows for omnidirectional dodging depending on player movement as is accurate to Soulslike games of the genre. The previously discussed issue of root motion within the animation from the [[Animation Blueprint - Iteration 1]] is then solved by a custom node from the Gameplay Ability system plugin called apply root motion constant force. This applies a similar root motion to the player but in a way that I can customise significantly more and take the applied root motion out of the animation file itself. ![[Apply root motion node.png|700]]

As you can see this allows me much greater control over the actual Dodge roll itself as well as things like the strength and the duration of it as well as how the player interacts with their momentum going into and coming out of the action. Variables such as strength over time allow me to tie it to a linear graph to gain a much more natural sense of movement within the Dodge roll controlling how they speed up and slow down. This also means I can remove root motion from the animation solving that issue entirely.

## Applied Gameplay Effects

![[apply Dodge roll gameplay effect.png]]

Applies the gameplay effect of dodging applies the delay based on the remaining cooldown time of the Dodge Roll and then disables any tags that say that the player is rolling or dodging before ending the ability.

![[Gameplay effect dodge.png]]

Above you can see the blueprint for the gameplay effect of dodging, this level of control is part of why I wanted to use GAS and is what allows me to have such refined control over how the player interacts with their abilities. Duration magnitude is what sets how long the effect goes on for, here you can see I've got it set to 0.77 seconds. Below you can then see the logic that dictates what actually happens when this gameplay effect is applied I have two effects currently tied to this one applying a secondary gameplay effect which is the resource cost of using the Dodge roll affecting the stamina as well as granting extra gameplay tags to the player which is invulnerability for the duration that this Dodge roll effect is being applied.

![[Resource cost.png]]

The resource cost that's applied is a simple instant effect that takes 20 away from the value of the player's current stamina. This is defined in the "Scalable Float Magnitude" section.

![[Dodge roll Debug menu.png]]

Through looking at gases inbuilt debug menu for checking gameplay effects tags and abilities you can see that this effect is correctly applied when the player goes to dodge roll. Highlighted in red you can see that the two owned tags are correctly applied for the duration of the roll those being that the player is actively dodging and that the player is invulnerable. Highlighted in blue you can see that the gameplay ability is currently in effect. Underneath that you can see that the gameplay effect of Dodge Roll is active for a duration of 0.77 seconds. All of this builds to a finalized system that allows the player to dodge roll accurately taking away their stamina and applying invulnerability and movement as shown below.
