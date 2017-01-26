

## Path
An abstraction of os, os.path and os.path.stat modules in a single class.

Evaluation of Variables occur on reference, not on instance instantiation.  This means that
changing the variable value will change the evaluation of the Path instance.

    v = V('filename', 'file1')
    p = Path('tmp', v)
    p.value == os.path.join('tmp', 'file1')
    v.value = 'file2'  # change variable
    p.value == os.path.join('tmp', 'file2')

### Usage

    Path.sep  == os.sep
    Path.cwd() == os.getcwd()
    Path(Path(something)) == Path(something)

    Path(os.sep, 'etc', 'passwd').value == os.path.join(os.sep, 'etc', 'passwd')
    Path(os.sep, 'home', V['username']).value == os.path.join(os.sep, 'home', V['username'].value)

    Path('foo') + Path('bar') == os.path.join('foo', 'bar')
    Path('foo') + 'bar' == os.path.join('foo', 'bar')
    Path('foo', 'bar') - Path('foo') == 'bar'
    hash(Path('foo')) == hash('foo')
    str(Path('foo')) == Path('foo').value

    Path('foo.txt').ext == '.txt'
    Path('foo').addext('.txt') == Path('foo.txt')
    Path('foo.txt').delext('.txt') == Path('foo')

    iter(Path('path', 'to', 'dir')) == os.listdir(os.path.join('path', 'to', 'dir'))
    len(Path('path', 'to', 'dir')) == len(os.listdir(os.path.join('path', 'to', 'dir'))

    len(Path('path', 'to', 'file')) == os.path.getsize(os.path.join('path', 'to', 'file'))

    Path('path', 'to', 'something').type == {one of Path.TYPE attributes below}
    Path('path', 'to', 'something').exists == os.path.exists(os.path.join('path', 'to', 'something'))
    Path('path', 'to', 'dir').isdir == os.path.isdir(os.path.join('path', 'to', 'file'))
    Path('path', 'to', 'file').isfile == os.path.isfile(os.path.join('path', 'to', 'file'))
    Path('path', 'to', 'link').islink == os.path.islink(os.path.join('path', 'to', 'link'))

    Path('file').mtime == os.path.getmtime('file')
    Path('file').atime == os.path.getatime('file')
    Path('file').ctime == os.stat('file').st_ctime
    Path('file').mode == os.path.stat.S_IMODE(os.stat('file').st_mode)
    Path('file').utime(atime, mtime) === os.utime('file', (atime, mtime))

    Path('file').real = Path(os.path.realpath('file'))
    Path('file').abs = Path(os.path.abspath('file'))
    Path('file').dirname = Path(os.path.dirname('file'))
    Path('file').basename = Path(os.path.basename('file'))

    Path('file').open() === open('file', 'wt')  - if 'file' doesn't exist
    Path('file').open() === open('file', 'rt')  - if 'file' does exist
    Path('file').open(mode) === open('file', mode)

    Path('file').chmod(0777) === os.chmod('file', 0777)
    Path('file').copy('copy') === shutil.copy2('file', 'copy')
    Path('file').rename('newname') === os.rename('file', 'newname')
    Path('file').remove() === os.remove('file')
    Path('dir').remove() === shutil.rmtree('dir')
    Path('file').match(patt) === fnmatch.fnmatchcase('file', patt)
    Path('file').match(patt, ignorecase=True) === fnmatch.fnmatch('file', patt)
    Path('dir').glob(patt) == [n for n in os.listdir('dir') if fnmatch.fnmatchcase(patt)]
    Path('dir').chdir() === os.chdir('dir')

    Path('symlink').readlink === os.readlink('symlink')
    Path('symlink').makelink('contents') === os.symlink('contents', 'symlink')
    Path('pipe').makepipe === os.mkfifo('pipe')

    Path.TYPE.DIR == 'dir'
    Path.TYPE.FILE == 'file'
    Path.TYPE.LINK == 'link'
    Path.TYPE.NOENT == 'noent'
    Path.TYPE.OTHER == 'other'
    Path.TYPE.PIPE == 'pipe'
