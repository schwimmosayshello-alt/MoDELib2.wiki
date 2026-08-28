---

![Diagram](images/structmodel_1_1_finite_line_segment__inherit__graph.jpg)
title: model::FiniteLineSegment

---

# model::FiniteLineSegment



 [More...](#detailed-description)


`#include <FiniteLineSegment.h>`

Inherited by [model::MeshBoundarySegment< dim >](classmodel_1_1_mesh_boundary_segment), [model::MeshLine< dim >](structmodel_1_1_mesh_line)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](structmodel_1_1_finite_line_segment#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[FiniteLineSegment](structmodel_1_1_finite_line_segment#function-finitelinesegment)**(const [VectorDim](structmodel_1_1_finite_line_segment#typedef-vectordim) & p0, const [VectorDim](structmodel_1_1_finite_line_segment#typedef-vectordim) & p1) |
| [VectorDim](structmodel_1_1_finite_line_segment#typedef-vectordim) | **[snap](structmodel_1_1_finite_line_segment#function-snap)**(const [VectorDim](structmodel_1_1_finite_line_segment#typedef-vectordim) & x) const |
| [VectorDim](structmodel_1_1_finite_line_segment#typedef-vectordim) | **[snapToInfiniteLine](structmodel_1_1_finite_line_segment#function-snaptoinfiniteline)**(const [VectorDim](structmodel_1_1_finite_line_segment#typedef-vectordim) & x) const |
| [SegmentSegmentDistance](structmodel_1_1_segment_segment_distance)< dim > | **[distanceTo](structmodel_1_1_finite_line_segment#function-distanceto)**(const [FiniteLineSegment](structmodel_1_1_finite_line_segment)< dim > & other, const double & degeneracyValue =0.0) const |
| double | **[distanceTo](structmodel_1_1_finite_line_segment#function-distanceto)**(const [VectorDim](structmodel_1_1_finite_line_segment#typedef-vectordim) & x) const |
| bool | **[contains](structmodel_1_1_finite_line_segment#function-contains)**(const [VectorDim](structmodel_1_1_finite_line_segment#typedef-vectordim) & x) const |
| double | **[length](structmodel_1_1_finite_line_segment#function-length)**() const |
| bool | **[hasZeroLength](structmodel_1_1_finite_line_segment#function-haszerolength)**() const |
| [VectorDim](structmodel_1_1_finite_line_segment#typedef-vectordim) | **[center](structmodel_1_1_finite_line_segment#function-center)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [VectorDim](structmodel_1_1_finite_line_segment#typedef-vectordim) | **[P0](structmodel_1_1_finite_line_segment#variable-p0)**  |
| [VectorDim](structmodel_1_1_finite_line_segment#typedef-vectordim) | **[P1](structmodel_1_1_finite_line_segment#variable-p1)**  |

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


xpoint to be snapped to the [FiniteLineSegment](structmodel_1_1_finite_line_segment)

the closest point to x on the [FiniteLineSegment](structmodel_1_1_finite_line_segment)


miminime distance to the line: u=argMin{ (P0+u*(P1-P0)-x)^2 } (P0+u*(P1-P0)-x)*(P1-P0)=0 u=(x-P0)*(P1-P0)/(P1-P0)^2


### function snapToInfiniteLine

```cpp
VectorDim snapToInfiniteLine(
    const VectorDim & x
) const
```


xpoint to be snapped to the [FiniteLineSegment](structmodel_1_1_finite_line_segment)

the closest point to x on the [FiniteLineSegment](structmodel_1_1_finite_line_segment)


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

Updated on 2026-08-28 at 15:30:37 +0000
