---

![Diagram](images/structmodel_1_1_dislocation_field_base__coll__graph.jpg)
title: model::DislocationFieldBase

---

# model::DislocationFieldBase



 [More...](#detailed-description)


`#include <DislocationFieldBase.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[initFromFile](structmodel_1_1_dislocation_field_base#function-initfromfile)**(const [std::string](triangle_8cpp#variable-string) & fileName)<br>dim x dim identity matrix  |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| double | **[a](structmodel_1_1_dislocation_field_base#variable-a)** <br>Dislocation core size.  |
| double | **[a2](structmodel_1_1_dislocation_field_base#variable-a2)** <br>Dislocation core size squared.  |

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

Updated on 2026-07-29 at 15:56:19 +0000
