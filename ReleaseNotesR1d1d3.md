# Downloads

  * [pyerector-1.1.3.tgz](https://code.google.com/p/pyerector/downloads/detail?name=pyerector-1.1.3.tgz&can=2&q=)
  * [pyerector-1.1.3.zip](https://code.google.com/p/pyerector/downloads/detail?name=pyerector-1.1.3.zip&can=2&q=)

# Main changes

## Issues fixed
  * [Issue 4](https://code.google.com/p/pyerector/issues/detail?id=4)
  * [Issue 6](https://code.google.com/p/pyerector/issues/detail?id=6)
  * [Issue 7](https://code.google.com/p/pyerector/issues/detail?id=7)
  * [Issue 8](https://code.google.com/p/pyerector/issues/detail?id=8)
  * [Issue 10](https://code.google.com/p/pyerector/issues/detail?id=10)
  * [Issue 14](https://code.google.com/p/pyerector/issues/detail?id=14)

## New tasks
  * HashGen to create md5/sha1 hash files
  * Egg to create python archive files

## Other fixes/enhancements
  * Add --quiet and --DEBUG options and handling output processing better;
  * Add timing information after targets and the program finish.
  * Add new display object, a Verbose object that should (almost) always be on.
  * Replaced multiple exclusion predicates with a class to handle it.
  * Use mappers instead of Uptodate instances.
  * Remove 'noglob' keyword from Initer.get\_files() method.
  * Ignore cases where python3 is not installed.
  * Add a LOT more unit tests (from 15 tests to 91).
  * Prevent setup.py running if pyerect is present.
  * Use setuptools instead of distutils.