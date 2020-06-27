# Introduction 

Variables represent state in a level. They put a level of abstraction into the world to make it easier to manage. Take a door. Instead of checking if a specific game object has rotated 80 degrees to validate it is open, we can define a variable doorOpen which is either true or false. The door would now only listen to the variable and if it is true, rotate or move or do whatever. The logic designer does not even need to know and the design and logic is nicely separated.

# Initial Values 

Variables will be initialized with the following default values:

* numbers: 0
* booleans: false
* strings: empty 

It is possible to assign values when the level starts. To do so the variable needs to be added to the initialVariables section in the level descriptor.

# Combination Variables

Imagine an escape room setting where the player has to activate something in a specific order. This can easily be implemented with a special type of variable. Whenever you prefix a variable name with combo_ this combo variable will only be true if all parts if the combo are also true. In addition a target sequence can be supplied or randomly generated which has the advantage that the sequence is different with every play through.