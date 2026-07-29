---
title: examples/overload.cpp

---

# examples/overload.cpp



## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[Overload_Test](class_overload___test)** <br>[A]() short description.  |




## Source code

```cpp
class Overload_Test 
{
  public:
    void drawRect(int,int,int,int);
    void drawRect(const Rect &r);
};

void Overload_Test::drawRect(int x,int y,int w,int h) {}
void Overload_Test::drawRect(const Rect &r) {}
```


-------------------------------

Updated on 2026-07-29 at 15:38:57 +0000
