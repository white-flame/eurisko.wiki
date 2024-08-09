## Overview
This page covers Heuristics as outlined in Lenat's Nature of Heuristics Article from Dec 1981.
The heuristics mentioned in this article seem to be a collection of AM heuristics and a collection of theoretical heuristics that were meant to be in Eurisko. (The code available does not necessarily use these heuristics, either in the same designation H_nn_ or at all)

## Heuristics

The heuristics below are outlined with their H_nn_ designation and page number in ```(6)``` to easily find inside the document. (Note: Page numbers in the document exclude the title page, so you may need to add 1 to see it when viewing digitally)  
In addition the Eurisko equivalent will be noted in ```[]```.  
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

### H3 (8)
IF the range of one operation has large intersection with the domain of a second,  
   and they both have high worth,  
   and either there is a conjecture connecting them or the range of the second operation has a large intersection with the domain of the first,  
THEN compose them and study the result.  
#### Description
So by a heuristic, from now on, we shall  
mean a contingent piece of guiding knowledge, such as H3 [...], rather than an
unconstrained Polya-esque maxim like H4.

### H4 (8)
Compose two operations and study the result.
#### Description
[NOTE: The text seems to indicate this is not a used heuristic.]

### H5 (12)
IF task is to find ```Examples(f)```, ```f Is-a Pred```, and ```Defn(f)``` exists,  
THEN apply ```Defn(f)``` to random entries on ```Examples(Domain(f))```
#### Description
One relevant heuristic, H5 (see Figure 7) said to look at the domain of Set-Equality (which was pairs of sets), look at the Sets concept look at its Examples slot, pick (randomly) a pair of sets from there, and feed them as the input to the definition of Set-Equality, thereby producing an output of either T (true) or NIL (false). By this method, a few examples of Set-Equality were found, but hundreds of non-examples were rejected in the process --after all, very few random sets are equal to each other. This illustrates how a few entries for the Examples slot of Set-equality were recorded.

### H6 (12)
IF a few Examples(x) are found, but over 90% are Non-examples,  
THEN (someday) define and study various Generalizations of x

### H7 (12)
IF task is to generalize f, f Is-a Op of any kind,
and one Defn(f) has two or more conjoined recursive calls on f,  
THEN define a new Op similar to f but with one conjunct excised

### H8 (19)
IF you are guessing the truth of a conjecture,  
THEN draw a diagram and see if it holds in that analogic model

### H9 (19)
IF one quantity is spoken of as a function of another,  
THEN graph it, and visually inspect the graph

### H10 (19)
IF you are stumped for a solution,  
THEN ask a human expert for the answer

### H11 (19)
IF you are stumped for a solution,  
THEN do a realtime simulation to obtain an approximate answer

### H11 (19) [Yes, 2 elevens are shown in the paper]
IF you are stumped for a solution,  
THEN axiomatize the problem and apply the Resolution method

***
Below are Heuristics specifically set out after introducing Eurisko
***

### H12 (31)
IF the results of performing f have always been numerous and worthless,  
THEN lower the expected worth of f

This heuristic is vaguely similar to H2, in our version of the Eurisko code.

### H13 (31)
IF the results of performing f are only occasionally useful,  
THEN consider creating new specializations of f by specializing some slots of f

This heuristic is roughly analogous to H1, in our version of the Eurisko code.

### H14 (31)
IF a newly-synthesized concept has slots that coincide in value with
those of an already-existing concept,  
THEN the new concept should be destroyed because it is redundant.

This heuristic is roughly analogous to H19, in our version of the Eurisko code.

### H15 (32)
IF the results of performing f are only occasionally useful,  
THEN consider creating new specializations of f
by specializing some criterial slots of f

This heuristic is roughly analogous to H5-Criterial, in our version of the Eurisko code.

### H16 (32)
IF the results of performing f are only occasionally useful,  
THEN consider creating new specializations of f
by specializing some highly-rated slots of f

This heuristic is roughly analogous to H5-Good, in our version of the Eurisko code.

### H17 (32)
IF modifying any "IF-"part of a heuristic H,  
THEN don't replace "AND" by any other predicate

This heuristic has no obvious analogues in our version of the Eurisko code.

### H18 (32)
IF a newly-synthesized concept has criterial slots that coincide in
value with those of an already-existing concept,  
THEN the new concept should be destroyed because it is redundant

This heuristic is roughly analogous to H19-criterial, in our version of the Eurisko code.

### H19 (37)
IF (for many units v) most of the entries on u.r are also on u.s,  
THEN-ASSERT that r is a subslot 1 of s (with justification Hl9)

### H20 (37)
IF a concept v is created with a value in its DefinedUsing slot,  
THEN place that value in u's GoodConjecUnits slot (justif= H19)

### H21 (40)
IF most units in the system have very large s slots
(i.e., have many entries stored therein)  
THEN propose a new task: replace s by new specializations of s

### H22 (40)
IF a slot s is very important, and all its values are units,  
THEN-CREATE-NEW-KIND-OF-SLOT which contains
"all the relations among the values of my s slot"

### H23 (40)
IF the problem is a geometric one,  
THEN draw a diagram

### H24 (40)
IF most units have most of their possible slots filled in,  
THEN shift from property lists to record structures

### H25 (40)
IF some operation is performed frequently
THEN shift to a representation in which it is inexpensive to perform

### H26 (41)
IF (for many units v) the s slot of v contains the same values v<sub>i</sub>,  
THEN-ADD-VALUE v<sub>i</sub> to the ExpectedEntries slot of
the Typical-s-slot unit.

### H27 (41)
IF a concept u gets entries X and Y on its GoodConjecUnits slot,  
THEN-PREDICT: u will also eventually get Inverse(X), Inverse(Y),
and Compose(X.Y) there as well.