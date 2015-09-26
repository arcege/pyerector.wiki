These are examples of using PyErector and idioms to perform common tasks.



# Clean and create directories
```
Clean.files = ('build', 'dist')
InitDirs.files = ('build', 'dist')
```

# Copy program removing extension
```
Copy(
    BasenameMapper('program.py', dest='build')
)
```

# Copy files to directory
```
Copy(IdentityMapper('*', destdir='build'))
```

# Copy tree to directory
```
Copy(
   DirList('src', destdir='build')
)
```
which is the same as:
```
Copy('src', dest='build', recurse=True, fileonly=False)
```

# Copy files, excluding test**files
```
Copy('src', dest='build', exclude='test*')
```**

# Empty Exclusions but with version control
```
Exclusions(usedefaults=False)
```

# Empty Exclusions without version control
```
Exclusions(usedefaults=None)
```

# Add release information
```
class release:
    product = 'widget'
    number = '0.1'
Compile.tasks = (
    Echo('release %s-%s', release.product, release.number),
    Tokenize(
        normjoin('build', 'version.py'),
        tokenmap=VariableSet(
            Variable('%release.product%', release.product),
            Variable('%release.number%', release.number),
            Variable('%hg.version', Variable('hg.version')),
            Variable('%hg.branch%', Variable('hg.branch')),
            Variable('%hg.tags%', Variable('hg.tags')),
        )
    )
)
```

# Make distributions
```
Clean = ('build', 'dist')
InitDirs = (normjoin('build', App.name), 'dist')
Packaging.tasks = (
    Egg('*', name=normjoin('dist', '%s.egg' % App.name), root=normjoin('build', App.name),
    Tar(App.name, name=normjoin('dist', '%s.tgz' % App.name), root='build'),
    Zip(App.name, name=normjoin('dist', '%s.zip' % App.name), root='build'),
    HashGen(
        normjoin('dist', '%s.egg' % App.name),
        normjoin('dist', '%s.tgz' % App.name),
        normjoin('dist', '%s.zip' % App.name),
    ),
)
```

# 1-N Uptodate
```
Compile.uptodates = (
  Uptodate(sources=('release.py',)
      destinations=FileList('build', pattern='*.py'))
  ),
)
```

# N-1 Uptodate
```
Compile.uptodates = (
    IdentityMapper(
        normjoin('bin', '*',
        destdir=normjoin('build', 'result')
    ),
)
```