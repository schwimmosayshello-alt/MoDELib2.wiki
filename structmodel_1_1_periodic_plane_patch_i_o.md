---
title: model::PeriodicPlanePatchIO

---

# model::PeriodicPlanePatchIO



 [More...](#detailed-description)


`#include <PeriodicGlidePlane.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](Classes/structmodel_1_1_periodic_plane_patch_i_o.md#typedef-vectordim)**  |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](Classes/structmodel_1_1_periodic_plane_patch_i_o.md#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PeriodicPlanePatchIO](Classes/structmodel_1_1_periodic_plane_patch_i_o.md#function-periodicplanepatchio)**() |
| | **[PeriodicPlanePatchIO](Classes/structmodel_1_1_periodic_plane_patch_i_o.md#function-periodicplanepatchio)**(const [PeriodicPlanePatch](Classes/structmodel_1_1_periodic_plane_patch.md)< dim > & patch) |
| | **[PeriodicPlanePatchIO](Classes/structmodel_1_1_periodic_plane_patch_i_o.md#function-periodicplanepatchio)**(std::stringstream & ss) |
| | **[PeriodicPlanePatchIO](Classes/structmodel_1_1_periodic_plane_patch_i_o.md#function-periodicplanepatchio)**() |
| | **[PeriodicPlanePatchIO](Classes/structmodel_1_1_periodic_plane_patch_i_o.md#function-periodicplanepatchio)**(const [PeriodicPlanePatch](Classes/structmodel_1_1_periodic_plane_patch.md)< dim > & patch) |
| | **[PeriodicPlanePatchIO](Classes/structmodel_1_1_periodic_plane_patch_i_o.md#function-periodicplanepatchio)**(std::stringstream & ss) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| size_t | **[glidePlaneID](Classes/structmodel_1_1_periodic_plane_patch_i_o.md#variable-glideplaneid)**  |
| size_t | **[patchBoundaryID](Classes/structmodel_1_1_periodic_plane_patch_i_o.md#variable-patchboundaryid)**  |
| [VectorDim](Classes/structmodel_1_1_periodic_plane_patch_i_o.md#typedef-vectordim) | **[shift](Classes/structmodel_1_1_periodic_plane_patch_i_o.md#variable-shift)**  |

## Detailed Description

```cpp
template <int dim>
struct model::PeriodicPlanePatchIO;
```

## Public Types Documentation

### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,dim,1> model::PeriodicPlanePatchIO< dim >::VectorDim;
```


### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,dim,1> model::PeriodicPlanePatchIO< dim >::VectorDim;
```


## Public Functions Documentation

### function PeriodicPlanePatchIO

```cpp
PeriodicPlanePatchIO()
```


### function PeriodicPlanePatchIO

```cpp
PeriodicPlanePatchIO(
    const PeriodicPlanePatch< dim > & patch
)
```


### function PeriodicPlanePatchIO

```cpp
PeriodicPlanePatchIO(
    std::stringstream & ss
)
```


### function PeriodicPlanePatchIO

```cpp
PeriodicPlanePatchIO()
```


### function PeriodicPlanePatchIO

```cpp
PeriodicPlanePatchIO(
    const PeriodicPlanePatch< dim > & patch
)
```


### function PeriodicPlanePatchIO

```cpp
PeriodicPlanePatchIO(
    std::stringstream & ss
)
```


## Public Attributes Documentation

### variable glidePlaneID

```cpp
size_t glidePlaneID;
```


### variable patchBoundaryID

```cpp
size_t patchBoundaryID;
```


### variable shift

```cpp
VectorDim shift;
```


-------------------------------

Updated on 2026-07-23 at 17:38:50 +0000