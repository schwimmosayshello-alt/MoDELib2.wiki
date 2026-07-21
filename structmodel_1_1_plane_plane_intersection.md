---
title: model::PlanePlaneIntersection

---

# model::PlanePlaneIntersection



 [More...](#detailed-description)


`#include <PlanePlaneIntersection.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| enum| **[IntersectionType](Classes/structmodel_1_1_plane_plane_intersection.md#enum-intersectiontype)** { PARALLEL, COINCIDENT, INCIDENT} |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDimD](Classes/structmodel_1_1_plane_plane_intersection.md#typedef-vectordimd)**  |
| typedef std::tuple< [IntersectionType](Classes/structmodel_1_1_plane_plane_intersection.md#enum-intersectiontype), [VectorDimD](Classes/structmodel_1_1_plane_plane_intersection.md#typedef-vectordimd), [VectorDimD](Classes/structmodel_1_1_plane_plane_intersection.md#typedef-vectordimd) > | **[SolutionType](Classes/structmodel_1_1_plane_plane_intersection.md#typedef-solutiontype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| bool | **[checkIntersection](Classes/structmodel_1_1_plane_plane_intersection.md#function-checkintersection)**(const [VectorDimD](Classes/structmodel_1_1_plane_plane_intersection.md#typedef-vectordimd) & C, const [VectorDimD](Classes/structmodel_1_1_plane_plane_intersection.md#typedef-vectordimd) & p1, const [VectorDimD](Classes/structmodel_1_1_plane_plane_intersection.md#typedef-vectordimd) & n1, const [VectorDimD](Classes/structmodel_1_1_plane_plane_intersection.md#typedef-vectordimd) & p2, const [VectorDimD](Classes/structmodel_1_1_plane_plane_intersection.md#typedef-vectordimd) & n2, const double & tol) |
| [SolutionType](Classes/structmodel_1_1_plane_plane_intersection.md#typedef-solutiontype) | **[findIntersection](Classes/structmodel_1_1_plane_plane_intersection.md#function-findintersection)**(const [VectorDimD](Classes/structmodel_1_1_plane_plane_intersection.md#typedef-vectordimd) & p1, const [VectorDimD](Classes/structmodel_1_1_plane_plane_intersection.md#typedef-vectordimd) & N1, const [VectorDimD](Classes/structmodel_1_1_plane_plane_intersection.md#typedef-vectordimd) & p2, const [VectorDimD](Classes/structmodel_1_1_plane_plane_intersection.md#typedef-vectordimd) & N2, const double & tol) |
| | **[PlanePlaneIntersection](Classes/structmodel_1_1_plane_plane_intersection.md#function-planeplaneintersection)**(const [VectorDimD](Classes/structmodel_1_1_plane_plane_intersection.md#typedef-vectordimd) & p1, const [VectorDimD](Classes/structmodel_1_1_plane_plane_intersection.md#typedef-vectordimd) & n1, const [VectorDimD](Classes/structmodel_1_1_plane_plane_intersection.md#typedef-vectordimd) & p2, const [VectorDimD](Classes/structmodel_1_1_plane_plane_intersection.md#typedef-vectordimd) & n2, const double & tolerance =FLT_EPSILON) |
| | **[PlanePlaneIntersection](Classes/structmodel_1_1_plane_plane_intersection.md#function-planeplaneintersection)**(const [Plane](Classes/structmodel_1_1_plane.md)< dim > & plane0, const [Plane](Classes/structmodel_1_1_plane.md)< dim > & plane1, const double & tolerance =FLT_EPSILON) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [SolutionType](Classes/structmodel_1_1_plane_plane_intersection.md#typedef-solutiontype) | **[sol](Classes/structmodel_1_1_plane_plane_intersection.md#variable-sol)**  |
| const [IntersectionType](Classes/structmodel_1_1_plane_plane_intersection.md#enum-intersectiontype) & | **[type](Classes/structmodel_1_1_plane_plane_intersection.md#variable-type)**  |
| const [VectorDimD](Classes/structmodel_1_1_plane_plane_intersection.md#typedef-vectordimd) & | **[P](Classes/structmodel_1_1_plane_plane_intersection.md#variable-p)**  |
| const [VectorDimD](Classes/structmodel_1_1_plane_plane_intersection.md#typedef-vectordimd) & | **[d](Classes/structmodel_1_1_plane_plane_intersection.md#variable-d)**  |

## Detailed Description

```cpp
template <int dim>
struct model::PlanePlaneIntersection;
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
typedef Eigen::Matrix<double,dim,1> model::PlanePlaneIntersection< dim >::VectorDimD;
```


### typedef SolutionType

```cpp
typedef std::tuple<IntersectionType,VectorDimD,VectorDimD> model::PlanePlaneIntersection< dim >::SolutionType;
```


## Public Functions Documentation

### function checkIntersection

```cpp
static bool checkIntersection(
    const VectorDimD & C,
    const VectorDimD & p1,
    const VectorDimD & n1,
    const VectorDimD & p2,
    const VectorDimD & n2,
    const double & tol
)
```


### function findIntersection

```cpp
static SolutionType findIntersection(
    const VectorDimD & p1,
    const VectorDimD & N1,
    const VectorDimD & p2,
    const VectorDimD & N2,
    const double & tol
)
```


### function PlanePlaneIntersection

```cpp
PlanePlaneIntersection(
    const VectorDimD & p1,
    const VectorDimD & n1,
    const VectorDimD & p2,
    const VectorDimD & n2,
    const double & tolerance =FLT_EPSILON
)
```


### function PlanePlaneIntersection

```cpp
PlanePlaneIntersection(
    const Plane< dim > & plane0,
    const Plane< dim > & plane1,
    const double & tolerance =FLT_EPSILON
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

Updated on 2026-07-21 at 19:11:21 +0000