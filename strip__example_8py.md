---
title: examples/strip_example.py

---

# examples/strip_example.py



## Namespaces

| Name           |
| -------------- |
| **[strip_example](namespacestrip__example)**  |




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

Updated on 2026-07-29 at 15:38:57 +0000
