---
title: examples/relates.cpp

---

# examples/relates.cpp



## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[String](class_string)**  |

## Functions

|                | Name           |
| -------------- | -------------- |
| int | **[strcmp](relates_8cpp#function-strcmp)**(const [String](class_string) & s1, const [String](class_string) & s2) |


## Functions Documentation

### function strcmp

```cpp
int strcmp(
    const String & s1,
    const String & s2
)
```


Compares two strings. 




## Source code

```cpp

class String
{
  friend int strcmp(const String &,const String &);
};

int strcmp(const String &s1,const String &s2)
{
}

void stringDebug()
{
}
```


-------------------------------

Updated on 2026-07-29 at 15:47:15 +0000
