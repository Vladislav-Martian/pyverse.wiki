```@attribute - converts any function with (arg: str) to attribute processor```

```py
@attribute
def w(name:str):
    return name

#Here:
w.some == "some"
```
Еhis is literally how `w` declared. Just allows notating short string as attribute of `w` object. Thus, most code editors will issue a preliminary warning that the word does not comply with the naming conventions for variables in the language.

---

But @attribute can be much more extensive, automatically generating objects that require a name.
Oversimplified:
```py
from pyvorse.core import *

class httpcontainer:
    def __init__(self, method:str, data = {}):
        self.method = method
        self.data = data

@attribute
def httpc(name:str):
    def auto(data = {}):
        return httpcontainer(name, data)
    return auto

# now to notations are equal:
x = httpcontainer("Post", {
    "blah": "blah"
})

x = httpc.Post({
    "blah": "blah"
})
```

