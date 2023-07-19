**OUTDATED FOR THE NEW QUANT ARITH DESIGN **

https://github.com/verus-lang/verus/pull/625

## Lemmas that has less verifcation reqs than Dafny

In MulInternals:  
`lemma_mul_successor`  
`lemma_mul_distributes` (surprisingly shorter, need an extra `reveal` (without spinoff_prover), )  
`lemma_mul_induction_auto`

In Mul:  
`lemma_mul_is_distributive_add`  
`lemma_mul_is_distributive_add_other_way`  
`lemma_mul_is_distributive_sub`  
`lemma_mul_is_distributive`  
`lemma_mul_is_distributive_auto`  
`lemma_mul_nonnegative`  
`lemma_mul_unary_negation`  
`lemma_mul_unary_negation_auto` (both requires no proof)  
`lemma_mul_cancels_negatives`  
`lemma_mul_cancels_negatives_auto` (both requires no proof)  
`lemma_mul_properties` (it also have interesting matching loop behavior after commenting out `lemma_mul_nonzero_auto`, may worth a question)

## Lemmas that has more verifcation reqs than Dafny  

In GeneralInternals:  
`lemma_induction_helper` (because `decreases when` are only allowed for spec functions)  

In Mul:  
`lemma_mul_is_mul_recursive`  
`lemma_mul_left_inequality` (very weird behavior)  
`lemma_mul_equality_converse` (need more condition)  

In ModInternals:  
`lemma_mod_induction_forall` (need communication of addition)  


