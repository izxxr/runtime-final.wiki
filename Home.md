# runtime-final
Declare final Python classes and methods at runtime.

## Overview
This module provides a decorator interface to declare final
classes and methods.

This module is inspired by and is compatible with `typing.final`.
See [PEP-591](https://www.python.org/dev/peps/pep-0591) for more
details on this topic.

## Usage
```py
from runtime_final import final

@final
class Foo:
    ...

class Bar(Foo):  # Raises RuntimeError
    ...
```
And with methods:
```py
from runtime_final import final

class User:
    @final
    def edit(self):
        ...

class AnotherUser(User):
    def edit(self):  # Raises RuntimeError
        ...
```