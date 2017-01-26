

To keep things simplified, I've added functionality to help programming appropriately.  Routines like a (more) unified sub-process call (combining subprocess.Popen and popen2.Popen4).

## Exclusions
A set of filenames used by Iterators.  The default set of filenames are: `*`.pyc, `*`~, .`*`.swp, .git, .hg., .svn, CVS, pycache.
### Methods
#### constructor
`Exclusions(items=(), usedefaults=True)`
#### match
Return True if the given string matches one of the entries in the set, using fnmatch.fnmatchcase.
#### set\_defaults
Add to or reset the default filenames.

`excl.set_defaults(items=(), reset=False)`
## normjoin
Normalize and join more than one pathname component.
Same as os.path.join(os.path.join(`*`args)).

The [Path](Path.md) class should now be used instead.

## Subcommand
Handles some of the subprocess details.
### Members
#### cmd
Tuple of the command and arguments to call.
#### wdir
Working directory, default is current directory.
#### env
Environment to spawn with.
#### infile
Parameter passed as `stdin`; default is None.
#### outfile
Parameter passed as `stdout`; default is None.
#### errfile
Parameter passed as `stderr`; default is None.
#### stdin
Write-only file object connected to subprocess' stdin.
#### stdout
Read-only file object connected to subprocess' stdout.
#### stderr
Read-only file object connected to subprocess' stderr.
#### returncode
Exit status of the subprocess when finished.  If negative, then `abs(returncode)` is the signal raised; otherwise the value returned by `exit()`.
#### proc
(Internal) Object representing the subprocess itself.
### Methods
#### constructor
`Subprocess(cmd, wdir=os.curdir, env={}, wait=True, stdin=None, stdout=None, stderr=None)`
#### destructor
Terminates a running process if still running.
#### close
Close files opened by Subprocess.

`subp.close()`
#### terminate
Terminate (SIGTERM) the running subprocess.  Raises AssertionError if a subprocess is not running.

`subp.terminate()`
#### kill
Kill (SIGKILL) the running subprocess.  Raises AssertionError if a subprocess is not running.

`subp.kill()`
#### poll
Return True if the subprocess is still running.

`bool = subp.poll()`
#### wait
Wait until the subprocess finishes and return the exit status.

`subp.wait()`

## Verbose
A debugging tool.  If on, then messages will be emitted.  It must be explicitly imported.

```
from pyerector.helper import Verbose # or import pyerector; pyerector.helper.Verbose
verbose = Verbose()
print 'Are we on?', bool(verbose)
verbose("This is a message that won't be emitted.")
verbose.on()
verbose("This message will be emitted.")
if verbose:
   print 'In verbose mode.'
```
### Global instances

* `display` - always emit
* `warn`    - always emit, unless --quiet
* `verbose` - emit if --verbose
* `debug`   - emit if the DEBUG environment variable is non-empty

### Members
#### stream
File object to write to; default is `sys.stdout`.
#### eoln
Line termination string; default is `os.linesep`.
#### state
Boolean to determine if on or off.
#### prefix
String to prepend to the message.  Also uses the `PYERECTOR_PREFIX` environment variable.  Value is taken as a UTF-8 (Latin-1) encoded string.  Between the prefix and the message is a ': ' string.  The default is an empty string.

### Methods
#### constructor
Pass a boolean to initialize the state; default is False.

`Verbose(state=False)`
#### `__bool__`
Return the current state.

`bool(verbose)`
#### `__nonzero__`
Backward compatibility for bool.
#### `__call__`
Call as a function to conditionally emit messages.  Arguments are cast as strings and concatenated together with a single space.  The resulting string is passed to the write method if the state is True.

`verbose("this is a message to", user)`
#### write
Write the given message to the stream, followed by the eoln string.  The stream is flushed after emitting the string.

If prefix is not an empty string, then before emitting the message, emit the prefix followed by ': '.
