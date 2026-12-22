# Frama-C and ACSL Exercises

Small C programs for practicing formal reasoning about conditionals, loops, arrays and function contracts using Frama-C. Comments with ACSL annotations describe assumptions, postconditions and loop invariants.

## Repository structure

| Directory | Content |
| --- | --- |
| `If/Else/` | Six conditional-branch exercises |
| `Lab/` | Five lab verification problems |
| `Loop/` | Array doubling, bubble sort, maximum/search, swapping and sum calculations |

For example, `Loop/SumOfIntegers.c` specifies a nonnegative input, a formula for the return value and an invariant relating the accumulator to the loop position.

## Analysis workflow

Install Frama-C and configure a compatible proof solver according to its documentation. From the repository root:

```bash
frama-c -wp Loop/SumOfIntegers.c
frama-c -wp Loop/BubbleSort.c
```

Each exercise is independent. Inspect the generated proof obligations and solver results; the presence of ACSL annotations does not mean every obligation is discharged. Run the C compiler only as appropriate for examples that define an executable entry point.

This is a learning collection. Proof results, solver versions and runtime behavior were not revalidated in this documentation review.
