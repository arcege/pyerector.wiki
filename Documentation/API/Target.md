# Target
This is the superclass for all [standard](Documentation/Standard/Targets.md) and user-defined [Documentation/Targets](Documentation/Targets.md). It's purpose is to provide a standardized framework for creating [PyErector](PyErector.md) routines.
## Interface
### Methods
#### run
`inst.run()`

Meant to be overridden.  The default does nothing.
#### call
`inst.call(name, klass, ktype, args=None)`
#### validate\_tree
`class.validate_tree()`
### Members
#### allow\_reexec
If True, then `inst.been_called` will always be False.
#### been\_called
Returns True if any instance of the target has been called before and if `allow_reexec` is False.
### Inherited
Methods and members from [Initer](Documentation/Initer.md).