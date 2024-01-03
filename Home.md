Welcome to the Eurisko wiki! It's open for people to post their knowledge & discoveries about the original code base.

Small snippets of info & observations are welcome on this page, larger pages can be found on the right.

## RLL
It appears that RLL was an editing environment of sorts, and one that Lenat et al did not feel met its goals. There's no indication of any RLL input files in the saildart archive. I grepped the entire thing for unique Unit names, and nothing but EUR and dribble files came up. So the Units established in the EUR file were likely created in situ and don't have a smaller canonical representation that expanded into the large DEFPROPS forms. Similar grepping also makes it highly unlikely that the Traveler heuristics are present in SAILDART, but rather only some output reports. :-( - wf

## Execution
"EURISKO would run all night, said Feigenbaum. Each morning, Lenat would pick a few best moves. EURISKO continued searching; Lenat continued evaluating and pruning the searches daily, for months. Together, Lenat and EURISKO found an unexpected winning move in the huge game search space that he took to the world championship, and won." From [nih.gov](https://nihrecord.nih.gov/2019/11/15/feigenbaum-searches-signs-computer-creativity)

AM simply ran until it ran out of RAM. Eurisko might operate the same way, with no noticeable exit state. The Medley Interlisp version blows the stack at some point, meaning the datastructures might have gotten too large to traverse recursively... or it could be a bug. - wf

## Files
From Stephen Kaisler: "For EUR: AllHEU-1 and AllHEU-2 are related to its operation, FLEETC and FLEETQ are specifications for ships for the Naval competition that Doug used EURISKO for." - wf