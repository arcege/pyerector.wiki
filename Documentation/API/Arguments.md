# Arguments

Similar to argparse.ArgumentParser, this handles arguments to Python class instantiators and methods for built-in and user-default [tasks](Tasks.md).

Tasks instances and calls have the standard generalized parameters (\*args, \*\*kwargs).  Arguments found within them are mapped against the contents of the _Arguments_ handler, assigned to the class "arguments" member.  An ArgumentSet instance is assigned as to the instance "args" member.

## Example

    handler = Arguments(
        Arguments.List('files', types=(Path, str), cast=Path),
        Arguments.Keyword('recurse', types=bool, default=False),
        Arguments.Keyword('pattern'),
        Arguments.Exclusions('exclude', usedefaults=False),
    )
    args = handler.process(('README.md', Path('pyerect')), {})
    list(args) == (Path('README.md'), Path('pyerector'))
    args.recurse == False
    args.pattern == None
    args.exclude == Exclusions(usedefaults=False)

## Arguments handler
A single handler encapsulates the possible arguments to be passed.

## ArgumentSet
This class is not exposed to export, but it will be used by the Tasks to retrieve values.  In an iterable context, the Arguments.List values will be returned.  Keywords are accessed either as attributes (object) or keywords (dict).  All items in the Arguments handler are accessible by the argument name.

There may only be a single Arguments.List instance within the handler.

## Argument types
There are three argument types, with another base class for creating new argument types.
* Arguments.List - handle positional arguments
* Arguments.Keyword - handle keyword arguments
* Arguments.Exclusions - similar to Keyword, but casting for an [Exclusions](../Helper.md)

### Type definitions
Each type instance must be given a unique name in the handler.

Except for Exclusions, all have a "types" argument, which will be a type or sequence of types; the default is the str type.  For Arguments.List, the items passed are subject to the types, not the overall sequence.

Again except for Exclusions, all have a "cast" argument, which will be a callable, a type, or None.  It is used to convert the argument value.  If cast=None, then no conversion is made.  For Arguments.List, the items passed are subject to the cast, not the overall sequence.

#### Keyword definition
In addition to the type definitions above, the Arguments.Keyword class as additional definitions.

The "default" argument is assigned when no argument is given.

The "noNone" argument forces an error when the no argument would be given.  This check is ignored if the default argument is not None.

### New types
The three defined Arguments types are built off a single superclass, Arguments.Type.  Users can create subclasses and pass them to the Arguments handler class.

For example:

    class ArgChoice(Arguments.Type):
        def __init__(self, name, types=str, cast=None, choices=()):
            super(ArgChoice, self).__init__(name, types=types, cast=cast)
            if not isinstance(choices, tuple):
                raise ValueError('choices for %s must be a tuple' % name)
            self.choices = choices
        def check_type(self, value):
            super(ArgChoice, self).check_type(value)
            if value not in self.choices:
                raise ValueError('value of %s is not one of the choices' % name)

