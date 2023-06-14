# Verus Standard Library to-do list

## Goal:  
port `src/NonlinearArithmetic` and `src/Collections` in [this dafny standard library](https://github.com/dafny-lang/libraries) into Verus

To set up: add `--disable-nonlinear-arithmetic` to Dafny language server, some files that has `Nonlinear` (eg: MulInternalsNonlinear) suffix needs nonlinear arithmetic to work


Current Goal: finish the NonlinearArithmetic part (12 files)  
Currently done: GeneralInternals, ModInternalsNonlinear, MulInternalsNonlinear  
Questionable: DivInternalsNonlinear (the last function cannot be proven because of the Verus does not have `real` type, but seems like this lemma is not called in other places)  

## TODO list: 

### NonLinearArith:

In dependency order: 
- [x] GeneralInternals
- [x] ModInternalsNonlinear
- [x] MulInternalsNonlinear
- [ ] MulInternal, Mul
- [ ] ModInternal, DivInternal
- [ ] DivMod (probably the longest one, 1600 lines)
- [ ] Power, Power2

(sadly, the order is pretty strict, so not a lot of parallel development can be done)

### Collections

It seems like the src level modules Functions, Relations, Wrapper. They have some descriptions [here](https://github.com/dafny-lang/libraries/blob/master/src/dafny/Wrappers.md).


- [ ] Functions
- [ ] Relations
- [ ] Wrapper

## File Structure  
Only inlcuded teh ones that should be imported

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

