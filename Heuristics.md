# Heuristics

This is the code that adds to the knowledge base. All heuristics are represented as units, so they are additionally part of the knowledge base, and can be modified and added to by the program as it runs, albeit very imperfectly.

## `(WorkOnUnit)` Heuristics vs `(WorkOnTask)` Heuristics

Heuristics can be divided into two different categories, those that work on units and those that work on tasks. Unit heuristics trigger when the program focuses on a unit, using two relevancy functions, `IfPotentiallyRelevant` and `IfTrulyRelevant`, which trigger in sequence, with the second being more expensive. Task heuristics trigger in three phases, first for `IfAboutToWorkOnTask`, then for `IfWorkingOnTask`, and finally for `IfFinishedWorkingOnTask`.

## `ThenParts`

After triggering, Heuristics will execute a series of `ThenParts`, pieces of code that enact some kind of change upon the system. These parts are, in order: `ThenCompute`, `ThenModifySlots`, `ThenConjecture`, `ThenDefineNewConcepts`, `ThenDeleteOldConcepts`, `ThenAddToAgenda`, and `ThenPrintToUser`. Every heuristic has at least one of them, but no heuristic has all of them.

## Heuristic List

The list of heuristics, at present, is as follows: `H1`, `H5`, `H6`, `H3`, `H4`, `H7`, `H8`, `H9`, `H10`, `H11`, `H2`, `H12`, `HAvoid`, `HAvoid2`, `HAvoid3`, `H13`, `H14`, `H15`, `H16`, `H17`, `H18`, `H19`, `HAvoid2AND`, `HAvoid3First`, `HAvoidIfWorking`, `H5Criterial`, `H5Good`, `H19Criterial`, `H20`, `H21`, `H22`, `H23`, `H24`, `H25`, `H26`, `H27`, `H28`, and `H29`. There are additional references to `H1-6`, but this heuristic seems to have been deleted, and have no actual code associated with it, though the program still tries to run it.