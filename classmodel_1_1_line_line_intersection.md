---
title: model::LineLineIntersection

---

# model::LineLineIntersection



 [More...](#detailed-description)


`#include <LineLineIntersection.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| enum| **[IntersectionType](Classes/classmodel_1_1_line_line_intersection.md#enum-intersectiontype)** { PARALLEL, COINCIDENT, INCIDENT, SKEW} |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDimD](Classes/classmodel_1_1_line_line_intersection.md#typedef-vectordimd)**  |
| typedef std::tuple< [IntersectionType](Classes/classmodel_1_1_line_line_intersection.md#enum-intersectiontype), [VectorDimD](Classes/classmodel_1_1_line_line_intersection.md#typedef-vectordimd), [VectorDimD](Classes/classmodel_1_1_line_line_intersection.md#typedef-vectordimd), double, double > | **[SolutionType](Classes/classmodel_1_1_line_line_intersection.md#typedef-solutiontype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[LineLineIntersection](Classes/classmodel_1_1_line_line_intersection.md#function-linelineintersection)**(const [VectorDimD](Classes/classmodel_1_1_line_line_intersection.md#typedef-vectordimd) & A0, const [VectorDimD](Classes/classmodel_1_1_line_line_intersection.md#typedef-vectordimd) & D0, const [VectorDimD](Classes/classmodel_1_1_line_line_intersection.md#typedef-vectordimd) & A1, const [VectorDimD](Classes/classmodel_1_1_line_line_intersection.md#typedef-vectordimd) & D1) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [IntersectionType](Classes/classmodel_1_1_line_line_intersection.md#enum-intersectiontype) & | **[type](Classes/classmodel_1_1_line_line_intersection.md#variable-type)**  |
| const [VectorDimD](Classes/classmodel_1_1_line_line_intersection.md#typedef-vectordimd) & | **[x0](Classes/classmodel_1_1_line_line_intersection.md#variable-x0)**  |
| const [VectorDimD](Classes/classmodel_1_1_line_line_intersection.md#typedef-vectordimd) & | **[x1](Classes/classmodel_1_1_line_line_intersection.md#variable-x1)**  |
| const double & | **[u0](Classes/classmodel_1_1_line_line_intersection.md#variable-u0)**  |
| const double & | **[u1](Classes/classmodel_1_1_line_line_intersection.md#variable-u1)**  |

## Detailed Description

```cpp
template <int dim>
class model::LineLineIntersection;
```

## Public Types Documentation

### enum IntersectionType

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| PARALLEL | |   |
| COINCIDENT | |   |
| INCIDENT | |   |
| SKEW | |   |




### typedef VectorDimD

```cpp
typedef Eigen::Matrix<double,dim,1> model::LineLineIntersection< dim >::VectorDimD;
```


### typedef SolutionType

```cpp
typedef std::tuple<IntersectionType,VectorDimD,VectorDimD,double,double> model::LineLineIntersection< dim >::SolutionType;
```


## Public Functions Documentation

### function LineLineIntersection

```cpp
LineLineIntersection(
    const VectorDimD & A0,
    const VectorDimD & D0,
    const VectorDimD & A1,
    const VectorDimD & D1
)
```


## Public Attributes Documentation

### variable type

```cpp
const IntersectionType & type;
```


### variable x0

```cpp
const VectorDimD & x0;
```


### variable x1

```cpp
const VectorDimD & x1;
```


### variable u0

```cpp
const double & u0;
```


### variable u1

```cpp
const double & u1;
```


-------------------------------

Updated on 2026-07-23 at 17:38:50 +0000