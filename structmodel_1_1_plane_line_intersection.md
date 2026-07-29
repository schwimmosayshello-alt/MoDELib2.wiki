---

![Diagram](images/structmodel_1_1_plane_line_intersection__coll__graph.jpg)
title: model::PlaneLineIntersection

---

# model::PlaneLineIntersection



 [More...](#detailed-description)


`#include <PlaneLineIntersection.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| enum| **[IntersectionType](structmodel_1_1_plane_line_intersection#enum-intersectiontype)** { PARALLEL, COINCIDENT, INCIDENT} |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDimD](structmodel_1_1_plane_line_intersection#typedef-vectordimd)**  |
| typedef std::tuple< [IntersectionType](structmodel_1_1_plane_line_intersection#enum-intersectiontype), [VectorDimD](structmodel_1_1_plane_line_intersection#typedef-vectordimd), [VectorDimD](structmodel_1_1_plane_line_intersection#typedef-vectordimd) > | **[SolutionType](structmodel_1_1_plane_line_intersection#typedef-solutiontype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [SolutionType](structmodel_1_1_plane_line_intersection#typedef-solutiontype) | **[findIntersection](structmodel_1_1_plane_line_intersection#function-findintersection)**(const [VectorDimD](structmodel_1_1_plane_line_intersection#typedef-vectordimd) & pP, const [VectorDimD](structmodel_1_1_plane_line_intersection#typedef-vectordimd) & N, const [VectorDimD](structmodel_1_1_plane_line_intersection#typedef-vectordimd) & pL, const [VectorDimD](structmodel_1_1_plane_line_intersection#typedef-vectordimd) & D) |
| | **[PlaneLineIntersection](structmodel_1_1_plane_line_intersection#function-planelineintersection)**(const [VectorDimD](structmodel_1_1_plane_line_intersection#typedef-vectordimd) & pP, const [VectorDimD](structmodel_1_1_plane_line_intersection#typedef-vectordimd) & N, const [VectorDimD](structmodel_1_1_plane_line_intersection#typedef-vectordimd) & pL, const [VectorDimD](structmodel_1_1_plane_line_intersection#typedef-vectordimd) & D) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [SolutionType](structmodel_1_1_plane_line_intersection#typedef-solutiontype) | **[sol](structmodel_1_1_plane_line_intersection#variable-sol)**  |
| const [IntersectionType](structmodel_1_1_plane_line_intersection#enum-intersectiontype) & | **[type](structmodel_1_1_plane_line_intersection#variable-type)**  |
| const [VectorDimD](structmodel_1_1_plane_line_intersection#typedef-vectordimd) & | **[P](structmodel_1_1_plane_line_intersection#variable-p)**  |
| const [VectorDimD](structmodel_1_1_plane_line_intersection#typedef-vectordimd) & | **[d](structmodel_1_1_plane_line_intersection#variable-d)**  |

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

Updated on 2026-07-29 at 15:38:56 +0000
