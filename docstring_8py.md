---
title: examples/docstring.py

---

# examples/docstring.py



## Namespaces

| Name           |
| -------------- |
| **[docstring](Namespaces/namespacedocstring.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[docstring::PyClass](Classes/classdocstring_1_1_py_class.md)**  |




## Source code

```python
"""@package docstring
Documentation for this module.

More details.
"""

def func():
    """Documentation for a function.

    More details.
    """
    pass

class PyClass:
    """Documentation for a class.

    More details.
    """
   
    def __init__(self):
        """The constructor."""
        self._memVar_memVar = 0;
   
    def PyMethod(self):
        """Documentation for a method."""
        pass
     
```


-------------------------------

Updated on 2026-07-28 at 14:36:37 +0000
