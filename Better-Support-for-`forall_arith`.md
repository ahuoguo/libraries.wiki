forall_arith is nice to have since we do not want to wrap every arithmetic expressions with named functions. With out forall_arith, we might need to communicate the named functions in different modules means the same thing (see [this proof](https://github.com/ahuoguo/libraries/blob/upstream/src/NonLinearArith/Internals/MulInternals.rs#L71C1-L71C1)). I tried to use the `forall_arith` feature in some proofs for experiment (mostly marked with a comment `// experimental`). However, there are still some support of forall_arith that I want to see.

1. In a forall_arith, you cannot trigger a normal function anymore. (met this issue when traslating [this lemma](https://github.com/dafny-lang/libraries/blob/master/src/NonlinearArithmetic/Internals/ModInternals.dfy#L50)

2. You cannot have `assert forall_arith |x: int| ... by { ... }` ([this lemma](https://github.com/dafny-lang/libraries/blob/master/src/NonlinearArithmetic/Mul.dfy#L472)). This is also raised by [Jay L](https://github.com/verus-lang/verus/discussions/601).

3. Performance seems to vary a lot

```
// experimental
pub open spec fn mul_auto1() -> bool
{
    &&& forall_arith(|x:int, y:int| #[trigger](x * y) == y * x)
    &&& forall_arith(|x:int, y:int, z:int| #[trigger]((x + y) * z) == x * z + y * z)
    &&& forall_arith(|x:int, y:int, z:int| #[trigger]((x - y) * z) == x * z - y * z)
}

// cannot be proven
pub proof fn lemma_mul_auto1()
    ensures  mul_auto1()
{
}

/// groups distributive and associative properties of multiplication
pub open spec fn mul_auto() -> bool
{
    &&& (forall |x:int, y:int| #[trigger]mul(x, y) == mul(y, x))
    &&& (forall |x:int, y:int, z:int| #[trigger] dist_left_add(x, y, z) == dist_right_add(x, y, z))
    &&& (forall |x:int, y:int, z:int| #[trigger] dist_left_sub(x, y, z) == dist_right_sub(x, y, z))
}

/// proves that mul_auto is valid
pub proof fn lemma_mul_auto()
    ensures  mul_auto()
{
    // lemma_mul_commutes();
    // lemma_mul_distributes();
}
pub open spec fn dist_left_add (a: int, b: int, c: int) -> int
{
    (a + b) * c
}

pub open spec fn dist_right_add (a: int, b: int, c: int) -> int
{
    a * c + b * c
}

pub open spec fn dist_left_sub (a: int, b: int, c: int) -> int
{
    (a - b) * c
}

pub open spec fn dist_right_sub (a: int, b: int, c: int) -> int
{
    a * c - b * c
}

pub open spec fn mul (a: int, b: int) -> int
{
    a * b
}

```