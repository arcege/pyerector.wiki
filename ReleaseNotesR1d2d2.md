# Main Changes

## Other fixes/enhancements

  * Have the Help target depend on InitVCS.
  * Fix BaseIterators to properly handle empty directories.
  * Initial setup to simplify the calling mechanisms.
  * Simplify the Target.call interface.
  * Use short-cut class instead of function-with-mutables for initialization.
  * Unittest fix for Python3.
  * If the sequence of an iterator is empty, return just an iter of an empty tuple.
  * Fix errors found by PyLint and PyCharm.