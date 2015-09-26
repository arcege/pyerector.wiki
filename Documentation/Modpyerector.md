

# pyerector module

## Global values
### Verbose instances

* noop - Instance of the [Verbose](Documentation/Helper.md#Verbose) class, on with the '`--dry-run`' or '`-N`' options.
* verbose - Instance of the [Verbose](Documentation/Helper.md#Verbose) class, on with the '`--verbose`' or '`-v`' options.
* debug - Instance of the [Verbose](Documentation/Helper.md#Verbose) class, on with the '`--DEBUG`' option or the `DEBUG` environment variable set to a non-empty string.
* warn - Instance of the [Verbose](Documentation/Helper.md#Verbose) class, off with the '`--quiet`' or '`-q`' options.
* display - Instance of the [Verbose](Documentation/Helper.md#Verbose) class. Always on.
### noTimer
Boolean set with the '`--notimer`' option.  Used internally by the Target class.

## Functions

* [PyErector](Documentation/PyErector.md)(`*`args) - the main routine to start executing targets.  It will also process the command-line arguments.
* pymain(`*`args) - an alias for PyErector.
* get\_release() - return the current release information string.
* get\_version() - return the current source code version string.
* normpath(`*`args) - helper function to do `os.path.normpath(os.path.join(*args))`.

## Top-level classes
Most of the changes will involve a combination of

* modifying the standard Targets (changing dependencies, for example);
* Creating instantiations of standard tasks with parameters;
* Creating new subclasses of the Target and/or Task classes, overriding the `run()` method.

### Target
Controls the operation.  Manages dependencies and tasks.
### Task
Performs most of the low-level functionality (mkdir, remove, etc.)
### Iterator
Mechanism to create an iterable sequence of 'objects', usually filenames.
## Standard targets
The [standard targets](Documentation/Standard/Targets.md) can be subclassed or members modified directly to affect the operational flow.

* All
* Build
* Clean
* Compile
* Default
* Dist
* Help
* Init
* InitDirs
* Packaging
* Test

## Standard tasks
The [Documentation/Standard/Tasks](Documentation/Standard/Tasks.md) standard tasks] can also be subclassed or instantiated within other tasks or targets.

* Chmod
* Copy
* CopyTree
* Egg
* HashGen
* Java
* Mkdir
* PyCompile
* Remove
* Shebang
* Spawn
* Tar
* Tokenize
* Unittest
* Untar
* Unzip
* Zip

## Standard iterators
The [standard iterators](Documentation/Standard/Iterators.md) allow tasks and targets to operate on multiple files, allowing for name and path changes.

* BasenameMapper
* DirList (deprecated)
* FileIterator
* FileList
* FileMapper
* MergeMapper
* StaticIterator
* Uptodate (legacy, but still useful at times)

## Additional functionality
There are other classes that help the operation of the system and your own use of it.
### Version Control
The [VCS](Documentation/API/VCS.md) class determines which type of version control system is being used and serves up a common interface.  Supported version control systems are Git, Mercurial (hg) and Subversion (svn).

### Exclusions
Used in conjunction with [Documentation/Iterators](Documentation/Iterators.md), the [Exclusions](Documentation/Helper.md#Exclusions) class can filter out undesirable files based on standard file globs.  For example, to filter out **.class files.**

### Variables
Variables can be used anywhere just be using the [Variable](Documentation/Variables.md#Variable) class.  Values set in one target or task can be accessed later in an unrelated one.
