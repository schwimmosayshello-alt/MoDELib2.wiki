---
title: examples/strip_example.py

---

# examples/strip_example.py



## Namespaces

| Name           |
| -------------- |
| **[strip_example](Namespaces/namespacestrip__example.md)**  |




## Source code

```python
import sys
do_print = False
for line in sys.stdin:
    if line.startswith("%--- Begin generated contents ---"):
       do_print = True
    elif line.startswith("%--- End generated contents ---"):
       do_print = False
    elif do_print:
       sys.stdout.write(line)
```


-------------------------------

Updated on 2026-07-21 at 18:47:53 +0000
