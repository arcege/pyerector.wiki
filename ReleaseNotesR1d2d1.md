# Downloads

  * [PyErector 1.2.1 egg](https://pyerector.googlecode.com/files/pyerector-1.2.1.egg)
  * [PyErector 1.2.1 tgz](https://pyerector.googlecode.com/files/pyerector-1.2.1.tgz)
  * [PyErector 1.2.1 zip](https://pyerector.googlecode.com/files/pyerector-1.2.1.zip)

# Main Changes

## Issues fixed
  * Issue 12 (on Google Code) - Add ability to specify variables on the command-line (update)
  * Issue 15 (on Google Code) - Redesign iterators/mappers
  * Issue 19 (on Google Code) - Dirlist does not work as might be expected
  * Issue 20 (on Google Code) - Thread-safe operations (update)
  * Issue 21 (on Google Code) - Backward compatibility for Verbose
## New tasks
  * Echo - displays message
## Other fixes/enhancements
  * Add pyerector.pool.size variable, default to 10, to limit how many PyThread instances can be created (not including the PyErector instance).
  * Update pyerect to better use iterators.
  * Handle that PyErector always returns an exception, mainly SystemExit
  * Mark as "Failed." instead of "Done." if an error occurs; have PyErector handle a proper exit status on failure.
  * Update inheritance for LogFormatter - on py2.6, super() throws a TypeError
  * Use of Verbose and Config classes now raise DeprecationWarnings
  * Move noop and noTimer to config module.