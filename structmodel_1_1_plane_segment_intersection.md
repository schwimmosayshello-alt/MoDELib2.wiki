---

![Diagram](images/structmodel_1_1_plane_segment_intersection__coll__graph.jpg)
title: model::PlaneSegmentIntersection

---

# model::PlaneSegmentIntersection



 [More...](#detailed-description)


`#include <PlaneSegmentIntersection.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| enum| **[IntersectionType](structmodel_1_1_plane_segment_intersection#enum-intersectiontype)** { PARALLEL, COINCIDENT, INCIDENT, OFFSET} |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDimD](structmodel_1_1_plane_segment_intersection#typedef-vectordimd)**  |
| typedef std::tuple< [IntersectionType](structmodel_1_1_plane_segment_intersection#enum-intersectiontype), [VectorDimD](structmodel_1_1_plane_segment_intersection#typedef-vectordimd), [VectorDimD](structmodel_1_1_plane_segment_intersection#typedef-vectordimd) > | **[SolutionType](structmodel_1_1_plane_segment_intersection#typedef-solutiontype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [SolutionType](structmodel_1_1_plane_segment_intersection#typedef-solutiontype) | **[findIntersection](structmodel_1_1_plane_segment_intersection#function-findintersection)**(const [VectorDimD](structmodel_1_1_plane_segment_intersection#typedef-vectordimd) & P0, const [VectorDimD](structmodel_1_1_plane_segment_intersection#typedef-vectordimd) & Normal, const [VectorDimD](structmodel_1_1_plane_segment_intersection#typedef-vectordimd) & v0, const [VectorDimD](structmodel_1_1_plane_segment_intersection#typedef-vectordimd) & v1) |
| | **[PlaneSegmentIntersection](structmodel_1_1_plane_segment_intersection#function-planesegmentintersection)**(const [VectorDimD](structmodel_1_1_plane_segment_intersection#typedef-vectordimd) & P0, const [VectorDimD](structmodel_1_1_plane_segment_intersection#typedef-vectordimd) & N, const [VectorDimD](structmodel_1_1_plane_segment_intersection#typedef-vectordimd) & v0, const [VectorDimD](structmodel_1_1_plane_segment_intersection#typedef-vectordimd) & v1) |
| | **[PlaneSegmentIntersection](structmodel_1_1_plane_segment_intersection#function-planesegmentintersection)**(const [Plane](structmodel_1_1_plane)< dim > & plane, const [FiniteLineSegment](structmodel_1_1_finite_line_segment)< dim > & seg) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [SolutionType](structmodel_1_1_plane_segment_intersection#typedef-solutiontype) | **[sol](structmodel_1_1_plane_segment_intersection#variable-sol)**  |
| const [IntersectionType](structmodel_1_1_plane_segment_intersection#enum-intersectiontype) & | **[type](structmodel_1_1_plane_segment_intersection#variable-type)**  |
| const [VectorDimD](structmodel_1_1_plane_segment_intersection#typedef-vectordimd) | **[x0](structmodel_1_1_plane_segment_intersection#variable-x0)**  |
| const [VectorDimD](structmodel_1_1_plane_segment_intersection#typedef-vectordimd) | **[x1](structmodel_1_1_plane_segment_intersection#variable-x1)**  |

## Detailed Description

```cpp
template <int dim>
struct model::PlaneSegmentIntersection;
```

## Public Types Documentation

### enum IntersectionType

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| PARALLEL | |   |
| COINCIDENT | |   |
| INCIDENT | |   |
| OFFSET | |   |




### typedef VectorDimD

```cpp
typedef Eigen::Matrix<double,dim,1> model::PlaneSegmentIntersection< dim >::VectorDimD;
```


### typedef SolutionType

```cpp
typedef std::tuple<IntersectionType,VectorDimD,VectorDimD> model::PlaneSegmentIntersection< dim >::SolutionType;
```


## Public Functions Documentation

### function findIntersection

```cpp
static SolutionType findIntersection(
    const VectorDimD & P0,
    const VectorDimD & Normal,
    const VectorDimD & v0,
    const VectorDimD & v1
)
```


### function PlaneSegmentIntersection

```cpp
PlaneSegmentIntersection(
    const VectorDimD & P0,
    const VectorDimD & N,
    const VectorDimD & v0,
    const VectorDimD & v1
)
```


### function PlaneSegmentIntersection

```cpp
PlaneSegmentIntersection(
    const Plane< dim > & plane,
    const FiniteLineSegment< dim > & seg
)
```


## Public Attributes Documentation

### variable sol

```cpp
const SolutionType sol;
```


### variable type

```cpp
const IntersectionType & type;
```


### variable x0

```cpp
const VectorDimD x0;
```


### variable x1

```cpp
const VectorDimD x1;
```


-------------------------------

Updated on 2026-07-29 at 15:53:54 +0000
