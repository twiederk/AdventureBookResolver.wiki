## Requirements
- move to entry by touching entry in GraphView
- bug: graph isn't centered on first open of app
- get ABR running on laptop



## ToDos
- bug: graph isn't centered on first open of app
  - BookRenderer
    - center() delivered wrong coordinates, because graphEntries weren't calculated at the beginning
    => add test(s)
  - GraphCanvas
    - center() sets wrong viewports coordinates, because width and height of view/canvas are zero
    => Is center() called to early? When should center() be called? Should center() be part of onDraw()?
  - documentation
    - BookRenderer calculates all information necessary for rendering, but is independent of all rendering compontents
    - GraphCanvas renders the graph
    - GraphView Android View Compontent receives all unser input, forwards information to Graph??? for renderring
- move to entry by touching entry in GraphView
  - check only dest GraphEntries of next action
    - x = event.x - offset
    - y = event.y - offset
    - x > left && < right && y < top && y > bottom
  - click on dest entry of next action => move to entry



## Ideas

