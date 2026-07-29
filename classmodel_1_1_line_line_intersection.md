---

![Diagram](images/classmodel_1_1_line_line_intersection__coll__graph.jpg)
title: model::LineLineIntersection

---

# model::LineLineIntersection



 [More...](#detailed-description)


`#include <LineLineIntersection.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| enum| **[IntersectionType](classmodel_1_1_line_line_intersection#enum-intersectiontype)** { PARALLEL, COINCIDENT, INCIDENT, SKEW} |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDimD](classmodel_1_1_line_line_intersection#typedef-vectordimd)**  |
| typedef std::tuple< [IntersectionType](classmodel_1_1_line_line_intersection#enum-intersectiontype), [VectorDimD](classmodel_1_1_line_line_intersection#typedef-vectordimd), [VectorDimD](classmodel_1_1_line_line_intersection#typedef-vectordimd), double, double > | **[SolutionType](classmodel_1_1_line_line_intersection#typedef-solutiontype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[LineLineIntersection](classmodel_1_1_line_line_intersection#function-linelineintersection)**(const [VectorDimD](classmodel_1_1_line_line_intersection#typedef-vectordimd) & A0, const [VectorDimD](classmodel_1_1_line_line_intersection#typedef-vectordimd) & D0, const [VectorDimD](classmodel_1_1_line_line_intersection#typedef-vectordimd) & A1, const [VectorDimD](classmodel_1_1_line_line_intersection#typedef-vectordimd) & D1) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [IntersectionType](classmodel_1_1_line_line_intersection#enum-intersectiontype) & | **[type](classmodel_1_1_line_line_intersection#variable-type)**  |
| const [VectorDimD](classmodel_1_1_line_line_intersection#typedef-vectordimd) & | **[x0](classmodel_1_1_line_line_intersection#variable-x0)**  |
| const [VectorDimD](classmodel_1_1_line_line_intersection#typedef-vectordimd) & | **[x1](classmodel_1_1_line_line_intersection#variable-x1)**  |
| const double & | **[u0](classmodel_1_1_line_line_intersection#variable-u0)**  |
| const double & | **[u1](classmodel_1_1_line_line_intersection#variable-u1)**  |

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

Updated on 2026-07-29 at 15:38:56 +0000
