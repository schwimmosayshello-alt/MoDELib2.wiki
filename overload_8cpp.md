---
title: examples/overload.cpp

---

# examples/overload.cpp



## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[Overload_Test](Classes/class_overload___test.md)** <br>[A]() short description.  |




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

Updated on 2026-07-21 at 18:47:53 +0000
