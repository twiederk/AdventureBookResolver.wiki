## Requirements
- move to entry by touching entry in GraphView
+ bug: graph isn't centered on first open of app
- get ABR running on laptop
- Know-How
  - https://plantuml.com/de/class-diagram
  - https://plantuml.com/de/sequence-diagram



## ToDos
- documentation
  - BookRenderer calculates all information necessary for rendering, but is independent of all rendering compontents
  - GraphCanvas renders the graph
  - GraphView Android View Compontent receives all unser input, forwards information to Graph??? for renderring



## Ideas
- click on current => open EntryPanel (title, note)
- remove EntryPanel from EntryFragment
- click on other entry => center on entry
- render entries not in touch this current node in grey
  - render half transparent rectangle above entry
- move to new entry can open entry panel immediately
  - title of action could be title of new entry
- render title of action to line in Graph


