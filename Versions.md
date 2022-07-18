# Version 2.6.0 (18.07.2022)
* Added get actions of given entry


# Version 2.5.0 (25.04.2022)
* Added all entries to solution not only way points
* Added event to BookSolver to inform about found solution


# Version 2.4.0 (23.04.2022)
* Added ValidationBookSolver which skips permutation with invalid connections while finding solution
* Replaced mockitokotlin2 with Mockito-Kotlin


# Version 2.3.0 (16.04.2022)
* Provide feedback while calculating solution
* Added solve command to shell-ui


# Version 2.2.0 (28.02.2022)
* Added entry it to search

# Version 2.1.0 (31.12.2021)
* Added title entry to search


# Version 2.0.0
* open access to graph
* move BookRenderer to abr-shell-ui
* remove dependency to JGraph


# Version 1.17.1
* Bug: gold and provision aren't reset after restart
* remove unnecessary files in misc folder


# Version 1.17.0
- add dead end as way mark



# Version 1.16.1
+ Allow to set way mark to NORMAL
+ Fixed naming of way mark methods



# Version 1.16.0
+ implement way points
+ solve book using way points
+ Know-How
  + https://jgrapht.org/javadoc/org/jgrapht/GraphPath.html



# Version 1.15.0
+ Inventory.provisions
+ administer provisions
+ eat provision



# Version 1.14.1
+ support line breaks in book and entry note
+ rename note() to setEntryNote()



# Version 1.14.0
+ save game: replace comma (,) with pipe (|)
+ add notes for book



# Version 1.13.0
+ administer gold
+ Inventory.gold: +/-2 should change current value of gold
+ save and load gold
+ attributes can't be negative
+ AdventureBook.changeAttribute() misuses Attribute.increase(). Rethink about Attribute.increase() and decrease()
  + fix misuse of increase an decrease of attribute
+ update mockito-kotlin to stable version
+ remove mockito



# Version 1.12.1
+ fix package name in abr-core: d20charachtersheet -> d20charactersheet



# Version 1.12.0
+ Implemented optimizations for Android app client
  + Implemented changeAttribute as a convenient method for UIs and to hide internal structure of book
  + Moved conversion from String to DieRoll to core module, because it is required be different clients



# Version 1.11.0
+ roll: support 2d+6 as input
+ Spring Shell Know-How: https://docs.spring.io/spring-shell/docs/current/reference/htmlsingle



# Version 1.10.0
+ rollDie: roll a D6 and display result
+ extract class Die to separate class file
+ Refactor constructor chain of AdventureBook
+ access inventory via AdventureBook instead List<Item>



# Version 1.9.0
+ Player with attributes
  + support strength, dexterity and luck as attributes
  + create attributes randomly with new book
  + create attributes randomly with restart of book
  + dexterity = D6 + 6
  + strength = 2D6 + 12
  + luck = D6 + 6
  + increase and decrease attributes
  + display player attributes
  + load and save attributes
  + commands
    + display attributes
    + increase attribute
    + decrease attribute



# Version 1.8.2
+ Fixed bug removing proper item from inventory



# Version 1.8.1
+ adding an item should not display true in console
+ support load and save of inventory



# Version 1.8.0
+ Player with inventory



# Version 1.7.1
+ added delete action to shell ui



# Version 1.7.0
+ BookStore.load add suffix .abr automatically to filename
+ render-graph should save image at given path
+ delete actions, because they are wrong (typo, entry number)



# Version 1.6.0
+ display current version in banner
+ search notes and display result with note and entry id
+ display notes



# Version 1.5.2
+ Add RunCommand



# Version 1.5.1
+ Colored Vertices
  + YELLOW: unvisited book entries
  + BLUE: visited book entries



# Version 1.5.0
+ Colored Vertices
  + YELLOW: unvisited without title
  + BLUE: unvisited with title
  + GREEN: visited (current adventure path)




# Version 1.4.0
+ run: determines path to destination vertex and follow this path, including adventure path



# Version 1.3.0
+ move: display book entry and actions after move



# Version 1.2.0
+ restart: currentBookEntry = 1 and all other entries are UNVISITED and performedActions is empty
  + increase number of tries with each restart
  + load/save number of tries
  + add RestartCommand to abr-shell-ui
+ show number of entries
+ show number of tries
+ show relation between known entries and all existing entries



# Version 1.1.0
+ add note to current entry
+ display note in rendered graph
+ render book entry with note in green
+ Fix description of edit command



# Version 1.0.1
+ Render graph vertically instead of horizontally



# Version 1.0.0
+ Commands
  + save: save book
  + load: load book
+ Use other layout for better image of graph  



# Version 0.5.0
+ Output as image (XGraphT)
  + Entries labeled
  + unvisited entries in yellow
  + Action labeled
+ Know-How
  + https://jgraph.github.io/mxgraph/java/docs/index.html?overview-summary.html
  + https://jgraph.github.io/mxgraph/docs/manual_javavis.html
+ DRY: @AfterEach in CommandTests
+ activate "Perform code analysis" in IntelliJ



# Version 0.4.0
+ Commands
  + path: list of travel through vertices
  + listUnvisited: list all unvisited vertices
+ replace german test data with english test data
+ Name of executable jar



# Version 0.3.0
+ ConsoleUI
  + Use own banner
  + display title of entry in prompt
  + display actions after adding new action
  + display list of actions to next entries
  + Turn off logging to console
+ Make executable jar



# Version 0.2.0
+ MVP
  + UI: Spring Shell
  + create book
  + edit entry
  + add entry
  + move between entries
  + test with real book
+ multi-module
  + core
  + shell-ui
+ ConsoleUI
  + Spring Tips: Spring Shell (https://www.youtube.com/watch?v=h6nMjjxJWjk&t=7s)
  + https://github.com/spring-tips/spring-shell



# Version 0.1.0
+ Rename project to AdventureBookResolver
+ GitHub
+ create small example
+ commands
  + edit: edit current entry (setTitle)
  + add: create new entry with name for edge
  + move: move to existing entry
+ Information  
  + edges: list of edges of current entry
  + entries: list of accessible entries of current entry
+ Review durch Frank



# Version 0.0.0
* Project setup
* Know-How Kotlin
* Know-How JGraphT

