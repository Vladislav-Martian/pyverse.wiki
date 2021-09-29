```py
from pyvorse.core import throws, isthrows, trycall, safe
```

```py
@throws(ValueError)
def case():
    raise ValueError("TestError")

# using in try..except
try:
    case()
except case.__throws__ as e: # multiple error classes can be handled in this notation.
    logger.error(e)

# using test
isthrows(case, ValueError) # True

# trycall
result, error = trycall(case) # result == None, error == ValueError instance

# @safe
@safe
def case():
    raise ValueError("TestError")

result, error = case() # result == None, error == ValueError instance
```