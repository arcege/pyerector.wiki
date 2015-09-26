# Major changes

One of the main user changes is Issue 30 (on Google Code), which makes the Version class callable, with a release string, which will terminate if the string is greater than the release; works as a "requires" condition.
## Issues

  * Issue 28 (on Google Code)
  * Issue 29 (on Google Code)
  * Issue 30 (on Google Code)
  * Issue 31 (on Google Code)

## New targets

  * Testonly

## New tasks

  * Touch
  * Symlink (not new, but now exported by default)

## Other fixes/enhancements

  * Add FileVariable, which has some deferred resolution; fix VariableSet.update.
  * Tokenize now allows for multiple Iterators/Mappers to be passed.
  * Get a closer timestamp for svn.data comparison.
  * Allow an Iterator to be passed to Iterator.adjust.
  * Allow test files to be run independently, if desired.
  * Fix some logic around NoVCS.
  * More descriptive error message for Version().
  * Fix where Scp.lclfile is not relative to basedir.