---

![Diagram](images/classmodel_1_1_grain_boundary_transmission__coll__graph.jpg)
title: model::GrainBoundaryTransmission

---

# model::GrainBoundaryTransmission



 [More...](#detailed-description)


`#include <GrainBoundaryTransmission.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[GrainBoundaryTransmission](classmodel_1_1_grain_boundary_transmission#function-grainboundarytransmission)**([DislocationNetworkType](py_mo_d_e_lib_8cxx#typedef-dislocationnetworktype) & DN_in) |
| size_t | **[directTransmit](classmodel_1_1_grain_boundary_transmission#function-directtransmit)**() |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const size_t | **[grainBoundaryTransmissionModel](classmodel_1_1_grain_boundary_transmission#variable-grainboundarytransmissionmodel)**  |

## Detailed Description

```cpp
template <typename DislocationNetworkType >
class model::GrainBoundaryTransmission;
```

## Public Functions Documentation

### function GrainBoundaryTransmission

```cpp
inline GrainBoundaryTransmission(
    DislocationNetworkType & DN_in
)
```


### function directTransmit

```cpp
inline size_t directTransmit()
```


## Public Attributes Documentation

### variable grainBoundaryTransmissionModel

```cpp
const size_t grainBoundaryTransmissionModel;
```


-------------------------------

Updated on 2026-07-29 at 15:48:48 +0000
