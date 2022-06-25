The `final` decorator is the core of this module. This decorator allows you to declare a class or a method as "final".

- The classes that are decorated with `final` decorator cannot be subclassed.
- The methods that are decorated with `final` decorator cannot be overridden in the subclasses.

Example:
```py
@final
class User:
  ...

# This line will raise RuntimeError.
class ForbiddenUser(User):
  ...
```

All methods in a class that are marked as `final` *cannot* be overridden in the subclasses.
```py
class User:
  @final
  def delete(self):
    print("Deleting user")

class SpecialUser(User):
  # This line will raise RuntimeError.
  def delete(self):
    ...
```

The `final` decorator is completely compatible with the [`typing.final`](https://docs.python.org/3/library/typing.html#typing.final) decorator. You can easily make your type checker happy by using the [`typing.TYPE_CHECKING`](https://docs.python.org/3/library/typing.html#typing.TYPE_CHECKING) constant which is always True for type checkers and is False at runtime.

```py
from typing import TYPE_CHECKING

if TYPE_CHECKING:
  from typing import final
else:
  from runtime_final import final
```

Type checkers will silently ignore anything in `else` clause but this clause will always be executed at runtime.