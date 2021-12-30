# Architecture
* use ArchUnit to check package dependencies (framework)
* store date at start of book
* count duration of playing a book
* count number of monster kills
* configure restart: Leather armor, sword, backpack, 10 provisions, gold
* Set start point of restart command
* List of never visited entries (to read after adventure)
* Items can be attached to entry. If you visit the entry you get the item. How to add an item you get only of you pay 1 gold?
* weight edges to allow good and bad choices of actions and calculate them in shortest path
* store adventure path of each try and allow to render graph with adventure path of different tries
* Squash commits of version 0.1.0 in master branch
* Can graph and performedActions be private (AdventureBook)?
* Apply Object Calisthenics
* Use same dependencies and Kotlin version in all modules
* CreateCommandTest should not use BookPromptProvider
* @ExtendWith(MockitoExtension.class)
* disable spring-shell.log  
* BookStore to administer books
* use CustomAssertions with AdventureBookResolver
* Execute combat
  * combat mode with specific commands. Display combat mode at prompt
  * AddEnemyCommand, to add an enemy to combat
  * FightCommand, to fight one round of combat against one enemy or all enemies
  * FleeCommand, to flee from combat
  * LuckCommand, to increase or reduce damage
* Output text of whole journey
  * Entry + Action  
* Clean Code: RenderGraphCommandTest better use of ArgumentCaptor
* save game in json format
  * https://www.baeldung.com/kotlin*json*convert*data*class
  * Gson Android Kotlin Tutorial * Parse Generic Lists from JSON & Introduction (https://youtu.be/8zPkbV4INGA)
* fix warning in maven build: Source root doesn't exist: E:\projects\AdventureBookResolver\abr-shell-ui\target\generated-test-sources\test-annotations



# Commands
* reset: resets to specific entry. Like "go back to chapter start" in Minecraft book
** increase number of tries
** resets current entry to specific entry
** deletes all actions until specific entry (like an undo)
* jump: jump to existing vertex
* restart <number>
  * with number = restart with run to number
* undo: redo the last move command
* check luck: 2D6 vs. luck value => success or failure, -1 luck



# Known bugs
* Bug: Adventure Path displays entry 1 as untitled
* Bug: create command without book name should show proper error message
* Bug: search doesn't find all occurrence of Kräuterladen, Stadtwache and parts of them in book "Die Stadt der Diebe"
* Bug: search for "Spiegel" doesn't find any result in book "Das Labyrinth des Todes"
* Bug: Title of BookEntry can't contain a comma (,)



# Shell-UI
  * display gold
  * increase/decrease gld
  * display provisions
  * increase/decrease provisions
  * eat provision
  * set way mark
  * display way points
  * solve
