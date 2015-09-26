

## All
Build entire module

  * Default dependencies: Clean, Dist, Test
  * Default tasks: None
## Build
Responsible for primary code build, meaning to augment the dependencies.

  * Default dependencies: Compile
  * Default tasks: None
## Clean
Responsible for cleaning build area

  * Members:
    * 'files': set of files or directories to be removed
  * Default dependencies: None
  * Default tasks: (implicit Remove task)
## Compile
Responsible for performing actual code build; meant to be overridden.

  * Default dependencies: None
  * Default tasks: None
## Default
Called when no targets are specified.

  * Default dependencies: Dist
  * Default tasks: None
## Dist
Primary packaging

  * Default dependencies: Build, Packaging
  * Default tasks: None
## Help
Display the loaded targets and any comments.  In verbose mode, the current variables are also displayed.

  * Default dependencies: None
  * Default tasks: None
## Init
Initialize the build.

  * Default dependencies: InitDirs
  * Default tasks: None

## InitDirs
Create initial directories; cannot be called from command-line.

  * Members:
    * 'files' - list of directories to be created
  * Default dependencies: None
  * Default tasks: None (implicit 'Mkdir' task)
## InitVCS
Deprecated.  Functionality is now initialized before package import is finished.
## Packaging
Packaging for distribution; meant to be overridden.

  * Default dependencies: None
  * Default tasks: None
## Test
Run (unit)tests.

  * Default dependencies: Build
  * Default tasks: Unittest