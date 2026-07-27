---
title: examples/func.h

---

# examples/func.h



## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[Fn_Test](Classes/class_fn___test.md)** <br>[Fn_Test]() class.  |




## Source code

```cpp
class Fn_Test
{
  public:
    const char *member(char,int) throw(std::out_of_range);
};

const char *Fn_Test::member(char c,int n) throw(std::out_of_range) {}
```


-------------------------------

Updated on 2026-07-27 at 18:56:12 +0000
