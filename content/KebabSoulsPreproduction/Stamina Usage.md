
+

Stamina is an attribute resource that is consumed through movement abilities attacking Dodge rolling and other various actions. Prototype build the only action that currently consumes stamina is Dodge rolling further implementation of this effect is now easily scalable due to this framework that I've set up within the system. The sofa effect works the same way that most attributes are modified within gas by applying a gameplay effect that directly modifies the attribute. Here there are three key gameplay effects to go over the actual action gameplay event which will change depending on which action is being performed by the player, the resource cost gameplay effect which will have its values dynamically changed depending on what the previous gameplay effect that's being applied actually is, and then stamina regeneration 1 which is the gameplay effect that starts regenerating the player's stamina stat after a set amount of time not completing an action that consumes stamina.
As the first two were already explained in the [[Dodge Rolling]] file I have reiterated this below.

## Active gameplay effect

This is the gameplay effect that's called by the gameplay ability of whatever action the player is trying to take such as Dodge rolling. This is called within the Gameplay ability Blueprint, applying whatever tags the player needs as well as calling the resource cost gameplay effect.

![[Gameplay effect dodge.png]]

Above you can see the blueprint for the gameplay effect of dodging, this level of control is part of why I wanted to use GAS and is what allows me to have such refined control over how the player interacts with their abilities. Duration magnitude is what sets how long the effect goes on for, here you can see I've got it set to 0.77 seconds.

## Resource cost
Below you can then see the logic that dictates what actually happens when this gameplay effect is applied. The resource cost dynamically changes reducing the player's current stamina depending on what action is being called whilst it's currently set to a defined scalable flow of -20 this will later be changed to set by caller magnitude as other gameplay effects are allowing me to dynamically set whatever the resource cost of a specific action is.

![[Resource cost.png]]

 