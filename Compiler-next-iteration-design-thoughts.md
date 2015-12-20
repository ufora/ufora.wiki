# On Judgments and Programs

Given a piece of dynamically typed code, and some values we want to run
through that code, we want to find a good description of what a statically
typed program that could process that same code would look like. In general,
this is a hard problem because dynamically typed code can be hard to reason
about.  This document describes an approach to solving this problem based on
calculations involving "Judgments", which are descriptions of sets of values,
and "Bundles" which are algebraic descriptions of paths running through code.

## Example

Consider the following python function:

	def sum(x):
		y = 0
		while x > 0:
			y = y + x
			x = x - 1
		return y

Because python is dynamically typed, we'll get different semantics if we call
`sum` with  an integer or a float. More importantly, if we call `sum` with a
specific integer, we can calculate the actual value this function returns
and embed it in the compiled code.

This can quickly become complex. Consider the function

	def sumTuple(t):
		res = 0
		for ix in xrange(len(t)):
			res = res + t[ix]
		return res

If we call `sumTuple` with a tuple of four integers, and we're holding those
four integers in four registers, we'd like for this function to resolve to the
obvious four operations. On the other hand, if we call `sumTuple` with a
large number of different tuples, each of which has different numbers of
values (and is held as a pointer to a data structure in memory) then we would
like to represent this as a loop.

This implies that the same function may have completely different 
representations depending not only on the type of arguments we supply to it,
but also depending on the way we are using it.

The central tension here is when we see "x+1" in code, and we know that  "x"
is 0, should we propagate that information into the compiler, or should we
treat the resulting value as just "integer"? If we do propagate it, then it
may provide us additional helpful information - for instance, if it's used as
a tuple index, or as a branching conditional, then knowing the actual  value
may tell us a great deal about the resulting values flowing through the
program. On the other hand, if it's a value being accumulated in a loop (say,
`y` in our function `sum`), then the value is simply going to be mixed with
other integers in the next step, and there is little profit in knowing the
exact value.

Deciding the appropriate level of information to keep in the compiler is
one of the central difficulties faced by the Ufora compiler.

## Motivating guidelines and constraints

As we consider a system that attempts to reason about this kind of code,
there are a few guiding design principles that we want to keep in mind:

* Compile times need to be kept under control. In the case of exploding
complexity, the Ufora compiler should bail rather than producing too much
code.

* We shouldn't pay a penalty for refactoring code. There's nothing
semantically special about the values entering a function body versus the ones
flowing through a while loop in the central body. If two callers use the same
function in entirely different ways, their uses should dictate how the
function is compiled.

* Whether a value is used in a "typelike" or "valuelike" in the compiler
should be relatively obvious to a programmer reasoning about the code. As a
result, we should tune our program to search for obvious and valuable cases of
this behavior and avoid overly long search algorithms with high complexity.

* Values being propagated through the compiler should do so in relatively
simple ways - simple chains of code, and simple loops that unroll across data
structures in simple ways.

* If code really looks "statically" typed, the compiler should recover that.

* If variables can take on multiple types through the course of a calculation,
we should expect the compiler to agressively relax to "interpreter" code that
uses lots of boxing to hold values.

## Judgments, Axioms, and CFGs

In the terminology we use in the Ufora compiler, we are concerned with
reasoning about the action of "CFGs" on Ufora values. A "CFG" (meaining
Control Flow Graph) is simply  a set of instructions to be performed on a
collection of boxed values. A CFG has a finite number of nodes. Each node has
a number of values labeled x1, ... xn, and an operation, which performs a
single manipulation of those values and then provides a set of "continuations"
indicating what to do with the resulting value. The details of the
instructions in a  CFG aren't particularly relevant - the set of operations
that can be performed is  simplified to make the compiler implementation
tractible, but can express the full set of behaviors you see in a python AST.

