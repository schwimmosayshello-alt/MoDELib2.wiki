---
title: model::Line

---

# model::Line



 [More...](#detailed-description)


`#include <Line.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](Classes/structmodel_1_1_line.md#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Line](Classes/structmodel_1_1_line.md#function-line)**(const [VectorDim](Classes/structmodel_1_1_line.md#typedef-vectordim) & P_in, const [VectorDim](Classes/structmodel_1_1_line.md#typedef-vectordim) & d_in) |
| bool | **[contains](Classes/structmodel_1_1_line.md#function-contains)**(const [VectorDim](Classes/structmodel_1_1_line.md#typedef-vectordim) & P0, const double & tol =std::numeric_limits< float >::[epsilon](Files/triangle_8cpp.md#variable-epsilon)()) const |
| [VectorDim](Classes/structmodel_1_1_line.md#typedef-vectordim) | **[snap](Classes/structmodel_1_1_line.md#function-snap)**(const [VectorDim](Classes/structmodel_1_1_line.md#typedef-vectordim) & P0) const |
| double | **[distanceToPoint](Classes/structmodel_1_1_line.md#function-distancetopoint)**(const [VectorDim](Classes/structmodel_1_1_line.md#typedef-vectordim) & P0) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [VectorDim](Classes/structmodel_1_1_line.md#typedef-vectordim) | **[P](Classes/structmodel_1_1_line.md#variable-p)**  |
| const [VectorDim](Classes/structmodel_1_1_line.md#typedef-vectordim) | **[d](Classes/structmodel_1_1_line.md#variable-d)**  |

## Detailed Description

```cpp
template <int dim>
struct model::Line;
```

## Public Types Documentation

### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,dim,1> model::Line< dim >::VectorDim;
```


## Public Functions Documentation

### function Line

```cpp
Line(
    const VectorDim & P_in,
    const VectorDim & d_in
)
```


### function contains

```cpp
bool contains(
    const VectorDim & P0,
    const double & tol =std::numeric_limits< float >::epsilon()
) const
```


### function snap

```cpp
VectorDim snap(
    const VectorDim & P0
) const
```


### function distanceToPoint

```cpp
double distanceToPoint(
    const VectorDim & P0
) const
```


## Public Attributes Documentation

### variable P

```cpp
const VectorDim P;
```


### variable d

```cpp
const VectorDim d;
```


-------------------------------

Updated on 2026-07-27 at 18:56:10 +0000