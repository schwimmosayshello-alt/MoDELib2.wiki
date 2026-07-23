---
title: model::GrainBoundaryDissociation

---

# model::GrainBoundaryDissociation



 [More...](#detailed-description)


`#include <GrainBoundaryDissociation.h>`

Inherits from std::deque< DissociateSegment< DislocationNetworkType::LinkType > >

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[GrainBoundaryDissociation](Classes/classmodel_1_1_grain_boundary_dissociation.md#function-grainboundarydissociation)**([DislocationNetworkType](Files/py_mo_d_e_lib_8cxx.md#typedef-dislocationnetworktype) & DN_in) |
| void | **[dissociate](Classes/classmodel_1_1_grain_boundary_dissociation.md#function-dissociate)**() |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| bool | **[use_GBdissociation](Classes/classmodel_1_1_grain_boundary_dissociation.md#variable-use-gbdissociation)**  |

## Detailed Description

```cpp
template <typename DislocationNetworkType >
class model::GrainBoundaryDissociation;
```

## Public Functions Documentation

### function GrainBoundaryDissociation

```cpp
inline GrainBoundaryDissociation(
    DislocationNetworkType & DN_in
)
```


### function dissociate

```cpp
inline void dissociate()
```


## Public Attributes Documentation

### variable use_GBdissociation

```cpp
static bool use_GBdissociation =false;
```


-------------------------------

Updated on 2026-07-23 at 17:34:06 +0000