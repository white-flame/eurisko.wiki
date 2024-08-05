# Program Structure

The Eurisko program has three main components - the code for running the program, the knowledge base it works upon, and the heuristics it uses to add to that knowledge base.

## [Main Program Code](https://github.com/white-flame/eurisko/wiki/Main-Program-Code)

This is the code that actually runs the program. It has several components. First, it has the initialization code, which iterates through the knowledge base and does some basic truth maintenance, setup, and error checking. Then it has the code for running the programs main loop, and repeatedly working on tasks and focusing on units. Finally, it has a variety of utility functions that are called by the rest of the program.

## [Knowledge Base](https://github.com/white-flame/eurisko/wiki/Knowledge-Base)

This is the code that tracks what the program has discovered. It is comprised of a number of units, each of which has a number of properties, including a `worth` value that is used by the program to decide what to prioritize. These units are interrelated, and the program does some truth maintenance on them, but not very much.


## [Heuristics](https://github.com/white-flame/eurisko/wiki/Heuristics)

This is the code that adds to the knowledge base. All heuristics are represented as units, so they are additionally part of the knowledge base, and can be modified and added to by the program as it runs, albeit very imperfectly.