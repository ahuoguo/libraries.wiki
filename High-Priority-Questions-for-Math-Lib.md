1. the design of `lemma_mul_auto`, and how is it unstable (always affect `mul_is_distributive`). Also check `lemma_mul_auto1` and the [separate.rs](https://github.com/ahuoguo/libraries/blob/add_auto/src/separate.rs) file to see if spinoff_prover is working correctly.**Update**: for this problem, it seems to be the problem of separating out the function by itself.

2. `mod_auto`, splitting error for post condition, instability

3. `lemma_mod_baisics_auto` (original `lemma_mod_basics` is similar to `mod_auto`, where assert/assume cannot contribute to the final postcondition)

4. `lemma_div_basics` auto version in DivInternals.rs

5. `lemma_div_auto` and its wierdness

Jay: For the mul example, try to minimize it and compare the SMT2 output, spinoff prover should secure it from instability