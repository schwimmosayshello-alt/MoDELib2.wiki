---

![Diagram](images/classmodel_1_1_line_segment_intersection__coll__graph.jpg)
title: model::LineSegmentIntersection

---

# model::LineSegmentIntersection



 [More...](#detailed-description)


`#include <LineSegmentIntersection.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| enum| **[IntersectionType](classmodel_1_1_line_segment_intersection#enum-intersectiontype)** { PARALLEL, COINCIDENT, INCIDENT, SKEW, OUTSIDE} |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDimD](classmodel_1_1_line_segment_intersection#typedef-vectordimd)**  |
| typedef std::tuple< [IntersectionType](classmodel_1_1_line_segment_intersection#enum-intersectiontype), [VectorDimD](classmodel_1_1_line_segment_intersection#typedef-vectordimd), [VectorDimD](classmodel_1_1_line_segment_intersection#typedef-vectordimd), double, double > | **[SolutionType](classmodel_1_1_line_segment_intersection#typedef-solutiontype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[LineSegmentIntersection](classmodel_1_1_line_segment_intersection#function-linesegmentintersection)**(const [VectorDimD](classmodel_1_1_line_segment_intersection#typedef-vectordimd) & A0, const [VectorDimD](classmodel_1_1_line_segment_intersection#typedef-vectordimd) & D0, const [VectorDimD](classmodel_1_1_line_segment_intersection#typedef-vectordimd) & P0, const [VectorDimD](classmodel_1_1_line_segment_intersection#typedef-vectordimd) & P1) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [IntersectionType](classmodel_1_1_line_segment_intersection#enum-intersectiontype) & | **[type](classmodel_1_1_line_segment_intersection#variable-type)**  |
| const [VectorDimD](classmodel_1_1_line_segment_intersection#typedef-vectordimd) & | **[x0](classmodel_1_1_line_segment_intersection#variable-x0)**  |
| const [VectorDimD](classmodel_1_1_line_segment_intersection#typedef-vectordimd) & | **[x1](classmodel_1_1_line_segment_intersection#variable-x1)**  |
| const double & | **[u0](classmodel_1_1_line_segment_intersection#variable-u0)**  |
| const double & | **[u1](classmodel_1_1_line_segment_intersection#variable-u1)**  |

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

Updated on 2026-07-29 at 15:48:48 +0000
