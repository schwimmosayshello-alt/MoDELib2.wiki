---

![Diagram](images/structmodel_1_1_periodic_plane_patch_i_o__coll__graph.jpg)
title: model::PeriodicPlanePatchIO

---

# model::PeriodicPlanePatchIO



 [More...](#detailed-description)


`#include <PeriodicGlidePlane.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](structmodel_1_1_periodic_plane_patch_i_o#typedef-vectordim)**  |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](structmodel_1_1_periodic_plane_patch_i_o#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PeriodicPlanePatchIO](structmodel_1_1_periodic_plane_patch_i_o#function-periodicplanepatchio)**() |
| | **[PeriodicPlanePatchIO](structmodel_1_1_periodic_plane_patch_i_o#function-periodicplanepatchio)**(const [PeriodicPlanePatch](structmodel_1_1_periodic_plane_patch)< dim > & patch) |
| | **[PeriodicPlanePatchIO](structmodel_1_1_periodic_plane_patch_i_o#function-periodicplanepatchio)**(std::stringstream & ss) |
| | **[PeriodicPlanePatchIO](structmodel_1_1_periodic_plane_patch_i_o#function-periodicplanepatchio)**() |
| | **[PeriodicPlanePatchIO](structmodel_1_1_periodic_plane_patch_i_o#function-periodicplanepatchio)**(const [PeriodicPlanePatch](structmodel_1_1_periodic_plane_patch)< dim > & patch) |
| | **[PeriodicPlanePatchIO](structmodel_1_1_periodic_plane_patch_i_o#function-periodicplanepatchio)**(std::stringstream & ss) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| size_t | **[glidePlaneID](structmodel_1_1_periodic_plane_patch_i_o#variable-glideplaneid)**  |
| size_t | **[patchBoundaryID](structmodel_1_1_periodic_plane_patch_i_o#variable-patchboundaryid)**  |
| [VectorDim](structmodel_1_1_periodic_plane_patch_i_o#typedef-vectordim) | **[shift](structmodel_1_1_periodic_plane_patch_i_o#variable-shift)**  |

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

Updated on 2026-07-29 at 15:48:49 +0000