Most operations in a CFG are 'apply' operations, which mix values together to
produce  new values.  For instance, the expression "o + 1" will parse to a
node in the CFG that will produce the tuple `(o, \`Operator, \`+, 1)`. This
tuple is then passed to the Axioms object, which decides how to resolve the
apply node to a specific value, and whether the resulting value is an
exception or a normal result. For instance, if "o" is a FORA integer, then the
Axioms will route this to native integer arithmetic. If "o" is an object (say,
an instance of a class), then the Axioms will expand this to a function call.

The crucial point here is that the Axioms object completely determines the 
semantics of every apply operation in the program, and more importantly, 
abstracts it away from the compiler subsystems. All the details of how
objects interact with each other are encapsulated in the Axioms object.

This use of the Axioms object is initially triggered within the interpreter.
The Axioms object also provides services to let us manipulated "Judgments",
providing services to let us reason about sets of values. This is what we use
in the compiler to produce machine code.

A "Judgment" simply refers to a set of Ufora values. For instance, the set
consisting only of the integer 1 is a valid judgment, which we write as `1`.
Similarly, judgments can express things like "all integers" which we write as
`{Int64}`, or "all values", which we write as `*`. Judgments become more
complex when we consider tuples and objects. Tuples are collections of values.
For instance, we can consider the judgment `({Int64},{Int64})` which consists of
all tuples of two integers. We might also write `(*, 1, ...*)`, which means
"all tuples with at least two elements, the second of which is the integer 1".

The Axioms object is expected not only to provide implementations for specific
values at runtime, but also to provide calculations on judgments. For instance,
we may request from Axioms to know what will happen with the apply tuple
`({Int64}, \`Operator, \`+, {Int64})` and be told that this will expand to
a machine code axiom that returns a value matching the judgment `{Int64}`.

The details of the judgments and axioms, and how they interact are abstracted
away from the core compiler infrastructure. They do, however, obey some basic
rules. One judgment J1 is said to "cover" another judgment J2 if all values
that match J2 also match J1. The Axioms object is expected to provide
responses to queries in a way that lines up naturally with the "coverage"
rules. For instance, if the tuple judgment J2 covers J1, then `A(J2)` should
cover `A(J1)`, where `A(J)` means "the judgment that covers all the values we
get if we evaluate tuples that match J".  This is a fairly natural idea: J2
encapsulates all the values that J1 encapsulates, so the outputs of the Axioms
on all of the values in J1 should be represented in  A(J2).

## Reasoning

So now let us consider our function 

	def sum(x):
		y = 0
		while x > 0:
			y = y + x
			x = x - 1
		return y

which we call with the number 10. Elsewhere in Ufora, this python function is
expanded to a CFG which proceeds by repeatedly calculating the three axioms
	
	A(x, `Operator, `>, 0)
	A(y, `Operator, `+, x)
	A(x, `Operator, `-, 1)

Upon entering the loop, we have the judgments `x=10` and `y=0`, from which it
is possible to completely simulate the state of the loop, if we so
choose. If we do so, we'll see each of the axioms expanded in turn with
different values, and we'll end up with several different judgment assignments
at each instruction.

On ther other hand, if we were to relax these two judgments to `x={Int64}` and
`y={Int64}` at the entry point to the loop, we would see that after simulating
the three instructions, we return to exactly the same starting position. This
is because the natural typing assignment here is to put "integer" on
everything, in which case we end up with a nice, simple closed graph with
exactly one judgment on every instruction.

This is fairly obvious to us on inspection, but how do we determine this in an
automated way? An obvious solution to try is to try simulating the
instructions in the graph with different levels of specialization. This
quickly becomes a problem, however, when we have lots of values floating
around simultaneously: we end up with an exponential number of combinations to
try.

## Bundles

As a way of combatting the exponential size of the possible set of judgments
we could choose to simulate, we can consider simulating on algebraic functions
of judgments which we call "bundles". 

A bundle is a function from a finite set of boolean variables into a judgment
with the constraint that flipping a marginal boolean input from "off" to "on"
makes the resulting judgment tighter. More precisely, a bundle is a function
from a vector of booleans "v" that's one of

