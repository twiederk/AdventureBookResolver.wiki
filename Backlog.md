* remove title and note from screen, display everything on Graph instead
* increase size of entries
* touch graph to move to other entries (highlight notes you can move to)

* add Firebase analytics
* add advertisement
* add in-app payment to remove advertisement
  You should call queryPurchases() at least twice in your code:
  * Call queryPurchases() every time your app launches so that you can restore any purchases that a user has made since the app last stopped.
  * Call queryPurchases() in your onResume() method, because a user can make a purchase when your app is in the background (for example, redeeming a promo code in the Google Play Store app).
* add app to Google Play Store
* add in-app payment to buy an empty adventure book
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

* fix ignored test ActionAddDialogInstrumentedTest.add_action_to_entry

* Architecture
  * app crashes if adding an action pointing to the same id like the current entry
  * load and save games only to internal files
    * move load to option menu and open LoadDialog which displays list of games to load in RecyclerView
    * rename load/save to export/import and keep them in Generic command panel
  * save game by quitting the app and load game by starting/resuming the app
  * add export and import functionality
    * request permissions only where it is needed
  * check rights to access filesystem only by loading or saving a file
  * fix instrumented tests
  * fix ActionAddDialogInstrumentedTest.add_action_to_entry
  * replace Action with LabeledEdge (access protected source and dest)
  * add to GitHub as private project (https://help.github.com/en/github/administering-a-repository/setting-repository-visibility)
  * clean up git (new checkout)
  * update html layouts
    * PlayerPanel: add content of InventoryFragment, remove BookPanel
    * SolutionPanel: add BookPanel
  * allow roll die everywhere in the app
  * use ArchUnit to check package dependencies
  * use tabs as headings for fragments (tabbed activity)
  * use same naming convention for all tests
  * improve test coverage of Logger, LogFragment, LogActivity
  * fix IntelliJ warnings
  * create professional icon
  * active lint in android build and fix findings (see android/build.gradle lintOptions)
  * update gradle-asciidoc-plugin to 2.x.x
  * AssertJ-android (http://square.github.io/assertj-android/)
  * Monkey, MonkeyRunner
  * check layout of Titan Companion app
  * use JUnit5 (“Android Unit Testing with JUnit5” von Boon Keat Teo https://link.medium.com/Aovoy5sDp1)
  * how to test onCreateViewHolder for RecyclerView.Adapter?
  * CI and CD (https://appcenter.ms/, https://www.buddybuild.com/, https://sentry.io/)
  * ResetCommand: resets to specific entry. Like "go back to chapter start" in Minecraft book
    * increase number of tries
    * resets current entry to specific entry
    * deletes all actions until specific entry (like an undo)
  * getExternalStoragePublicDirectory(String!): File! is deprecated

* Main Activity
  * create instrumented test for restart from option menu
  * remove MainActivity onCreateOptionsMenu and onOptionsItemSelected
  * implement test for MainActivity.onStart()
  * why are get methods of GenericCommandFragment only party covered?
  * extract option menu handling to separate class

* EntryFragment
  * Replace Entry- and ActionPanel with GraphPanel
  * instrumented tests of Entry- and ActionPanel should verify call of graphPanel.update()
  * EntryPanel
    * create enum to hold lambdas of EntryOnFocusChangeListener (like Command)
  * ActionPanel
    * display message if action isn't added, because of missing label or id
    * display icon when swiping to delete an action
    * add button or checkbox to mark entry as way point to EntryPanel
  * GraphPanel
    * display title and label only for current entry and next entries
    * display edge.label for next actions
    * move to entry by touching entry in GraphView
      - check only dest GraphEntries of next action
        - x = event.x - offset
        - y = event.y - offset
        - x > left && < right && y < top && y > bottom
      - click on dest entry of next action => move to entry
    * sort entries with same depth by being part of path and then by visited/unvisited
    * zoom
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
