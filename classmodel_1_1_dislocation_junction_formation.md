---

![Diagram](images/classmodel_1_1_dislocation_junction_formation__coll__graph.jpg)
title: model::DislocationJunctionFormation

---

# model::DislocationJunctionFormation



 [More...](#detailed-description)


`#include <DislocationJunctionFormation.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DislocationJunctionFormation](classmodel_1_1_dislocation_junction_formation#function-dislocationjunctionformation)**([DislocationNetworkType](py_mo_d_e_lib_8cxx#typedef-dislocationnetworktype) & DN_in) |
| void | **[formJunctions](classmodel_1_1_dislocation_junction_formation#function-formjunctions)**(const double & dx) |
| void | **[initFromFile](classmodel_1_1_dislocation_junction_formation#function-initfromfile)**(const [std::string](triangle_8cpp#variable-string) & fileName) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| double | **[collisionTol](classmodel_1_1_dislocation_junction_formation#variable-collisiontol)**  |
| const size_t | **[maxJunctionIterations](classmodel_1_1_dislocation_junction_formation#variable-maxjunctioniterations)** <br>The tolerance (in units of distance) used for collision detection.  |
| const int | **[verboseJunctions](classmodel_1_1_dislocation_junction_formation#variable-verbosejunctions)**  |
| const double | **[infiniteLineLength](classmodel_1_1_dislocation_junction_formation#variable-infinitelinelength)**  |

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

Updated on 2026-07-29 at 15:56:18 +0000
