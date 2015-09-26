Superclass for Target and Task classes.

## Interface
### Methods
### `__call__`
`inst(*args, **kwargs)`

All tasks are started by calling the instance as if it was any other routine, with positional (`args`) and keyword (`kwargs`) arguments.  These are then made available to the `run` method through `get_args` and `get_kwarg` respectively.
### `run`
`inst.run()`

By default, this does nothing.  It is meant to be overwritten in subclasses.  Called by `__call__`.
### `get_args`
`inst.get_args(name)`

Return the positional arguments passed into `__call__`. The `get_args` method takes a member name to retrieve values if none were given by `__call___`.  For example:
```
class Foo(Task):
   widgets = ('bar', 'xyzzy')
   def run(self):
      print self.get_args('widgets')
foo = Foo()
foo() => "('bar', 'xyzzy')"
foo('spam') => "('spam',)"
```
During the first call to `foo()`, the contents of `foo.widgets` would be printed.  During the second call to `foo('spam')`, the arguments passed (tuple including the string 'spam') would be printed.
### `get_kwarg`
`inst.get_kwarg(name, typeval, noNone=False)`

The `get_kwarg` method takes a member/key name and a data type (or None), and the optional `noNone` keyword parameter.

If the member/key name was passed to the `__call__` method, then that value is returned.  Otherwise, a member of the same name is found.

If no keyword and no member is found and `noNone` is False, return None.  If no keyword is found (is None) and `noNone` is True, raise a ValueError.

If noNone is True or the value found is not None, then compare the data type with the given typeval.  Raise an exception if not a valid type.

```
class Foo(Task):
   dest=None
   count=10
   def run(self):
       print self.get_kwarg('dest', str, noNone=True),
       print self.get_kwarg('count', int)
foo = Foo()
foo(dest='hi') => 'hi 10'
foo(dest='hi', count=5) => 'hi 5'
foo() => ValueError
foo(dest='hi', count='five') => AssertionError
```
### `get_files`
`inst.get_files(seq)`

Return an [iterator](Documentation/Iterators.md) will be returned based on the sequence passed, or the contents of the `files` member.
If the member `noglob` is True or the `noglob` keyword is passed to `__call__`, then the POSIX file pattern matching will no be performed.
### `join`
`inst.join(*path)`

Return a full pathname, relative to the current [basedir](Documentation/Basedir.md).  This is equivalent to `os.path.normpath(os.path.join((Initer.config.basedir,) + path))`.