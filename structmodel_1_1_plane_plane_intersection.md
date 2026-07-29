---

![Diagram](images/structmodel_1_1_plane_plane_intersection__coll__graph.jpg)
title: model::PlanePlaneIntersection

---

# model::PlanePlaneIntersection



 [More...](#detailed-description)


`#include <PlanePlaneIntersection.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| enum| **[IntersectionType](structmodel_1_1_plane_plane_intersection#enum-intersectiontype)** { PARALLEL, COINCIDENT, INCIDENT} |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDimD](structmodel_1_1_plane_plane_intersection#typedef-vectordimd)**  |
| typedef std::tuple< [IntersectionType](structmodel_1_1_plane_plane_intersection#enum-intersectiontype), [VectorDimD](structmodel_1_1_plane_plane_intersection#typedef-vectordimd), [VectorDimD](structmodel_1_1_plane_plane_intersection#typedef-vectordimd) > | **[SolutionType](structmodel_1_1_plane_plane_intersection#typedef-solutiontype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| bool | **[checkIntersection](structmodel_1_1_plane_plane_intersection#function-checkintersection)**(const [VectorDimD](structmodel_1_1_plane_plane_intersection#typedef-vectordimd) & C, const [VectorDimD](structmodel_1_1_plane_plane_intersection#typedef-vectordimd) & p1, const [VectorDimD](structmodel_1_1_plane_plane_intersection#typedef-vectordimd) & n1, const [VectorDimD](structmodel_1_1_plane_plane_intersection#typedef-vectordimd) & p2, const [VectorDimD](structmodel_1_1_plane_plane_intersection#typedef-vectordimd) & n2, const double & tol) |
| [SolutionType](structmodel_1_1_plane_plane_intersection#typedef-solutiontype) | **[findIntersection](structmodel_1_1_plane_plane_intersection#function-findintersection)**(const [VectorDimD](structmodel_1_1_plane_plane_intersection#typedef-vectordimd) & p1, const [VectorDimD](structmodel_1_1_plane_plane_intersection#typedef-vectordimd) & N1, const [VectorDimD](structmodel_1_1_plane_plane_intersection#typedef-vectordimd) & p2, const [VectorDimD](structmodel_1_1_plane_plane_intersection#typedef-vectordimd) & N2, const double & tol) |
| | **[PlanePlaneIntersection](structmodel_1_1_plane_plane_intersection#function-planeplaneintersection)**(const [VectorDimD](structmodel_1_1_plane_plane_intersection#typedef-vectordimd) & p1, const [VectorDimD](structmodel_1_1_plane_plane_intersection#typedef-vectordimd) & n1, const [VectorDimD](structmodel_1_1_plane_plane_intersection#typedef-vectordimd) & p2, const [VectorDimD](structmodel_1_1_plane_plane_intersection#typedef-vectordimd) & n2, const double & tolerance =FLT_EPSILON) |
| | **[PlanePlaneIntersection](structmodel_1_1_plane_plane_intersection#function-planeplaneintersection)**(const [Plane](structmodel_1_1_plane)< dim > & plane0, const [Plane](structmodel_1_1_plane)< dim > & plane1, const double & tolerance =FLT_EPSILON) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [SolutionType](structmodel_1_1_plane_plane_intersection#typedef-solutiontype) | **[sol](structmodel_1_1_plane_plane_intersection#variable-sol)**  |
| const [IntersectionType](structmodel_1_1_plane_plane_intersection#enum-intersectiontype) & | **[type](structmodel_1_1_plane_plane_intersection#variable-type)**  |
| const [VectorDimD](structmodel_1_1_plane_plane_intersection#typedef-vectordimd) & | **[P](structmodel_1_1_plane_plane_intersection#variable-p)**  |
| const [VectorDimD](structmodel_1_1_plane_plane_intersection#typedef-vectordimd) & | **[d](structmodel_1_1_plane_plane_intersection#variable-d)**  |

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

Updated on 2026-07-29 at 15:53:54 +0000
