# Knowledge Base

This is the code that tracks what the program has discovered. It is comprised of a number of units, each of which has a number of properties, including a worth value that is used by the program to decide what to prioritize. These units are interrelated, and the program does some truth maintenance on them, but not very much.

## Units
Each unit is represented as an object (A lisp atom?) with a number of properties, represented as `SlotName: Value` pairs. Slots are represented as units, as are most but not all values. AT the moment, the starting units are all created by lisp code using some variation of PUTPROPS, including the heuristics.

## Slots

Slots are divided into Criterial and NonCriterial sets. They all define functions to return their values from units, if those functions are not already defined elsewhere. Some slots have SubSlots, representing specialized versions, such as Defn, which has FastDefn, UnitizedDefn, RecursiveDefn, IterativeDefn, CompiledDefn, SufDefn, and NecDefn, multiple of which can be present on the same unit.

## Adding and Removing Units

Units can be added and remove by heuristics, and this does not seem to cause problems in the Medley Interlisp version of the program, though it does for the Common Lisp version - a function of the Interlisp Language, perhaps?