# Welcome to the proclib wiki!

Proclib is a high-level library that wraps over the standard library
subprocess module. It provides helpful conveniences like automatic
splitting of commands using ``shlex.split``. Mandatory code example:

```python
>>> from proclib.api import spawn
>>> spawn(['cat'], data='stdin\n')
```