# Philosophy behind Proclib

Proclib like many other libraries, are designed with the sole
purpose of making something easier to do for the user. Making
something so beautifully simple that becomes powerful due to
the ease of extensibility. The design goals behind Proclib:

 - Make everything as simple (to use) as possible.
 - Make it easy to extend. If you are having trouble extending
   your code, chances are that your users can't do it as well.
 - Write the dirty code so your users don't have to.
 - Safe and sane by default.
 - Make names and concepts that click.

## Design decisions

### ``proclib.api``

This is a trick taken from [Skyfield](https://github.com/brandon-rhodes/python-skyfield)
and [Brandon's talk](https://www.youtube.com/watch?v=FVEEndIwOSA)
about API design and the decisions behind the Skyfield library.
The idea is that there should be an explicit module that exports
the public, easy to use user-facing API and being explicit, users
know what they are importing when they do:

```python
from proclib.api import *
```

Also it makes the startup time slightly faster and reduces a whole
class of bugs known as cyclic imports. Or import hell. Whichever
you prefer.