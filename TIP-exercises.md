# Exercise 1

1. Implement the missing part (i.e. the `visit` method) of the `TypeAnalysis` class in the TIP implementation. (Hint: use pattern matching on node and invoke `unifyAndRecord` for the associated constraints.)
2. Explain how the `unify` method in `UnionFindSolver` works. (An important part of this is an invariant about which terms can be roots.)

# Exercise 2

We extend the tiny imperative language with array operations. Array values are constructed using the expression syntax:

    { E1, E2, ..., Ek }

(for k= 0) and individual elements are accessed using the expression syntax:

    E1[E2]

The type system is extended with a corresponding array type constructor:

    t ? t[]

1. Define appropriate type constraints for arrays.
2. Extend the TIP implementation (including the parser and type analysis) with support for arrays.

As a test program, infer the type of `z` in the following program:
```
    var x,y,z;
    x = {2,4,8,16,32,64};
    y = x[x[3]];
    z = {{},x};
    z[1][2] = y;
```

# Exercise 3

Implement a method in TIP that can check whether an operation as defined in the `absPlus`, `absMinus`, etc. tables in `SignLattice` in `SpecificLattice.scala` is monotone. (Optional: add a test script to test that all the tables in `SignLattice` are monotone.)

# Exercise 4

Implement the `transfer` method in the `IntraprocSignAnalysisTransferFunctions` class. (Expected: around 25 lines of code.)

# Exercise 5

Implement the class `PowersetLattice` in `GenericLattices.scala`. (A simple solution requires only 2 lines of code.)

# Exercise 6

Implement the missing parts in `LiveVarsAnalysis`.

# Exercise 7

Implement the reaching definitions analysis (this can be done with around 50 lines of code). 

# Exercise 8

Implement the very busy expressions analysis.

# Exercise 9

Assume we want to build an optimizing compiler for TIP. As part of this, we want to infer a type for each variable: `bool` (1 bit), `byte` (8 bit signed), `char` (16 bit unsigned), `int` (32 bit signed), `bigint` (any integer), or `any` (e.g. a pointer or a function). Naturally, we don't want to waste space, so we prefer e.g. bit to int if we can guarantee that the value of the variable can only be 0 or 1. As an extra feature, we introduce a cast operation in TIP: an expression of the form `(T) E` where `T` is a type and `E` is an expression. At runtime, a cast expression evaluates to the same value as `E`, except that it aborts program execution if the value does not have type `T`.

1. Define a suitable lattice. (Remember that we work with lattices at different levels - here we ask for the lattice used for the analysis of an entire program, not the one for individual abstract values.)
2. Define suitable constraints (also called transfer functions) for the various TIP operations. (We here consider TIP without pointers and function calls.)
3. Write a small but nontrivial TIP program that gives rise to several different types, and argue briefly what result your analysis will produce for that program.
4. Implement your analysis.

# Exercise 10

Finish the implementation of the `widen` method in `IntervalAnalysisWorklistSolverWithWidening`. (Expected: 13 lines of code.)

# Exercise 11

Implement the two missing parts in `InterprocSignAnalysisFunctions`.

# Exercise 12

`ControlFlowAnalysis.scala` contains a partial implementation of the control flow analysis for TIP, using `CubicSolver`. Implement the missing parts of `ControlFlowAnalysis`.

# Exercise 13

Implement the missing parts in `AndersenAnalysis`.

# Exercise 14

Implement the missing parts in `SteensgaardAnalysis`.