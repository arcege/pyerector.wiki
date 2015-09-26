# Downloads

  * [PyErector 1.2.0 egg](https://pyerector.googlecode.com/files/pyerector-1.2.0.egg)
  * [PyErector 1.2.0 tgz](https://pyerector.googlecode.com/files/pyerector-1.2.0.tgz)
  * [PyErector 1.2.0 zip](https://pyerector.googlecode.com/files/pyerector-1.2.0.zip)

# Main Changes

## Issues fixed

  * Issue 11 (on Google Code) - Better use of variables; including showing variables on verbose output of "help" target.
  * Issue 12 (on Google Code) - Add ability to specify variables on the command-line: if a target has an equal sign ("="), then it is taken as a variable assignment.
  * Issue 13 (on Google Code) - Update Version model.
  * Issue 16 (on Google Code) - Convert from Config to Variable; Initer.config is kept for backward compatibility, but just references Variable
  * Issue 18 (on Google Code) - Replace Verbose instances with Python's logging module.
    * Add a "DISPLAY" log level above ERROR; keep the display() routine
    * Use new State class instead for noop and noTimer.
  * Issue 20 (on Google Code) - Make the product thread-safe
## New targets
  * InitVCS, initializes the version control support
## New tasks
  * SubPyErector, call other PyErector projects
## Other fixes/enhancements
  * Two new constructs: Sequential and Parallel; Parallel is a subclass of Sequential; "uptodates", "dependencies" and "tasks" members of implicitly instances of Sequential; "uptodates" cannot be Parallel, but the other two can be.  Parallel targets/tasks are executed in separate threads but may access Variables without concern (see Issue 20 (on Google Code)).
  * Add execution stacks for Target and Task instances; this stack is displayed instead of Python's on errors.
  * Add default variables on startup:
    * basedir (set by PyErector and Initer instantiation)
    * pyerector.vcs.version
    * pyerector.vcs.branch
    * pyerector.vcs.tags
    * pyerector.release.product
    * pyerector.release.number
  * Handle PYERECTOR\_PREFIX envvar better.
  * Remove extraneous "hasformat" functionality.
  * Fixes to unit tests.
  * Better help strings.