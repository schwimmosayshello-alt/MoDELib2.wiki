---
title: model::LineSegmentIntersection

---

# model::LineSegmentIntersection



 [More...](#detailed-description)


`#include <LineSegmentIntersection.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| enum| **[IntersectionType](Classes/classmodel_1_1_line_segment_intersection.md#enum-intersectiontype)** { PARALLEL, COINCIDENT, INCIDENT, SKEW, OUTSIDE} |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDimD](Classes/classmodel_1_1_line_segment_intersection.md#typedef-vectordimd)**  |
| typedef std::tuple< [IntersectionType](Classes/classmodel_1_1_line_segment_intersection.md#enum-intersectiontype), [VectorDimD](Classes/classmodel_1_1_line_segment_intersection.md#typedef-vectordimd), [VectorDimD](Classes/classmodel_1_1_line_segment_intersection.md#typedef-vectordimd), double, double > | **[SolutionType](Classes/classmodel_1_1_line_segment_intersection.md#typedef-solutiontype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[LineSegmentIntersection](Classes/classmodel_1_1_line_segment_intersection.md#function-linesegmentintersection)**(const [VectorDimD](Classes/classmodel_1_1_line_segment_intersection.md#typedef-vectordimd) & A0, const [VectorDimD](Classes/classmodel_1_1_line_segment_intersection.md#typedef-vectordimd) & D0, const [VectorDimD](Classes/classmodel_1_1_line_segment_intersection.md#typedef-vectordimd) & P0, const [VectorDimD](Classes/classmodel_1_1_line_segment_intersection.md#typedef-vectordimd) & P1) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [IntersectionType](Classes/classmodel_1_1_line_segment_intersection.md#enum-intersectiontype) & | **[type](Classes/classmodel_1_1_line_segment_intersection.md#variable-type)**  |
| const [VectorDimD](Classes/classmodel_1_1_line_segment_intersection.md#typedef-vectordimd) & | **[x0](Classes/classmodel_1_1_line_segment_intersection.md#variable-x0)**  |
| const [VectorDimD](Classes/classmodel_1_1_line_segment_intersection.md#typedef-vectordimd) & | **[x1](Classes/classmodel_1_1_line_segment_intersection.md#variable-x1)**  |
| const double & | **[u0](Classes/classmodel_1_1_line_segment_intersection.md#variable-u0)**  |
| const double & | **[u1](Classes/classmodel_1_1_line_segment_intersection.md#variable-u1)**  |

## Detailed Description

```cpp
template <int dim>
class model::LineSegmentIntersection;
```

## Public Types Documentation

### enum IntersectionType

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| PARALLEL | |   |
| COINCIDENT | |   |
| INCIDENT | |   |
| SKEW | |   |
| OUTSIDE | |   |




### typedef VectorDimD

```cpp
typedef Eigen::Matrix<double,dim,1> model::LineSegmentIntersection< dim >::VectorDimD;
```


### typedef SolutionType

```cpp
typedef std::tuple<IntersectionType,VectorDimD,VectorDimD,double,double> model::LineSegmentIntersection< dim >::SolutionType;
```


## Public Functions Documentation

### function LineSegmentIntersection

```cpp
LineSegmentIntersection(
    const VectorDimD & A0,
    const VectorDimD & D0,
    const VectorDimD & P0,
    const VectorDimD & P1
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

Updated on 2026-07-23 at 17:57:58 +0000