---
title: model::DislocationJunctionFormation

---

# model::DislocationJunctionFormation



 [More...](#detailed-description)


`#include <DislocationJunctionFormation.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DislocationJunctionFormation](Classes/classmodel_1_1_dislocation_junction_formation.md#function-dislocationjunctionformation)**([DislocationNetworkType](Files/py_mo_d_e_lib_8cxx.md#typedef-dislocationnetworktype) & DN_in) |
| void | **[formJunctions](Classes/classmodel_1_1_dislocation_junction_formation.md#function-formjunctions)**(const double & dx) |
| void | **[initFromFile](Classes/classmodel_1_1_dislocation_junction_formation.md#function-initfromfile)**(const [std::string](Files/triangle_8cpp.md#variable-string) & fileName) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| double | **[collisionTol](Classes/classmodel_1_1_dislocation_junction_formation.md#variable-collisiontol)**  |
| const size_t | **[maxJunctionIterations](Classes/classmodel_1_1_dislocation_junction_formation.md#variable-maxjunctioniterations)** <br>The tolerance (in units of distance) used for collision detection.  |
| const int | **[verboseJunctions](Classes/classmodel_1_1_dislocation_junction_formation.md#variable-verbosejunctions)**  |
| const double | **[infiniteLineLength](Classes/classmodel_1_1_dislocation_junction_formation.md#variable-infinitelinelength)**  |

## Detailed Description

```cpp
template <typename DislocationNetworkType >
class model::DislocationJunctionFormation;
```

## Public Functions Documentation

### function DislocationJunctionFormation

```cpp
DislocationJunctionFormation(
    DislocationNetworkType & DN_in
)
```


### function formJunctions

```cpp
void formJunctions(
    const double & dx
)
```


### function initFromFile

```cpp
static void initFromFile(
    const std::string & fileName
)
```


## Public Attributes Documentation

### variable collisionTol

```cpp
static double collisionTol =10.0;
```


### variable maxJunctionIterations

```cpp
const size_t maxJunctionIterations;
```

The tolerance (in units of distance) used for collision detection. 

### variable verboseJunctions

```cpp
const int verboseJunctions;
```


### variable infiniteLineLength

```cpp
const double infiniteLineLength;
```


-------------------------------

Updated on 2026-07-21 at 18:38:10 +0000