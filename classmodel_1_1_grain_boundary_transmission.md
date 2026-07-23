---
title: model::GrainBoundaryTransmission

---

# model::GrainBoundaryTransmission



 [More...](#detailed-description)


`#include <GrainBoundaryTransmission.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[GrainBoundaryTransmission](Classes/classmodel_1_1_grain_boundary_transmission.md#function-grainboundarytransmission)**([DislocationNetworkType](Files/py_mo_d_e_lib_8cxx.md#typedef-dislocationnetworktype) & DN_in) |
| size_t | **[directTransmit](Classes/classmodel_1_1_grain_boundary_transmission.md#function-directtransmit)**() |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const size_t | **[grainBoundaryTransmissionModel](Classes/classmodel_1_1_grain_boundary_transmission.md#variable-grainboundarytransmissionmodel)**  |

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

Updated on 2026-07-23 at 17:34:06 +0000