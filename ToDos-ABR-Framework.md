# Requirements
## Business
* [DONE] add solve command to shell-ui
* [DONE] calculate solution of Island of the Lizard King
* display feedback while calculating solution


## Technical
* [DONE] update dependencies



# To-Dos
* display feedback while calculating solution
* Drop combinations which contains entries which are not reachable
  * Use OPEN/CLOSE
  * remove all combinations which contain this connection
```
while (combinations.hasNext()) {
  val combination = combinations.next()
  val solution = solveOneCombination(combination)
  if (solution.isValid()) {
    solutions.add(solution)
    combinations.remove(combination)
  } else {
    val invalidConnection = solution.getInvalidConnection)
    combinations.remove(invalidConnection)
  }
}
```

  * maybe Combinations should implement MutableIterator
* cache already calculated paths



# Know-How



# Ideas
* replace mockitokotlin2 with Mockito-Kotlin


