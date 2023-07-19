# Verus Standard Library to-do list

## Goal:  
port `src/NonlinearArithmetic` and `src/Collections` in [this dafny standard library](https://github.com/dafny-lang/libraries) into Verus

To set up: add `--disable-nonlinear-arithmetic` to Dafny language server, some files that has `Nonlinear` (eg: MulInternalsNonlinear) suffix needs nonlinear arithmetic to work

## Naming Convention

We change the dafny libraries Camel case naming (eg: LemmaMulCommutes) to Snake case (eg: lemma_mul_commutes). In VS Code, use option+enter to select all (in find), option+right_arrrow to jump to the entire tokens, and change to snake case by some extension.

## TODO list: 

### NonLinearArith:


There are still some undergoing PRs on supporting NL in verus, check [[1]](https://github.com/verus-lang/verus/pull/597), [[2]](https://github.com/verus-lang/verus/blob/nonlinear_bitvec_docs/source/docs/non_linear_arithmetic/NonLinear_Singular.md), [[3]](https://github.com/verus-lang/verus/issues/527)

Document for attributes can be found [here](https://github.com/verus-lang/verus/blob/eed97f1cb81cedede0d62e6ca8aacca66c7597b5/source/rust_verify/src/attributes.rs#L287)

The `forall` and `forall_arith` [might be merged](https://github.com/verus-lang/verus/discussions/601). So we are not dealing with most `_auto` lemmas for now.

In dependency order: 
- [x] GeneralInternals
- [x] ModInternalsNonlinear
- [x] MulInternalsNonlinear
- [x] MulInternals, Mul
- [x] ModInternals, DivInternals  
(the above should be done, instead of some induction lemma in ...Internals that are never called)
- [ ] DivMod (probably the longest one, 1600 lines, and 120 lemmas....)  
Did not work an `_auto` lemma. There are three lemma that is problematic `lemma_div_denominator`  
- [ ] Power (600 LoC), Power2 (mostly done except some requires lemmas in DivMod)
- [ ] Logarithm (Clément tried [a bit of it](https://github.com/dafny-lang/libraries/blob/master/src/NonlinearArithmetic/Logarithm.dfy) in Dafny)

(sadly, the order is pretty strict, so not a lot of parallel development can be done)

***Update:*** due to instability, some of the lemma in `ModInternal

### Collections

It seems like the src level modules Functions, Relations, Wrapper. They have some descriptions [here](https://github.com/dafny-lang/libraries/blob/master/src/dafny/Wrappers.md).  
EDIT: Wrapper actually irrelevant due to use of the vstd library.  
NOTE: Dafny includes an Arrays file with a binary search. The Verus version of this would be a vec, which currently uses Rust std::vec. Thus we will omit porting Arrays/BinarySearch.dfy for the time being.  

- [x] Functions - only one predicate so is just included with relations
- [x] Relations
- Maps
  - [ ] imaps
  - [ ] maps?
- Sequences
  - [ ] little_endian_nat
  - [ ] little-endian-nat-conversions
  - [ ] merge_sort (kinda stuck now for a verus error)
  - [x] seq (no longer in this file, trying to [incorporate to vstd directly](https://github.com/verus-lang/verus/pull/622))

- Sets
  - [ ] isets
  - [ ] sets

## Questions

1. In DivInternalsNonlinear (the last function cannot be proven because of the Verus does not have `real` type, but seems like this lemma is not called in other places)  

2. Might switch to integer_ring using Singular to prove facts in MulInternalNonlinear, ModInternalNonlinear.

Note: Integer ring seems to be only available to reason with equalities.

## Interesting Parts

Allowing user-level lemmas (rather than only axioms) to use broadcast forall (which takes a lemma and makes a quantified version of it ambiently available, i.e., without the user having to invoke it at all). So basically like making some variation of `_auto` lemma and make in available in the context?

A full attribute "documentation" can be found [here](https://github.com/verus-lang/verus/blob/eed97f1cb81cedede0d62e6ca8aacca66c7597b5/source/rust_verify/src/attributes.rs#L197)

## File Structure  
Only included the ones that should be imported

```
.
|
| ... omit some files
└── src
├── Collections
│ ├── Arrays
│ | └── BinarySearch.dfy
│ ├── Maps
│ | ├── Imaps.dfy
│ | └── Maps.dfy
│ ├── Sequences
| | ├── LittleEndianNat.dfy
| | ├── LittleEndianNatConversions.dfy
| | ├── MergeSort.dfy
| | └── Seq.dfy
| └── Sets
| ├── Isets.dfy
| └── Sets.dfy
├── Math.dfy
├── NonlinearArithmetic
| ├── DivMod.dfy
| ├── Internals
| | ├── DivInternals.dfy
| | ├── DivInternalsNonlinear.dfy
| | ├── GeneralInternals.dfy
| | ├── ModInternals.dfy
| | ├── ModInternalsNonlinear.dfy
| | ├── MulInternals.dfy
| | └── MulInternalsNonlinear.dfy
| ├── Logarithm.dfy
| ├── Mul.dfy
| ├── Power.dfy
| ├── Power2.dfy
| └── README.md
├── Relations.dfy
|.. (what is that dafny folder) seems like there are more .md docs there
```

