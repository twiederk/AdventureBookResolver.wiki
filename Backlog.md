* clean up backlog
  * use headings
  * use asciidoc
  * add table of content
* add Firebase analytics
* add advertisement
* add in-app payment to remove advertisement
  You should call queryPurchases() at least twice in your code:
  * Call queryPurchases() every time your app launches so that you can restore any purchases that a user has made since the app last stopped.
  * Call queryPurchases() in your onResume() method, because a user can make a purchase when your app is in the background (for example, redeeming a promo code in the Google Play Store app).
* add app to Google Play Store
* add in-app payment to buy an empty adventure book
  * add BillingTest
  * write all tests for startBillingFlow
    * billing client not ready
    * skuDetailsList is null
    * skuDetailsList.get(0) is null (zero is a magic number)
  * write all tests for PurchasesUpdatedListener
    * handlePurchase
    * cancel message
    * error message
  * How to write tests for billing
    * Problem async (Coroutines)
      => Learn about coroutines and how to test them
    * kotlinx-coroutines-test
    * Espresso test for billing?
  * remove log statements from Billing
  * remove comments from Billing (SRP)
  * document different scenarios to implement in app payment

* Architecture
  * remove gradlew from Git?
  * load and save games only to internal files
    * move load to option menu and open LoadDialog which displays list of games to load in RecyclerView
    * rename load/save to export/import and keep them in Generic command panel
  * save game by quitting the app and load game by starting/resuming the app
  * add export and import functionality
    * request permissions only where it is needed
  * check rights to access filesystem only by loading or saving a file
  * replace Action with LabeledEdge (access protected source and dest)
  * update html layouts
    * PlayerPanel: add content of InventoryFragment, remove BookPanel
    * SolutionPanel: add BookPanel
  * allow roll die everywhere in the app
  * use ArchUnit to check package dependencies
  * use tabs as headings for fragments (tabbed activity)
  * use same naming convention for all tests
  * improve test coverage of Logger, LogFragment, LogActivity
  * create professional icon
  * Monkey, MonkeyRunner
  * check layout of Titan Companion app
  * use JUnit5 (“Android Unit Testing with JUnit5” von Boon Keat Teo https://link.medium.com/Aovoy5sDp1)
  * how to test onCreateViewHolder for RecyclerView.Adapter?
  * ResetCommand: resets to specific entry. Like "go back to chapter start" in Minecraft book
    * increase number of tries
    * resets current entry to specific entry
    * deletes all actions until specific entry (like an undo)
  * getExternalStoragePublicDirectory(String!): File! is deprecated

* Main Activity
  * remove clear history from main menu
  * create instrumented test for restart from option menu
  * extract option menu handling to separate class
  * remove MainActivity onCreateOptionsMenu and onOptionsItemSelected
  * implement test for MainActivity.onStart()
  * why are get methods of GenericCommandFragment only party covered?

* EntryFragment
  * Replace EntryPanel with GraphPanel
  * instrumented tests of Entry- and ActionPanel should verify call of graphPanel.update()
  * EntryPanel
    * create enum to hold lambdas of EntryOnFocusChangeListener (like Command)
    * note get lost, because event to save note isn't fired
  * ActionPanel
    * app crashes if adding an action pointing to the same id like the current entry
    * display message if action isn't added, because of missing label or id
    * display icon when swiping to delete an action
    * add button or checkbox to mark entry as way point to EntryPanel
  * GraphPanel
    * Game.touch() is the same as Game.move()!?
    * move input handling of GraphView in separate class
      => update class diagram in asciidoc
    * click on current => open EntryPanel (title, note)
    * remove EntryPanel from EntryFragment
    * click on other entry => center on entry
    * render entries not in touch this current node in grey
      => render half transparent rectangle above entry
    * move to new entry can open entry panel immediately
      => title of action could be title of new entry
    * render title of action to line in Graph
    * display title and label only for current entry and next entries
    * display edge.label for next actions
    * sort entries with same depth by being part of path and then by visited/unvisited
    * zoom with slider
    * frustum culling
    * display label of edges
    * reduce number of arguments of GraphEntry and GraphEdge constructor
    * select entries on image
    * drag'n'drop entries on image, in including edges
    * render shadow behind entries
        private val shadowPaint = Paint(0).apply {
          color = 0x101010
          maskFilter = BlurMaskFilter(8f, BlurMaskFilter.Blur.NORMAL)
        }
        // Draw the shadow
        drawOval(shadowBounds, shadowPaint)
    * center entries of each depth level
      - maxWidth: max number of entries * (WIDTH + PADDING)
      - position = maxWidth / (number of entries + 1)
      - left = (position * index) - (WIDTH / 2)
    * add entry by pressing hovering (+) button on EntryPanel

* PlayerFragment
  * AttributesPanel
  * GoldPanel
  * ProvisionsPanel
    * display message if provision is eaten
      - fun View.showSnackbar(message : String) { Snackbar.make(this,message,Snackbar.LENGTH_SHORT).show() }
      - fun Context.showToast(msg: String,length : Int) { Toast.makeText(this, msg, Toast.LENGTH_SHORT).show() }
  * InventoryPanel

* SolutionFragment
  * BookPanel
    * display adventure path with RecyclerView.
    * expand path entry if touched, and display note and actions then
  * SolutionPanel
    * display list of way points at BookPanel (RecyclerView)
    * information to display: title, id, note (expandable?)
    * delete way point with swipe action
    * calculate solution in separate thread and display wait animation in the meanwhile
    * render an image of the calculated solution and display it

* GenericCommandFragment
  * add instrumented test for each command
  * add instrumented test for clear button
  * check exception handling in ExecuteOnClickListener.executeCommand
  * for each command create ideas how to replace it and on which panel it should be displayed
    * Create
    * Unvisited
    * Path
    * Run
    * Search
    * RollDie: may be same way like Titan Companion (sandwich menu) and dialog to display result

* Sales
  * upload beta version to app store
  * how to release an app (signing an app)
  * In app payment each time a new book is created (CreateCommand)
  * create store entry (add images, add description)
  * create manual
  * MVP
    * replace GenericCommandPanel with GUI (Create, Unvisited, Path, Run, Search, Roll die, Way points, Solve, Set way mark)
    + display of graph (must-have)
    * in-app payment (must-have)
      - remove advertisement (non-consumable)
      - empty book (consumable)
    * Firebase integration (must-have)
    * Advertisement (must-have)
  * Tester
    * Simone, Gabriel, Felix
    * The evil book
