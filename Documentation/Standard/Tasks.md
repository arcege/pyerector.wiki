

Below, the following types are accepted for the relevant members:

* files - sequence of strings or Iterator instances.
* exclude - [Exclusions](Documentation/Helper.md#Exclusions) instance or sequence of strings.
* dest - string
* name - string
* srcdir/dstdir - string
* noglob - boolean
* root - directory
## Chmod
Change the permissions mode (see POSIX chmod(1) command).

Members:

* files - files to perform on.
* mode - permissions mode to change to; default: 0666.
Note that in Python3, values must be decimal or hexidecimal.
## Copy
Copy file(s) to a destination directory.

Members:

* files - files to perform on.
* dest - directory to copy files in to.
* noglob - if True, then do not expand file patterns; default: False.
## CopyTree
Copy an entire directory structure.

Members

* srcdir - directory structure to copy.
* dstdir - directory to copy to.
* exclude - sequence or Exclusions instance of files to ignore.
* excludes - deprecated, same as 'exclude'
* noglob - if True, then do not expand file patterns, default: False.
## Egg
Generate a Python "egg" (archive), similar to Zip, but with 'egg-info' data.

  * name - filename to create.
  * files - files to archive.
  * exclude - sequence or Exclusions instance of files to exclude.
## HashGen
Generate file(s) containing md5 or sha1 hash string.  For example, generates
foobar.txt.md5 and foobar.txt.sha1 for the contents of foobar.txt.

Members

  * files - files to perform on.
  * hashs - determines which hash files to create; default: ('md5', 'sha1')
## Java
Call a Java program.

Members:

  * java\_home - location of JAVA\_HOME; default is ${JAVA\_HOME} envvar.
  * classpath - sequence of directories to include in the classpath.
  * properties - sequence of (var, val) pairs to set a system properties.
  * jar - name of jar to call.
## Mkdir
Create directories.

Members:

  * files - names to create.
## PyCompile
Precompile Python modules.

Members:

  * files - files to generate pyc files for.
  * dest - directory to create files in.
  * version - Determine which version of Python to use, '2' or '3'; default: '2'.
## Remove
Remove files or directories.

Members:

  * files - files to perform on.
  * noglob - if True, then do not expand file patterns; default: False.
## Shebang
Subclass of Copy task; replaces first line with a given program.  This is a destructive task, if the 'dest' member is not set properly.

Members:

  * files - files to perform on.
  * dest - directory to copy files in to.
  * token - match line(s) starting with this token; default: '#!'
  * program - string to replace after token
## Spawn
Spawn a subshell process, using subprocess.call.

Members:

  * cmd - sequence of arguments, including the command name/path.
  * infile - redirect command's stdin; default: no redirection.
  * outfile - redirect command's stdout; default: no redirection.
  * errfile - redirect command's stderr; default: no redirection.
  * env - dictionary to augment existing environment variables.
## SubPyErector
Call a PyErector program in a different directory.

Example:
```
SubPyErector('test', wdir='regressions')
SubPyErector('gendoc', prog='generate-doc.py', env={'format': 'html'})
```
Members:

  * targets - sequence of target names in other PyErector program
  * prog - name of other PyErector program, default is "pyerect"
  * wdir - working directory to change to
  * env - dict of environment variables pass; implicitly sets PYERECTOR\_PREFIX.
## Tar
Package files into a gzip-compressed tar file.

Members:

  * name - filename to create.
  * root - directory to use as the root; default: current directory.
  * files - files to archive.
  * exclude - sequence of names to exclude from archive; default: None.
## Tokenize
Replace tokens found in files.

Members:

  * files - files to perform on.
  * dest - directory to write files in to.
  * tokenmap - [VariableSet](Documentation/Variables.md#VariableSet) of token/value pairs.
## Touch
Create files if they do not exist.

Members:

  * files - files to perform on.
  * dest - directory to write files in to.
## Unittest
Perform unit tests (from Python unittest module).

Members:

  * modules - modules to load and test from; default: all discovered.
  * path - search path for Python modules; default: standard Python search path.
## Untar
Extract files from a gzip-compressed tar file.

Members:

  * name - filename to extract from.
  * root - directory to extract in to; default: current directory.
  * files - files to extract; default: all files
## Unzip
Extract files from a 'pkzip' file.

Members:

  * name - filename to extract from.
  * root - directory to extract in to; default: current directory.
  * files - files to extract; default: all files
## Zip
Package files into a 'pkzip' file.

Members:

  * name - filename to create.
  * files - files to archive.
  * exclude - sequence of names to exclude from archive; default: None.
