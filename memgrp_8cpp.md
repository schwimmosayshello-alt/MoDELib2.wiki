---
title: examples/memgrp.cpp

---

# examples/memgrp.cpp

 [More...](#detailed-description)

## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[Memgrp_Test](class_memgrp___test)**  |

## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[glob_func](memgrp_8cpp#function-glob-func)**() |

## Detailed Description


docs for this file 


## Functions Documentation

### function glob_func

```cpp
void glob_func()
```




## Source code

```cpp

class Memgrp_Test
{
  public:

    void func1InGroup1();
    void func2InGroup1();

    void ungroupedFunction();
    void func1InGroup2();
  protected:
    void func2InGroup2();
};

void Memgrp_Test::func1InGroup1() {}
void Memgrp_Test::func2InGroup1() {}


void Memgrp_Test::func2InGroup2() {}
void Memgrp_Test::func1InGroup2() {}

#define A 1
#define B 2
void glob_func();
```


-------------------------------

Updated on 2026-07-28 at 15:18:38 +0000
