# Tasks

The primary purpose of the Tasks is to perform the work that needs to be done.  [Targets](Documentation/Targets.md) provide the organisational framework, but the Tasks do the job.

The [Task](Documentation/API/Task.md) class is the superclass of all tasks and can be subclassed directly (see example below).

## Standard Tasks
A number of [standard tasks](Documentation/Standard/Tasks.md) have already been defined, such as [Copy](Documentation/Standard/Tasks.md#Copy) and [Tar](DodR1Standard/Tasks.md#Tar).

Using these standard tasks by subclassing or instantiating directly with [Target's tasks](Documentation/API/Target.md#tasks) members.

## Creating new tasks

Easily create a subclass of the `Task` class, overriding the `run` method.  For example:

```
class Tokenize(Task):
    """Replace tokens found in tokenmap with their associated values in
each file."""
    files = ()
    dest = None
    tokenmap = {}
    def run(self):
        import re
        def repltoken(m, map=self.tokenmap):
            return map.get(m.group(0), '')
        patt = '|'.join(tuple(self.get_kwarg('tokenmap', dict)))
        tokens = re.compile(r'\b%s\b' % patt, re.MULTILINE)
        mapper = FileMapper(self.get_files(self.get_args('files')),
                            destdir=self.get_kwarg('dest', str))
        for (sname, dname) in mapper:
            contents = tokens.sub(repltoken,
                                  open(self.join(sname), 'rt').read())
            open(self.join(dname), 'wt').write(contents)
```