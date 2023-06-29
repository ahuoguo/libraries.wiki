## Lemmas that has less verifcation reqs than Dafny

In MulInternals:  
`lemma_mul_successor`  
`lemma_mul_distributes` (surprisingly shorter, need an extra `reveal`)  
`lemma_mul_induction_auto`

In Mul:  
`lemma_mul_is_distributive_add`  
`lemma_mul_is_distributive_add_other_way`  
`lemma_mul_is_distributive_sub`  
`lemma_mul_is_distributive`  
`lemma_mul_is_distributive_auto`  
`lemma_mul_cancels_negatives`  

## Lemmas that has more verifcation reqs than Dafny  

In MulInternals:  
`lemma_mul_is_mul_recursive`  

In Mul:  
`lemma_mul_left_inequality` (very weird behavior)  
`lemma_mul_equality_converse` (need more condition)  