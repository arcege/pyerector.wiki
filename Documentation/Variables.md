

## Variable
Global variables are managed through the `Variable` class, aliased as "V" from the main module (`pyerector.V`).

### Usage
```
Variable('name', 'value')
Variable('name').value = 'value'
(Variable('name').value is Variable('name').value)
(Variable('name').value == str(Variable('name'))
print Variable('name')

x = Variable('name1', 'value1')
y = Variable('name2', x)
(str(y) == str(x))
```

## FileVariable
Similar to a Variable, but holds a filename such that when referenced, the contents is retrieved.  Since the variable namespace is shared, a Variable instance with the same name will retrieve the filename.

### Usage
```
fv = FileVariable('file', 'test.txt')
(Variable('file').value == 'test.txt')
(fv.value == str(fv))
(fv.value == open('test.txt', 'rt').read().decode('UTF-8'))
fv.value = 'test2.txt'
(Variable('file').value == 'test2.txt')
(fv.value != open('test.txt', 'rt').read().decode('UTF-8'))
```

## VariableSet
A set of Variables within the same scope; useful for the [Tokenize](Documentation/Standard/Tasks.md#Tokenize) task.
### Usage
```
vset = VariableSet(Variable("A", 1), Variable("B", 2))
vset.add(Variable("C", 3))
vset["D"] = 4; Variable("D").value == 4
for v in vset:
    print v
```