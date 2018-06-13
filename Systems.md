Systems operate by connecting components to entities. 

Each game object is represented by an entity and components are registered to each system to generate relationships. For example:

- Province => Peasants (citizen) Rune (Resource), Gold Coin (Currency, Resource), Land (Currency, InfrastructureItem), Mage (Citizen, Draftable)

- Infrastructure => Building (InfrastructureItem)

etc.

Components are purely data storage mechanisms. They may have Aspects attached, which are objects that offer methods that take entities as arguments and return the value of qualities.

Example:

Peasants => Resource (component); Aspect -> amount() 