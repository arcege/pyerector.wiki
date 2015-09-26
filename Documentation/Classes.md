# Classes

Most of the calling script will be composed of either modifying members of existing [standard Target](Documentation/Standard/Targets.md) classes or subclassing the [Target](Documentation/API/Target.md) class.

Targets call [Tasks](Documentation/Tasks.md).  Tasks perform standard operations, like Remove, Mkdir, Copy, Tar.  Like targets, tasks can be subclassed from the [Task](Documentation/API/Task.md) class.

Lastly, there are [Iterators](Documentation/Iterators.md), which allow tasks to operate on a sequence of files or objects.  For most functionality, there is little need to subclass iterators, but it's as easy as the other classes.

## Subclassing
### What to override
The routine to override for Target and Task is the `run()` method.  The default method is a stub.

### execution
For Targets and Tasks, execution is from calling an instance as a function (e.g. `Target()()`).  For Iterators, it is being called as a iter() object.
#### Targets
Targets have much more logic, executing the following in order:
  1. validating dependencies, uptodate objects and tasks associated with the target.
  1. If `been_called` member is True, do nothing
  1. call appropriate objects in `uptodates` member
  1. call appropriate objects in `dependencies` member
  1. call appropriate objects in `tasks` member
  1. call `run()` method
  1. set `been_called` member to True
This sequence is only called once (see `allow_reexec` below).
#### Tasks
Tasks will simply run the `run()` method.
#### Iterators
Iterators do not call a `run` method, but instead are called as Python iterators.
### allow\_reexec
Targets should only execute once, not matter how many times they have been called.  If a target's instance member `allow_reexec` is False, then the target will only be executed once; if True, then the target can be called multiple times.

## Examples

```
class CCompile(Task):
    files = ()
    compiler = 'gcc'
    options = []
    def run(self):
        import pyerector
        for file in self.get_files(self.get_args('files')):
            cmd = [self.compile] + options + [file]
            Spawn(cmd)()  # raises pyerector.Error
```