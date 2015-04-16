# Welcome to the proclib wiki!

Proclib is a high-level library that wraps over the standard library
subprocess module. It provides helpful conveniences like automatic
splitting of commands using ``shlex.split``. Mandatory code example:

```python
>>> from proclib.api import spawn
>>> r = spawn(['cat'], data='stdin\n')
>>> r.stdout
'stdin\n'
>>> r.returncode
0
```


## Streaming

"But it reads the entire stdout!", you say. For long running, expensive
processes it is recommended that you use the streaming variant. The
streaming processes allow you to read from ``stdout`` and ``stderr``
asynchronously (the command runs in a `sub` process). For example:

```python
>>> from proclib.api import stream
>>> with stream(['yes', 'head -n 2']) as r:
...     for item in r.stdout:
...         print(item)
...
y
y
```

With long running processes you often need to pass huge files of data
(preferrably not _XML_!) in. To do that you simply need to pass a
file object (a 'real' one, not StringIO or BytesIO, unfortunately)
to the ``fileobj`` parameter. For example:

```python
>>> stream(['head -n 20', 'tail -n 4'], fileobj=open('README.rst'))
<Response [tail]>
```

The second one would hopefully cater more to users with heavier
workloads than normal. With the streaming feature, Proclib allows
you to use a sane language to glue together components of your
system to create a data processing pipeline that is written in
a variety of languages.