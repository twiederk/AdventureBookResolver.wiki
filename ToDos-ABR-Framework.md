# Requirements
## Business
* solve:
  * remove combinations while creating permutations
  * cache already calculated paths



## Technical
* [DONE] update dependencies
* [DONE] replace mockitokotlin2 with Mockito-Kotlin



# To-Dos
* delete CombinationTest.kt
* remove combinations while creating permutations

## Idea
Permutation of way points is done from end to start of possible combination. If we find a invalid connection at the one point of the combination we don't need to calculate any permutation behind this invalid connection, because this can never be a valid solution.

## Requirements
* Calculate number of possible combinations at the start using FactorialCalculator (maxCombinations)
* Calculate remaining combinations while searching for solution



# Know-How



# Ideas

