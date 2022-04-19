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

### Way Points 1
maxCombinations: 1
```
a: (1)
```

### Way Points 2
maxCombinations: 2
```
a: (1), (2)
b: (2), (1)
```

### Way Points 3
maxCombinations: 6
```
a: (1), (2), (3) 
b: (1), (3), (2)
c: (2), (1), (3)
d: (2), (3), (1)
e: (3), (1), (2)
f: (3), (2), (1)
```
```
a: (1), (2), (3)
aa: (2), (3) rotate => (1), (3), (2)
b: (3), (1), (2) rotate
bb: (1), (2) rotate => (3), (2), (1)
c: (2), (3), (1) rotate
cc: (3), (1) rotate => (2), (1), (3)

```



### Way Points 4
maxCombinations: 24
```
a: (1), (2), (3), (4)
b: (1), (2), (4), (3)
c: (1), (3), (2), (4)
d: (1), (3), (4), (2)
e: (1), (4), (2), (3)
f: (1), (4), (3), (2)

b: (1), (2), (4), (3)
c: (1), (3), (2), (4)
d: (1), (3), (4), (2)
e: (1), (4), (2), (3)
f: (1), (4), (3), (2)

g: (2), (1), (3), (4)
h: (2), (1), (4), (3)
i: (2), (3), (1), (4)
j: (2), (3), (4), (1)
k: (2), (4), (1), (3)
l: (2), (4), (3), (1)

m: (3), (1), (2), (4)
n: (3), (1), (4), (2)
o: (3), (2), (3), (4)
q: (3), (2), (4), (3)
r: (3), (4), (1), (2)
s: (3), (4), (2), (1)

t: (4), (1), (2), (3)
u: (4), (1), (3), (2)
v: (4), (2), (1), (3)
w: (4), (2), (3), (1)
x: (4), (3), (1), (2)
y: (4), (3), (2), (1)
```


* Understand permutate method
  * Create tests for Combinaton of BookEntry 1 to BookEntry 4



# Know-How



# Ideas

