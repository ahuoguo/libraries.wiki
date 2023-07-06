1. the design of `lemma_mul_auto`, and how is it unstable (always affect `mul_is_distributive`). Also check `lemma_mul_auto1` and the [separate.rs](https://github.com/ahuoguo/libraries/blob/add_auto/src/separate.rs) file to see if spinoff_prover is working correctly.

<s>2. `mod_auto`, splitting error for post condition, instability</s>

<s>3. `lemma_mod_baisics_auto` (original `lemma_mod_basics` is similar to `mod_auto`, where assert/assume cannot contribute to the final postcondition)</s>

<s>4. `lemma_div_basics` auto version in DivInternals.rs</s>

<s>5. `lemma_div_auto` and its wierdness</s>

***Update*** For 2-5, it seems to be a serious incompleteness, decribed in [this issue](https://github.com/verus-lang/verus/issues/670)

Jay: For the mul example, try to minimize it and compare the SMT2 output, spinoff prover should secure it from instability
