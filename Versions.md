# Version 4.3.0
* click on current entry opens EntryDialog
* remove EntryPanel from EntryFragment
* Bug: note get lost, because event to save note isn't fired


# Version 4.2.0
* move to entry by touching entry in GraphView
* bug: graph isn't centered on first open of app
* get ABR running on laptop


# Version 4.1.0
* update Android Gradle Plugin
* update Kotlin
* update dependencies
* update targetSdkVersion
* fix ignored instrumented tests
* fix IntelliJ findings


# Version 4.0.0
* add in-app payment for empty book
* update versions of dependencies
* add plantUML for diagrams in asciidoctor
* moved DoR and DoD to wiki



# Version 3.2.0
* replace add action with floating action button (fab)
* Know-How
  * https://material.io/develop/android/components/floating-action-button/
  * https://medium.com/better-programming/android-free-courses-3b550ce388e6
  * https://www.udacity.com/course/material-design-for-android-developers--ud862



# Version 3.1.0
* Your anti-virus program might be impacting your build performance. Android Studio checked the following directories: C\Users\Torsten Wiederkehr\.gradle, D:\Android-SDK, E:\sourcecode\GraphView, C:\Users\Torsten Wiederkehr\.AndroidStudio3.5\system
* entry_fragment_layout.html add GraphPanel
* display entry.id in GraphEntry
* add restart to option menu
* Know-How
  * https://developer.android.com/reference/android/app/AlertDialog.Builder
  * https://www.mkyong.com/android/android-alert-dialog-example/
  * https://developer.android.com/guide/topics/ui/dialogs



# Version 3.0.0
* use Android Studio for development
* display graph in EntryFragment
  * move graph around
  * center on current entry
* Know-How
  * https://medium.com/quick-code/pinch-to-zoom-with-multi-touch-gestures-in-android-d6392e4bf52d
  * https://developer.android.com/training/gestures/scale
  * https://developer.android.com/training/custom-views/custom-drawing
  * https://developer.android.com/topic/performance/graphics/load-bitmap
  * https://developer.android.com/reference/kotlin/android/widget/ImageView
  * https://developer.android.com/reference/android/graphics/Canvas
  * https://developer.android.com/guide/topics/graphics/drawables
  * https://stackoverflow.com/questions/37518745/evenly-spacing-views-using-constraintlayout/37518746#37518746



# Version 2.2.1
* bug fix: set provisions and gold to initial values at restart


# Version 2.2.0
* display action in green if they lead to way point
* display action in red if they lead to dead end



# Version 2.1.0
* add commands to set way mark, display way points and solve the book
* handle exceptions in command execution



# Version 2.0.0
* update kotlin_version to 1.3.61
* delete ING files and decompress script
* fix willReturn errors
* color move button yellow if dest entry is unvisited, color move button blue if dest entry is visited
* disable eat button if provisions is zero
* package structure
  * domain: Game
  * gui: MainActivity
  * gui.entry: EntryPanel * Listeners
  * gui.attributesandbook: Attributes- and BookPanel * Listeners
  * gui.inventory: Gold- and ItemPanel * Listeners
  * gui.genericcommand: GenericCommandPanel * Listeners



# Version 1.3.0
* administer provisions



# Version 1.2.0
* implemented book note



# Version 1.1.0
* administer gold on InventoryPanel



