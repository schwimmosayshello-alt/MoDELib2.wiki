---
title: model::FiniteLineSegment

---

# model::FiniteLineSegment



 [More...](#detailed-description)


`#include <FiniteLineSegment.h>`

Inherited by [model::MeshBoundarySegment< dim >](Classes/classmodel_1_1_mesh_boundary_segment.md), [model::MeshLine< dim >](Classes/structmodel_1_1_mesh_line.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](Classes/structmodel_1_1_finite_line_segment.md#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[FiniteLineSegment](Classes/structmodel_1_1_finite_line_segment.md#function-finitelinesegment)**(const [VectorDim](Classes/structmodel_1_1_finite_line_segment.md#typedef-vectordim) & p0, const [VectorDim](Classes/structmodel_1_1_finite_line_segment.md#typedef-vectordim) & p1) |
| [VectorDim](Classes/structmodel_1_1_finite_line_segment.md#typedef-vectordim) | **[snap](Classes/structmodel_1_1_finite_line_segment.md#function-snap)**(const [VectorDim](Classes/structmodel_1_1_finite_line_segment.md#typedef-vectordim) & x) const |
| [VectorDim](Classes/structmodel_1_1_finite_line_segment.md#typedef-vectordim) | **[snapToInfiniteLine](Classes/structmodel_1_1_finite_line_segment.md#function-snaptoinfiniteline)**(const [VectorDim](Classes/structmodel_1_1_finite_line_segment.md#typedef-vectordim) & x) const |
| [SegmentSegmentDistance](Classes/structmodel_1_1_segment_segment_distance.md)< dim > | **[distanceTo](Classes/structmodel_1_1_finite_line_segment.md#function-distanceto)**(const [FiniteLineSegment](Classes/structmodel_1_1_finite_line_segment.md)< dim > & other, const double & degeneracyValue =0.0) const |
| double | **[distanceTo](Classes/structmodel_1_1_finite_line_segment.md#function-distanceto)**(const [VectorDim](Classes/structmodel_1_1_finite_line_segment.md#typedef-vectordim) & x) const |
| bool | **[contains](Classes/structmodel_1_1_finite_line_segment.md#function-contains)**(const [VectorDim](Classes/structmodel_1_1_finite_line_segment.md#typedef-vectordim) & x) const |
| double | **[length](Classes/structmodel_1_1_finite_line_segment.md#function-length)**() const |
| bool | **[hasZeroLength](Classes/structmodel_1_1_finite_line_segment.md#function-haszerolength)**() const |
| [VectorDim](Classes/structmodel_1_1_finite_line_segment.md#typedef-vectordim) | **[center](Classes/structmodel_1_1_finite_line_segment.md#function-center)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [VectorDim](Classes/structmodel_1_1_finite_line_segment.md#typedef-vectordim) | **[P0](Classes/structmodel_1_1_finite_line_segment.md#variable-p0)**  |
| [VectorDim](Classes/structmodel_1_1_finite_line_segment.md#typedef-vectordim) | **[P1](Classes/structmodel_1_1_finite_line_segment.md#variable-p1)**  |

## Detailed Description

```cpp
template <int dim>
struct model::FiniteLineSegment;
```

## Public Types Documentation

### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,dim,1> model::FiniteLineSegment< dim >::VectorDim;
```


## Public Functions Documentation

### function FiniteLineSegment

```cpp
FiniteLineSegment(
    const VectorDim & p0,
    const VectorDim & p1
)
```


### function snap

```cpp
VectorDim snap(
    const VectorDim & x
) const
```


xpoint to be snapped to the [FiniteLineSegment](Classes/structmodel_1_1_finite_line_segment.md)

the closest point to x on the [FiniteLineSegment](Classes/structmodel_1_1_finite_line_segment.md)


miminime distance to the line: u=argMin{ (P0+u*(P1-P0)-x)^2 } (P0+u*(P1-P0)-x)*(P1-P0)=0 u=(x-P0)*(P1-P0)/(P1-P0)^2


### function snapToInfiniteLine

```cpp
VectorDim snapToInfiniteLine(
    const VectorDim & x
) const
```


xpoint to be snapped to the [FiniteLineSegment](Classes/structmodel_1_1_finite_line_segment.md)

the closest point to x on the [FiniteLineSegment](Classes/structmodel_1_1_finite_line_segment.md)


miminime distance to the line: u=argMin{ (P0+u*(P1-P0)-x)^2 } (P0+u*(P1-P0)-x)*(P1-P0)=0 u=(x-P0)*(P1-P0)/(P1-P0)^2


### function distanceTo

```cpp
SegmentSegmentDistance< dim > distanceTo(
    const FiniteLineSegment< dim > & other,
    const double & degeneracyValue =0.0
) const
```


### function distanceTo

```cpp
double distanceTo(
    const VectorDim & x
) const
```


### function contains

```cpp
bool contains(
    const VectorDim & x
) const
```


### function length

```cpp
double length() const
```


### function hasZeroLength

```cpp
bool hasZeroLength() const
```


### function center

```cpp
VectorDim center() const
```


## Public Attributes Documentation

### variable P0

```cpp
VectorDim P0;
```


### variable P1

```cpp
VectorDim P1;
```


-------------------------------

Updated on 2026-07-23 at 17:38:50 +0000