* a constant judgment
* a function of the form "f(v) = J if !(v_1 && v_2 && ... v_n) else B(v)" where "B" is a bundle
all of whose possible outputs are covered by "J".
* a function of the form "f(v) = (B1(v), B2(v), ..., BN(v))" where B1 through BN are bundles and
the resulting judgment is a tuple judgment consisting of their outputs.

Given any single judgment, we can form the "canonical" bundle that allows us
to express all possible relaxations.  For instance, the tuple judgment (1,2)
has the canonical bundle

	* if !x else 
		(* if !x0 else {Int64} if !x00 else 1, * if !x1 else {Int64} if !x10 else 2)

By controlling the variables `x`, `x0`, `x00`, `x1`, and `x10`, we can produce
any of the ten possible relaxations of the judgment (1,2).

## Bundles and axioms.

If we now consider the expression `x+y`, where we have such a bundle for the 
tuple `(x,y)`, we would get a bundle for the resulting judgment:

	* if !(x0 && x1) else {Int64} if !(x00 && x10) else 3

which precisely encapsulates the structure of the arithmetic operation. More 
importantly, if we have two independent arithmetic operations that proceed in
sequence, this structure decouples them.

Similarly, if we have the tuple bundle

	x = (* if !x0 else {Int64} if !x00 else 1, * if !x1 else {Float64} if !x10 else 2.0)

and the value bundle

	y = * if !y0 else {Int64} if !y00 else 1

and we write x[y], we'll get an output judgment of

	* if !(x0 && x1 && y0) else {Int64|Float64} if !(y00) else {Float64} if !x10 else 2.0

Note that we didn't represent the combinations {Int64|2.0} or {1|Float64}.
This is because our functional form doesn't represent all boolean functions -
it requires a strict hierarchy, and when we are forming the rules for each
axiom, we must take this into account so that the cases we really care about
(namely register selection from a tuple, and constant propagation) are 
accurately represented.

## Simulating using Bundles

Now, on the entry to a function, we can simulate each instruction by tracking
a bundle of its inputs and outputs. The bundles cannot perfectly represent
all possible states, but they must cover them accurately from instruction
to instruction.

Many instructions can flow to multiple paths depending on the data within them
(e.g. a branch instruction). We can proceed by building a tree representing all
possible pathways through the graph. This could be quite large, so for the moment
assume we search forward and stop as soon as we see an instruction we've seen
higher up in the tree.

Note that during the course of propagation, we may not have enough information
to proceed without some of the flags being switched on definitely. For instance,
in a "x+y" instruction, we cannot have 'x' or 'y' be a '*' judgment and continue
a simulation, because we simply do not know enough to say anything about the 
instruction. As a result, every node in the tree carries with it a set of flags
that are assumed to be on.

On such a tree, we can compute some interesting properties. For instance, we can
look at each axiom and determine which flags need to be on for the axiom to be
well identified. Taking the union of these, we can determine which flags produce
a "compiled" tree.

In the case of a simple loop, we will see the bundle at the last instruction of
the loop attempting to flow into the loop conditional. At this point, we can compare
the bundle flowing into the conditional instruction to the bundle at the conditional
instruction itself. Here we can quite clearly see for which flags in the bundle the
loop is closed.

We are given two such functions: f_source and f_incoming, where 'f_source'
gives the judgment high in the tree, and f_incoming gives it in the more
specific version of the instruction that's trying to flow back into f_source.
We want to determine for which sets 'v' f_source(v) covers f_incoming(v).
Imagine we have an existing candidate 'v0' for which f_source(v0) does not
cover f_incoming(v0). f_incoming(v0) can be made more precise only by flipping
specific switches. We can determine exactly which switches we would need to
flip in order for f_incoming(v0) to be covered by f_source(v0). If no such
switches are available, then there is no solution. Otherwise, we can determine
the set, and this becomes our new guess for v0 (call it v1). The resulting
f_source(v1) may now be more precise than f_source(v0), in which case we can now 
repeat the process.

## Merging paths

During the course of program execution, it's common that there are many possible
paths through the CFG, and that these paths may have different judgments on the
variables in scope.

