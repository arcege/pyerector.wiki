# Major Changes

## Issues

  * Issue 9 (on Google Code)
  * Issue 23 (on Google Code)

## New tasks
  * Scp
  * Ssh
  * Symlink

The IdentifyMapper class is now exported in the package.

## Other fixes/enhancements

  * Allow a Variable instance in a dependencies or tasks sequence.
  * Collapes FileSet into BaseIterator, make FileSet same as FileIterator.
  * Greatly simplified the calling system, now allows for nested calls of Sequential/Parallel.
  * Refactort the "allow" condition in BaseIterator.next to be more straightforward.
  * Fix the RealClean target, including a fix to Exclusions.
  * Fix to Help target for Targets with no docstring.
  * Create a new pyerector.api module that would export symbols for development.
  * Fixes for Clean target, Remove task and Task.handle\_args.