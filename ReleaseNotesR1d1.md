# Downloads
  * [pyerector-1.1.zip](http://code.google.com/p/pyerector/downloads/detail?name=pyerector-1.1.zip&can=2&q=)
  * [pyerector-1.1.tgz](http://code.google.com/p/pyerector/downloads/detail?name=pyerector-1.1.tgz&can=2&q=)

# Main changes

  * Include release.py in distribution files, add copyright.
  * Iterators and Mappers are now subclasses of Initer.
  * Add FileSet, StaticIterator, FileMapper and BasenameMapper iterators
  * Add uptodate method to FileMapper and its subclasses.
  * Change Uptodate to be backward-compatible subclass of FileMapper.
  * Add Tokenize task, to replace strings within a file.
  * Reorganize Tar and Zip and Untar and Unzip to have common superclasses and share methods.
  * Add --version option.
  * Add variables that can be used in any task, target or iterator.

# Close issues
  * [Issue 1](http://code.google.com/p/pyerector/issues/detail?id=1&can=1)
  * [Issue 2](http://code.google.com/p/pyerector/issues/detail?id=1&can=2)
  * [Issue 3](http://code.google.com/p/pyerector/issues/detail?id=1&can=3)