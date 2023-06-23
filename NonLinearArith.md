## Specification of the NonLinearArith Library

### What is MulInternal Doing?

### The `auto` suffix

Every lemma comes in 2 forms: 'lemma_property' and 'lemma_preperty_auto'. The
former takes arguments and may be more stable and less reliant on Z3
heuristics. The latter includes automation and its use requires less effort.

For example, We have these two properties that show the recursive addition defintion of multiplication is the same as product 

```
proof fn lemma_mul_is_mul_recursive(x: int, y: int)
    ensures (x * y) == mul_recursive(x, y)
{
    ... proof ...
}

proof fn lemma_mul_is_mul_recursive_auto()
    ensures forall |x: int, y: int| x * y == mul_recursive(x, y)
{
   ... proof ...
}

```
