This is a technical Wiki describing how the underlying systems functions and some design choice discussion. Post development this will be moved to the developer wiki and a more layperson description of the game will live here.

## Systems

Generates related game models and uses components to link entities.

* Province
* Race
* Magic
* Thievery
* Effect
* Event
* Science
* Race

## Components

Tags Entities as being related to a common group. Most systems have a component that is used to link it's respective Entities - these are not listed here.

* Citizen
* Unit
* Resource

## Entities

The building blocks for game objects. After having Aspects and Components connected to them, are generated into models in game that can subscribe to Events and be mutated by Effects.

* Peasant
* Food
* Rune
* Soldier
* Offensive Specialist
* Defensive Specialist
* Elite
* Building
* Land

## Aspects

Properties attached to Entities that can have pre-defined logic triggered when an Event occurs.

* Amount
* Effectiveness
* Cost
* Networth
* OffensiveStrength
* DefensiveStrength
