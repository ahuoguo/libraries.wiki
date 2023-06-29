forall_arith is nice to have since we do not want to wrap every arithmetic expressions with named functions. With out forall_arith, we might need to communicate the named functions in different modules means the same thing (see [this proof](https://github.com/ahuoguo/libraries/blob/upstream/src/NonLinearArith/Internals/MulInternals.rs#L71C1-L71C1)). I tried to use the `forall_arith` feature in some proofs for experiment (mostly marked with a comment `// experimental`). However, there are still some support of forall_arith that I want to see.

Note: In add_auto and future branches, I'm using the `quant_arith` branch of verus for triggering arithmetic expressions. Please update to the verus if you want to run some of the examples.

1. In a forall_arith, you cannot trigger a normal function anymore. (met this issue when traslating [this lemma](https://github.com/dafny-lang/libraries/blob/master/src/NonlinearArithmetic/Internals/ModInternals.dfy#L50)

2. You cannot have `assert forall_arith |x: int| ... by { ... }` ([this lemma](https://github.com/dafny-lang/libraries/blob/master/src/NonlinearArithmetic/Mul.dfy#L472)). This is also raised by [Jay L](https://github.com/verus-lang/verus/discussions/601).  
Update: `forall_arith` is going to be a subset of `forall`. See this [PR](https://github.com/verus-lang/verus/pull/625).

3. Some `forall_arith` lemmas distablize the whole verification process. See example [here](https://github.com/ahuoguo/libraries/blob/add_auto/src/NonLinearArith/Internals/MulInternals.rs#L171).  
**Update**: seems like proving forall_arith wrapped clauses requries more lemma, and it acutally behaves similar to dafny (I supplied the same lemmas).  
**Update**: for this problem, it seems to be the problem of separating out the function by itself. It needs more lemmas to figure out what is going on. See the separation [here](https://github.com/ahuoguo/libraries/blob/add_auto/src/separate.rs).

4. [Discussed] In [so](https://github.com/ahuoguo/libraries/blob/add_auto/src/NonLinearArith/Internals/MulInternals.rs#L62C10-L62C29)[me](https://github.com/ahuoguo/libraries/blob/add_auto/src/NonLinearArith/Internals/ModInternals.rs#L58) of the induction lemmas, you need to trigger some form of functions like `f(i + n)`. Verus will warn you:
```
error: variable i in trigger cannot appear in both arithmetic and non-arithmetic positions
  --> NonLinearArith/Internals/ModInternals.rs:80:53
   |
80 |         forall_arith(|i: int| i >= 0 && #[trigger]f(i) ==> #[trigger]f(i + n)),
   |   
```
However, there's no easy workaround with it: f(i + n) is not easy to be automatically triggered because the forall i is a universal type (boxed), but addition is encoded as unboxed z3 primitive. And it will cost a lot to encode both operands as boxed (eg: I don't want to box `x: int + y: int`). What did dafny do?


5. [Discovered] There are a lot of auto lemmas that has the form `assert forall |x: int| P(x) ==> Q(x) by { .. }`. However, verus does not seems to know how to introduce the antecedent to prove the theorem. You will need 
```
forall |x: int| P(x) ==> Q(x) by {
    if P(x) {
        assert(Q(x));
    }
}
```

There is one work around with it `assert forall |x: int| P(x) implies Q(x) by { .. }` and `assert forall |x: int| P(x) ==> Q(x) by(suppose) { .. }`, which might be [subject to change](https://github.com/verus-lang/verus/pull/450)