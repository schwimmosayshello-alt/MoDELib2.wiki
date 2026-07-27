---
title: examples/diagrams_d.h

---

# examples/diagrams_d.h



## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[D](Classes/class_d.md)**  |




## Source code

```cpp
#ifndef _DIAGRAM_D_H
#define _DIAGRAM_D_H
#include "diagrams_a.h"
#include "diagrams_b.h"
class C;
class D : virtual protected  A, private B { public: C m_c; };
#endif
```


-------------------------------

Updated on 2026-07-27 at 18:56:12 +0000
