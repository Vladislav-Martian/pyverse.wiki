```py
from pyvorse.core import functor
```
```py
@functor
def f(func, value):
    func.value = value

f(10)

f.value == 10 # True
```