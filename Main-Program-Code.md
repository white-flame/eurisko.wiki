# Main Program Code

This is the code that actually runs the program. It has several components. First, it has the initialization code, which iterates through the knowledge base and does some basic truth maintenance, setup, and error checking. Then it has the code for running the programs main loop, and repeatedly working on tasks and focusing on units. Finally, it has a variety of utility functions that are called by the rest of the program.

## Initialization Code
Starting immediate after the `(Eurisko)` function, the `(InitializeEurisko)` function starts by setting a number of global variables to empty lists. Then, if instructed to fully initialize, it iterates over the properties of every unit to define them as slots, and then again over every unit to define any unused slots. If not instructed to fully initialize, it only defines used slots. Then it checks for new units defined in earlier runs and queries if they should be eliminated, and if values filled in in earlier runs should be removed, if any are present. Finally, it displays some basic stats on the system.

## Main Loop

The main loop consists of two main workhorse functions, `(WorkOnUnit)` and `(WorkOnTask)`, and some functions `(Start)` and `(CycleThroughAgenda)` to loop through them. `(WorkOnUnit)` is run when the program has no other tasks on the agenda, and starts by finding the set of units that haven't been focused on since the start of the program or the last time it focused on every unit, picks out the unit with highest worth, and checks if any heuristcs will add tasks based on it. The `(WorkOnTask)` function cycles through every heuristic three times, first for `IfAboutToWorkOnTask`, then for `IfWorkingOnTask`, and finally for `IfFinishedWorkingOnTask`, to see if they will trigger and perform any behavior.

## Utility Functions

There are approximately a million of these, and they are called from just about every other portion of the function for dozens of different reasons. They include: Functions for getting definitions or algorithms from units, functions for running said definitions or algorithms, functions for choosing from lists either randomly or based on criteria, functions for appraising units, functions for generalizing parts of units, and much, much more.