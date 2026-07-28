---
title: examples/relates.cpp

---

# examples/relates.cpp



## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[String](Classes/class_string.md)**  |

## Functions

|                | Name           |
| -------------- | -------------- |
| int | **[strcmp](Files/relates_8cpp.md#function-strcmp)**(const [String](Classes/class_string.md) & s1, const [String](Classes/class_string.md) & s2) |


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

Updated on 2026-07-28 at 14:36:37 +0000
