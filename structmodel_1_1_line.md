---

![Diagram](images/structmodel_1_1_line__coll__graph.jpg)
title: model::Line

---

# model::Line



 [More...](#detailed-description)


`#include <Line.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](structmodel_1_1_line#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Line](structmodel_1_1_line#function-line)**(const [VectorDim](structmodel_1_1_line#typedef-vectordim) & P_in, const [VectorDim](structmodel_1_1_line#typedef-vectordim) & d_in) |
| bool | **[contains](structmodel_1_1_line#function-contains)**(const [VectorDim](structmodel_1_1_line#typedef-vectordim) & P0, const double & tol =std::numeric_limits< float >::[epsilon](triangle_8cpp#variable-epsilon)()) const |
| [VectorDim](structmodel_1_1_line#typedef-vectordim) | **[snap](structmodel_1_1_line#function-snap)**(const [VectorDim](structmodel_1_1_line#typedef-vectordim) & P0) const |
| double | **[distanceToPoint](structmodel_1_1_line#function-distancetopoint)**(const [VectorDim](structmodel_1_1_line#typedef-vectordim) & P0) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [VectorDim](structmodel_1_1_line#typedef-vectordim) | **[P](structmodel_1_1_line#variable-p)**  |
| const [VectorDim](structmodel_1_1_line#typedef-vectordim) | **[d](structmodel_1_1_line#variable-d)**  |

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

Updated on 2026-07-29 at 15:47:13 +0000
