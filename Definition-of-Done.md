* checked code with IntelliJ code inspection
* number of @Suppress: 2
* all code committed to VCS
* all tests green (abr-core, abr-shell-ui)
* number of tests
  * abr-core: 119
  * abr-shell-ui: 46
* check test coverage
  * abr-core: Class: 100% | Method: 97% | Line: 99% | Branch: 86% (package: core)
  * abr-shell-ui: Class: 96% | Method: 87% | Line: 90% | Branch: 59% (package: shellui)
* squashed to one commit
* merged into master branch
* deleted feature branch
* released version from master branch
  * remove -SNAPSHOT from version in pom.xml (adventurebook-resolver, abr-core, abr-shell-ui)
  * remove -SNAPSHOT from abr-core dependency in pom.xml (abr-shell-ui)
* pushed to GitHub
* turned requirements into features of version
* install new version