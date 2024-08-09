## Overview
This page covers Heuristics as outlined in Lenat's Dec 1981.
The heuristics mentioned in this article seem to be a collection of AM heuristics and a collection of theoretical heuristics that were meant to be in Eurisko. (The code available does not necessarily use these heuristics, either in the same designation H_nn_ or at all)

## Heuristics

The heuristics below are outlined with their H_nn_ designation and page number in ```(6)``` to easily find inside the document. (Note: Page numbers in the document exclude the title page, so you may need to add 1 to see it when viewing digitally)
When available in the text, I have added a copy of Lenat's natural language explanation for the heuristic. When necessary I added additional '''new lines'' for readability.

### H1 (6)
IF ```f:AxA -> B```,  
THEN define ```g: A -> B``` as ```g(x) = f(x,x)```  
#### Description
For example, consider heuristic H1 [...]. It says that if a function f takes a pair of A's as arguments, then it's often worth the time and energy to define g(x)=f(x,x), that is, to see what happens when f's arguments coincide.  
If f is multiplication, this new function turns out to be squaring; if f is addition, g is doubling.  
If f is union or intersection, g is the identity function; if f is subtraction or exclusive-or, g is identically zero.  
Thus we see how two useful concepts (squaring, doubling) and four fundamental conjectures might be discovered by a researcher employing this simple heuristic.  
Application of H1 is not limited to mathematics of course; one can think of Compile(x,x) [i.e. optimizing compilers written inefficiently in the language they compile, and then processed by themselves]; Kill(x,x) [i.e., suicide]; Ponder(x,x) [i.e., self-awareness]; and even Apply(x,x) [i.e., the activity we are now engaging in].  

### H2 (6)
IF ```f:A -> B```, and there is some extremal subset b of B,  
THEN define and study f<sup>-1</sup>(b)
#### Description
Elsewhere [Lenat 79], we describe the uses for heuristic H2[...], which says to investigate the inverse image of known extrema.  
If f is _Intersection_, H2 says it's worth considering pairs of sets which map into extremal kinds of sets. Well, what's an extremal kind of set? Perhaps we already know about extremely small sets, such as the empty set.  
Then the heuristic would cause us to define the relationship of two sets having empty intersection -- ie.e disjointness. 
If f is _Employed-as_, then the above heuristic says it's worth defining and naming, and studying the group of people of people with no jobs (zero is an extremely small number of jobs to hold), the group of people who hold down more than one job (two is an extremely large number of jobs to hold).  
If f is _Divisors-of_, then the heuristic would suggest defining the set of numbers with no divisors, the set of numbers with one divisor, with two divisors, and with three divisors. Third of these four sets is the concept of prime numbers.`


