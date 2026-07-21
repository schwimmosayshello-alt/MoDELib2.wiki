---
title: model::DislocationFieldBase

---

# model::DislocationFieldBase



 [More...](#detailed-description)


`#include <DislocationFieldBase.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[initFromFile](Classes/structmodel_1_1_dislocation_field_base.md#function-initfromfile)**(const [std::string](Files/triangle_8cpp.md#variable-string) & fileName)<br>dim x dim identity matrix  |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| double | **[a](Classes/structmodel_1_1_dislocation_field_base.md#variable-a)** <br>Dislocation core size.  |
| double | **[a2](Classes/structmodel_1_1_dislocation_field_base.md#variable-a2)** <br>Dislocation core size squared.  |

## Detailed Description

```cpp
template <int dim>
struct model::DislocationFieldBase;
```

## Public Functions Documentation

### function initFromFile

```cpp
static void initFromFile(
    const std::string & fileName
)
```

dim x dim identity matrix 

## Public Attributes Documentation

### variable a

```cpp
static double a =1;
```

Dislocation core size. 

### variable a2

```cpp
static double a2 =1;
```

Dislocation core size squared. 

-------------------------------

Updated on 2026-07-21 at 18:47:51 +0000