# Targets

The primary purpose of the Targets is to organize what work (performed by [tasks](DocR1Tasks.md)) is to be done.

Targets include four primary constructs for organization:
  1. Dependencies - Other targets that would be called first.
  1. Uptodates - determine if destination files are out of date.
  1. [Tasks](DocR1Tasks.md) - units of work to be performed, zero or more.
  1. [run](#run.md) method - home-grown routine, meant to be overridden.

A target calls the above constructs in that order.  If all the Uptodates return true, then the tasks and run() method will not be called.

## Standard Targets

A number of [standard targets](DocR1StdTargets.md) have already been defined, such as [All](DocR1StdTargets#All.md) and [Build](DocR1StdTargets#Build.md).

Using these standard targets by subclassing or directly instantiating with [dependencies](DocR1Target#dependencies.md) members.

## Creating new targets
Easily create a subclass of the `Target` class, overriding the run() method or the members.
```
class Realclean(Target):
    """Clean up the cruft (including pyc) files."""
    tasks = (
        Remove(files=(
            FileList('pyerector', 'pyerector/py2', 'testsrc', pattern='*.pyc'),
            FileList('pyerector', 'pyerector/py3', 'testsrc', pattern='__pycache__'),
        )),
    )
    dependencies = (Clean,)
```