---
title: model::PlaneSegmentIntersection

---

# model::PlaneSegmentIntersection



 [More...](#detailed-description)


`#include <PlaneSegmentIntersection.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| enum| **[IntersectionType](Classes/structmodel_1_1_plane_segment_intersection.md#enum-intersectiontype)** { PARALLEL, COINCIDENT, INCIDENT, OFFSET} |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDimD](Classes/structmodel_1_1_plane_segment_intersection.md#typedef-vectordimd)**  |
| typedef std::tuple< [IntersectionType](Classes/structmodel_1_1_plane_segment_intersection.md#enum-intersectiontype), [VectorDimD](Classes/structmodel_1_1_plane_segment_intersection.md#typedef-vectordimd), [VectorDimD](Classes/structmodel_1_1_plane_segment_intersection.md#typedef-vectordimd) > | **[SolutionType](Classes/structmodel_1_1_plane_segment_intersection.md#typedef-solutiontype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [SolutionType](Classes/structmodel_1_1_plane_segment_intersection.md#typedef-solutiontype) | **[findIntersection](Classes/structmodel_1_1_plane_segment_intersection.md#function-findintersection)**(const [VectorDimD](Classes/structmodel_1_1_plane_segment_intersection.md#typedef-vectordimd) & P0, const [VectorDimD](Classes/structmodel_1_1_plane_segment_intersection.md#typedef-vectordimd) & Normal, const [VectorDimD](Classes/structmodel_1_1_plane_segment_intersection.md#typedef-vectordimd) & v0, const [VectorDimD](Classes/structmodel_1_1_plane_segment_intersection.md#typedef-vectordimd) & v1) |
| | **[PlaneSegmentIntersection](Classes/structmodel_1_1_plane_segment_intersection.md#function-planesegmentintersection)**(const [VectorDimD](Classes/structmodel_1_1_plane_segment_intersection.md#typedef-vectordimd) & P0, const [VectorDimD](Classes/structmodel_1_1_plane_segment_intersection.md#typedef-vectordimd) & N, const [VectorDimD](Classes/structmodel_1_1_plane_segment_intersection.md#typedef-vectordimd) & v0, const [VectorDimD](Classes/structmodel_1_1_plane_segment_intersection.md#typedef-vectordimd) & v1) |
| | **[PlaneSegmentIntersection](Classes/structmodel_1_1_plane_segment_intersection.md#function-planesegmentintersection)**(const [Plane](Classes/structmodel_1_1_plane.md)< dim > & plane, const [FiniteLineSegment](Classes/structmodel_1_1_finite_line_segment.md)< dim > & seg) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [SolutionType](Classes/structmodel_1_1_plane_segment_intersection.md#typedef-solutiontype) | **[sol](Classes/structmodel_1_1_plane_segment_intersection.md#variable-sol)**  |
| const [IntersectionType](Classes/structmodel_1_1_plane_segment_intersection.md#enum-intersectiontype) & | **[type](Classes/structmodel_1_1_plane_segment_intersection.md#variable-type)**  |
| const [VectorDimD](Classes/structmodel_1_1_plane_segment_intersection.md#typedef-vectordimd) | **[x0](Classes/structmodel_1_1_plane_segment_intersection.md#variable-x0)**  |
| const [VectorDimD](Classes/structmodel_1_1_plane_segment_intersection.md#typedef-vectordimd) | **[x1](Classes/structmodel_1_1_plane_segment_intersection.md#variable-x1)**  |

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

Updated on 2026-07-21 at 18:38:10 +0000