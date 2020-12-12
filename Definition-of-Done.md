## Definition of Done
* all code changes committed
* all unit and instrumentation tests are green
* number of tests: 24 / 135
* JUnit test coverage com.d20charactersheet.adventurebookresolver.nativeapp
  * Class: 89% | Method: 83% | Line: 79%
* code analyse 
  * Android 3 warnings
    * GraphView.kt: Custom view 'GraphView' overrides 'onTouchEvent' but not 'performClick'
    * AndroidManifest.xml: WRITE_EXTERNAL_STORAGE no longer provides write access when targeting Android 11+, even when using 'requestLegacyExternalStorage'
    * AndroidManifest.xml: On SDK version 23 and up, your app data will be automatically backed up and restored on app install. Consider adding the attribute 'android:fullBackupContent' to specify an '@xml' resource which configures which files to backup. More info: https://developer.android.com/training/backup/autosyncapi.html

  * Proofreading 4 typos
* squashed to one commit
* merged into master branch!!!
* released version from master branch (remove -SNAPSHOT in build.gradle(app))
* deleted feature branch
* pushed to GitHub
* turned requirements into features of version
* send ideas to backlog
* send Know-How links to OnlineKnowHowList project

