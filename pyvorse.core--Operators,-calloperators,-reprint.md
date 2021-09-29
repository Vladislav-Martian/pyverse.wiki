```py
from pyvorse.core import Operators, calloperators, reprint
```
```py
# Exact declaration for reprint
@calloperators(Operators.All)
def reprint(*args, **kwargs):
    print(*args, **kwargs)
    if len(args) == 1:
        return args[0]

# next notations are equal
reprint("text")
reprint - "text"

# and reprint returns value if it is single argument. You can use it simply on debugging stage.
x = reprint - "value"
x = reprint("value")
# equal to:
x = "value"
# but prints it to console

"""
Decorator returns new object, operand. Operand can be called as default function call, but now it handles operators with that function.
Operators:
Add +
Subtract -
Multiply *
Divide /
FloorDivide //
Modulo %
Power **
All = Add | Subtract | Multiply | Divide | FloorDivide | Modulo | Power
Operators can be combined with `|` operator
"""
```