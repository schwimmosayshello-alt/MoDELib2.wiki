---
title: model::PlaneLineIntersection

---

# model::PlaneLineIntersection



 [More...](#detailed-description)


`#include <PlaneLineIntersection.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| enum| **[IntersectionType](Classes/structmodel_1_1_plane_line_intersection.md#enum-intersectiontype)** { PARALLEL, COINCIDENT, INCIDENT} |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDimD](Classes/structmodel_1_1_plane_line_intersection.md#typedef-vectordimd)**  |
| typedef std::tuple< [IntersectionType](Classes/structmodel_1_1_plane_line_intersection.md#enum-intersectiontype), [VectorDimD](Classes/structmodel_1_1_plane_line_intersection.md#typedef-vectordimd), [VectorDimD](Classes/structmodel_1_1_plane_line_intersection.md#typedef-vectordimd) > | **[SolutionType](Classes/structmodel_1_1_plane_line_intersection.md#typedef-solutiontype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [SolutionType](Classes/structmodel_1_1_plane_line_intersection.md#typedef-solutiontype) | **[findIntersection](Classes/structmodel_1_1_plane_line_intersection.md#function-findintersection)**(const [VectorDimD](Classes/structmodel_1_1_plane_line_intersection.md#typedef-vectordimd) & pP, const [VectorDimD](Classes/structmodel_1_1_plane_line_intersection.md#typedef-vectordimd) & N, const [VectorDimD](Classes/structmodel_1_1_plane_line_intersection.md#typedef-vectordimd) & pL, const [VectorDimD](Classes/structmodel_1_1_plane_line_intersection.md#typedef-vectordimd) & D) |
| | **[PlaneLineIntersection](Classes/structmodel_1_1_plane_line_intersection.md#function-planelineintersection)**(const [VectorDimD](Classes/structmodel_1_1_plane_line_intersection.md#typedef-vectordimd) & pP, const [VectorDimD](Classes/structmodel_1_1_plane_line_intersection.md#typedef-vectordimd) & N, const [VectorDimD](Classes/structmodel_1_1_plane_line_intersection.md#typedef-vectordimd) & pL, const [VectorDimD](Classes/structmodel_1_1_plane_line_intersection.md#typedef-vectordimd) & D) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [SolutionType](Classes/structmodel_1_1_plane_line_intersection.md#typedef-solutiontype) | **[sol](Classes/structmodel_1_1_plane_line_intersection.md#variable-sol)**  |
| const [IntersectionType](Classes/structmodel_1_1_plane_line_intersection.md#enum-intersectiontype) & | **[type](Classes/structmodel_1_1_plane_line_intersection.md#variable-type)**  |
| const [VectorDimD](Classes/structmodel_1_1_plane_line_intersection.md#typedef-vectordimd) & | **[P](Classes/structmodel_1_1_plane_line_intersection.md#variable-p)**  |
| const [VectorDimD](Classes/structmodel_1_1_plane_line_intersection.md#typedef-vectordimd) & | **[d](Classes/structmodel_1_1_plane_line_intersection.md#variable-d)**  |

## Detailed Description

```cpp
template <int dim>
struct model::PlaneLineIntersection;
```

## Public Types Documentation

### enum IntersectionType

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| PARALLEL | |   |
| COINCIDENT | |   |
| INCIDENT | |   |




### typedef VectorDimD

```cpp
typedef Eigen::Matrix<double,dim,1> model::PlaneLineIntersection< dim >::VectorDimD;
```


### typedef SolutionType

```cpp
typedef std::tuple<IntersectionType,VectorDimD,VectorDimD> model::PlaneLineIntersection< dim >::SolutionType;
```


## Public Functions Documentation

### function findIntersection

```cpp
static SolutionType findIntersection(
    const VectorDimD & pP,
    const VectorDimD & N,
    const VectorDimD & pL,
    const VectorDimD & D
)
```


### function PlaneLineIntersection

```cpp
PlaneLineIntersection(
    const VectorDimD & pP,
    const VectorDimD & N,
    const VectorDimD & pL,
    const VectorDimD & D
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


### variable P

```cpp
const VectorDimD & P;
```


### variable d

```cpp
const VectorDimD & d;
```


-------------------------------

Updated on 2026-07-19 at 19:11:57 +0000