Consider the following code

	if x:
		toCall = f
		arg = (1,2,3)
	else:
		toCall = g
		arg = “hi”

	return toCall(arg)

Then we can see that depending on which path we take, we'll end up with very
different instructions when we call `toCall(arg)`.  If we track these two
paths as completely separate nodes in the graph, then we will always call 'f'
with a tuple and 'g' with a string.  On the other hand, if we were to collapse
these two paths to a single node, in which 'toCall' was represented as the
judgment "f|g" and arg was represented as  "(1,2,3)|'hi'", then the mixing
would cause us to generate paths in which f could be called with strings and g
with tuples tuples, neither of which would ever occur during real program
execution.

It might be tempting, therefore, to always represent distinct typing diagrams
with separate notes. However, this can produce a very large number of nodes.

For instance, consider the code

	def f(v):
		x0 = 0
		x1 = 0
		x2 = 0

		for e in v:
			if e < 1.0:
				x0 = x0 + e
			elif e < 2.0:
				x1 = x1 + e
			elif e < 3.0:
				x2 = x2 + e
		return (x0, x1, x2)

if we call this with a vector of float, then the variables x0 ... x2 will take
on both int and float values. If we retain all the possible pathways and typing
judgments, then we'll end up with 8 (e.g. 2^3) possible states enumerating all
three combinations of int and float across 3 variables.  This problem is obviously
exacerbated if there are more variables, or more possible types. 

In this case, the central question is how to detect that we'd rather represent
all these variables as a union of "int | float".  Furthermore, note that the
case where it's all floats is an attractor (once all the variables are all
float they'll stay all floats). In this case, a good implementation will
periodically check whether all values are floats and go to a "float only"
implementation that doesn't need the union. But for the moment, the key
problem is how to decide that our representation needs to be "int | float", or
"0 | float".

The natural way to do this is to extend our representation of bundles to
include a set of "selectors". Selectors are a separate set of boolean
variables that determine select between two alternative judgments. So now, a
"bundle" consists of f(v, s) where 'v' contains the judgment variables and 's'
contains the selectors. For any given assignment of 's' values, the
monotonicity of 'bundle' still holds.

More formally, a bundle is now one of

* a constant judgment J (this is called a "constant" term)
* "if !(v_i1 && v_i2 && ...) J else B(v,s)" for some bundle B covered by J for all v,s. (this is called a filter term)
* "if s_i then B1(v,s) else B2(v,s)" (this is called a "selector" term)
* "(B1(v,s), B2(v,s), ...)" for bundles B1 through Bn (this is called a "tuple" term)

A bundle is considered simple if it doesn't depend on 's' at all, and
"decoupled" if there are no nested "s" terms (e.g. within any "selector" term
all dependent bundles are simple). This distinction is important because much
of the complexity we can encounter comes from actions on coupled judgments.
When they get too complex, we need to simplify them by "decoupling" them.
Ultimately, we are attempting to place a fixed complexity level on the bundles
we're considering.

For instance, reasoning about the code above might produce a bundle like this:

	if s_0 then (
		if s_1 then (
			if s_2 then (int, int, int)
				else	(float, int, int)
			) 
		else (
			if s_2 then (int, float, int)
				else	(float, float, int)
			)
		)
	else (
		if s_1 then (
			if s_2 then (int, int, float)
				else	(float, int, float)
			) 
		else (
			if s_2 then (int, float, float)
				else	(float, float, float)
			)
		)

this would result naturally in the reasoning process, since at each level
we'll end up forking, duplicating the bundle, and inserting a different term
in the left and right branches. This mimics the state space that would be
produced if we represented each of the 8 possible paths through the body of 
the loop.

Instead, we'd like to collapse it to 

	(int if s_2 else float, int if s_1 else float, int if s_0 else float)

where the complexity is linear in the number of terms (rather than exponential).

TODO: 
* enumerate some simple operations on bundles with selectors. E.g. tuple operations,
arithmetic operations.
* describe how to merge two pathways.
* there is a distinction between two paths merging, and a single path passing through
the same node twice. We need to explore these two different cases and determine when
we can feed a path back into itself.



