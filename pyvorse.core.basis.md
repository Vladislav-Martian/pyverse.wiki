Like `object` class, but with some new static methods, always hash-able, and new way to change string representation.

Static methods:
- new(*args, **kwargs) - creates new instance of class
- getClass() - return class
- getClassName() - returns name of the class
- getClassQualName() - like prev, but name returned with module and submodeules name.


Methods:
- id() - just returns id(self)
- hexid() - returns string with hexadecimal representation of the object`s id.

.repr() method:
Returns string like "[pyvorse.core.basis]"
or if extended like "[myclass]: <additional text>"

---

```py
class meta(basis):
    def __init__(self, met={}):
        self.meta = met

    def repr(self, data=None):
        return super().repr(self.meta)

x = meta({0:0})
print(x)
```
```
[meta]: {0:0}
```