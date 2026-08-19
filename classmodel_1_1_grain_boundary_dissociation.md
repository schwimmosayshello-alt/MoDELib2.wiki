---

![Diagram](images/classmodel_1_1_grain_boundary_dissociation__inherit__graph.jpg)
title: model::GrainBoundaryDissociation

---

# model::GrainBoundaryDissociation



 [More...](#detailed-description)


`#include <GrainBoundaryDissociation.h>`

Inherits from std::deque< DissociateSegment< DislocationNetworkType::LinkType > >

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[GrainBoundaryDissociation](classmodel_1_1_grain_boundary_dissociation#function-grainboundarydissociation)**([DislocationNetworkType](py_mo_d_e_lib_8cxx#typedef-dislocationnetworktype) & DN_in) |
| void | **[dissociate](classmodel_1_1_grain_boundary_dissociation#function-dissociate)**() |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| bool | **[use_GBdissociation](classmodel_1_1_grain_boundary_dissociation#variable-use-gbdissociation)**  |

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

Updated on 2026-08-19 at 15:33:35 +0000
