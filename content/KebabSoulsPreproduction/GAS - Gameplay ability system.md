
At the recommendation of my lecturer I have decided to implement Unreal's "Gameplay Ability system" plugin into the project in order to more accurately create the gameplay I'm tyring to recreate - specifically the RPG elements of it. 

GAS does however pose a significant challenge to me - the C++ Knowledge needed to integrate it. Whilst it is not extensive or overly complicated it still took me about half a week to understand and follow a tutorial accurately enough to properly integrate into the project.

| System for this project             | GAS Feature               | Link to system                                         |
| ----------------------------------- | ------------------------- | ------------------------------------------------------ |
| Dodge rolling                       | Gameplay Ability          | [[Dodge Rolling]]                                      |
| Stamina Usage                       | Gameplay Effect           | [[Stamina Usage]]                                      |
| Damage dealing and recieving        | Gameplay Effect           | [[Damage Dealing and Receiving]]                       |
| Advanced damage system              | Gameplay Effect Execution | [[Advanced Damage System]]                             |
| Health, Armour, Stamina             | Attribute Sets            | [[Health, Armour and Stamina]]                         |
| Currency System                     | Attribute Sets            | [[Currency System]]                                    |
| Levelling Up                        | Attribute Sets            | [[Levelling Up]]                                       |
| Custom Character Attributes         | Ability system component  | [[Custom Character Attributes]]                        |
| Custom Enemy Attributes             | Ability system component  | [[Custom Enemy Attributes]]                            |
| Invulnerability frames when dodging | Gameplay Tags             | [[Damage Dealing and Receiving]] and [[Dodge Rolling]] |

---

The first stage and usage I learnt for GAS was setting up a custom character, attribute set and ability system component - all core parts for what I needed to do. This required creating a custom C++ class for my character in order to be able to accurately edit the Header (.h) and the C++ (.cpp) files for this project as well as creating a custom class for my attribute set. Once created, this allows me to have a series of attributes on my player I can then scale and modify infinitely for whatever purposes I need, as well as allowing me to interact with many other fundamental parts of GAS to build the basis of each of my systems 