# Version 1.0.0
* create own icon
  * Create app icons with Image Asset Studio (https://developer.android.com/studio/write/image-asset-studio)
  * Adaptive Symbol (https://developer.android.com/guide/practices/ui_guidelines/icon_design_adaptive.html)
* Bug: after loading book title of current entry isn't displayed in EntryPanel
  * log life cycle events: LogActivity, LogFragment



# Version 0.9.0
* Commands
  * RestartCommand
* Architecture
  * clean up Git commits
  * calculate effort for ABR, ABR - libGDX and ABR - Native App development
  * remove import of Mockito?
  * functions of game doesn't need to return String, if String is never shown
* Bug: load must update all panels



# Version 0.8.0
* Commands
  * AddItemToInventoryCommand
  * DisplayInventoryCommand
  * RemoveItemFromInventoryCommand
* Architecture
  * update com.android.tools.build:gradle to current version
  * increase font size of labels
  * Know-How
    * Styles and Themes (https://developer.android.com/guide/topics/ui/look-and-feel/themes)
    * What’s your text’s appearance? (https://medium.com/androiddevelopers/whats-your-text-s-appearance-f3a1729192d)



# Version 0.7.0
* Architecture
  * update com.android.tools.build:gradle to current version
  * create EntryFragment to avoid soft keyboard overlaying widgets
* EntryPanel
  * display hint in entry note edit text



# Version 0.6.0
* Architecture
  * document that *Listeners are KoinComponents to get their dependencies injected
  * document that Tests with Koin have the suffix KoinTest
  * convert into KoinComponents and inject game dependency
    * ExecuteOnClickListener
    * ClearOnClickListener,
    * AttributeOnClickListener
    * ActionMoveAdapter
  * support only portrait mode
* GenericCommandFragment
  * create GenericCommandPanel
* ActionPanel
  * instrumented test for move action
* Commands
  * DeleteCommand (ActionMoveRecyclerView with swipe)
  * Know-How
    * https://medium.com/@zackcosborn/step-by-step-recyclerview-swipe-to-delete-and-undo-7bbae1fce27e
    * https://developer.android.com/reference/android/support/v7/widget/helper/ItemTouchHelper.SimpleCallback
    * https://gist.github.com/keinix/b1aa2417dbea9311a1207eddf8b9d47b
    * https://stackoverflow.com/questions/36399787/how-to-count-recyclerview-items-with-espresso



# Version 0.5.0
* AddCommand
* EditCommand
* MoveCommand
* NoteCommand
* DisplayActionsCommand
* Know-How
  * https://developer.android.com/reference/android/support/v7/widget/RecyclerView.html RecyclerView Api
  * https://developer.android.com/guide/topics/ui/layout/recyclerview Create a List with RecyclerView
  * https://github.com/android/views-widgets-samples/tree/master/RecyclerViewKotlin/ views-widgets-samples RecyclerView



# Version 0.4.0
* DisplayPathCommand (Tries, Entries)
* use dependency injection (Dagger2 or Spring for Android)
  * Game should not be an companion object.
* Know-How
  * https://insert-koin.io/docs/2.0/getting-started/android/
  * https://insert-koin.io/docs/2.0/documentation/koin-core/index.html
  * https://insert-koin.io/docs/2.0/documentation/koin-android/index.html
* document panels in asciidoc
  * use ascii-doctor (https://asciidoctor.org/docs/asciidoctor-gradle-plugin/)



# Version 0.3.0
* DisplayAttributesCommand
* IncreaseAttributeCommand
* DecreaseAttributeCommand
* Know-How
 * https://developer.android.com/training/constraint-layout
 * https://developer.android.com/training/constraint-layout#adjust-the-view-size
* update IntelliJ Android plugins
* Bug: title text color is black instead of white
* replace Layout.pdf with layout for each fragment using html
* Know-How
  * https://www.w3schools.com/howto/howto_css_devices.asp
  * https://www.w3schools.com/howto/howto_js_mobile_navbar.asp



# Version 0.2.0
* LoadCommand
* SaveCommand
* improve test on classes
  * GenericCommandFragment
  * Game
  * MainActivity
* enable instrumented testing
* migrate to androidx
* Know-How
  * AndroidX
    * Migrating to AndroidX (https://developer.android.com/jetpack/androidx/migrate)
    * Maven artifact mappings (https://developer.android.com/jetpack/androidx/migrate/artifact-mappings)
    * Class Mappings (https://developer.android.com/jetpack/androidx/migrate/class-mappings)
  * Android Testing
    * Test your app: https://developer.android.com/studio/test
    * Build local unit tests: https://developer.android.com/training/testing/unit-testing/local-unit-tests.html
    * Build instrumented unit tests: https://developer.android.com/training/testing/unit-testing/instrumented-unit-tests.html
    * Writing and using Hamcrest Matchers: https://www.slideshare.net/shaiyallin/hamcrest-matchers
    * Advanced Android Espresso (https://www.youtube.com/watch?v=JlHJFZvZyxw#t=7m40s)
      * Espresso Samples: https://github.com/chiuki/espresso-samples



# Version 0.1.0
* compress and decompress scripts
* display book title
* create layout for main, inventory and generic command tab
* implement generic command panel
* implement create book
