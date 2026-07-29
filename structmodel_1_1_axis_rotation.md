---

![Diagram](images/structmodel_1_1_axis_rotation__coll__graph.jpg)
title: model::AxisRotation

---

# model::AxisRotation






`#include <AxisRotation.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, 3, 1 > | **[VectorDim](structmodel_1_1_axis_rotation#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[AxisRotation](structmodel_1_1_axis_rotation#function-axisrotation)**(const [VectorDim](structmodel_1_1_axis_rotation#typedef-vectordim) & P_in, const [VectorDim](structmodel_1_1_axis_rotation#typedef-vectordim) & axis, const double & theta) |
| template <typename NodeType ,int dofPerNode\> <br>Eigen::Matrix< double, dofPerNode, 1 > & | **[operator()](structmodel_1_1_axis_rotation#function-operator())**(const NodeType & node, Eigen::Matrix< double, dofPerNode, 1 > & val) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [VectorDim](structmodel_1_1_axis_rotation#typedef-vectordim) | **[P](structmodel_1_1_axis_rotation#variable-p)**  |
| const Eigen::AngleAxisd | **[R](structmodel_1_1_axis_rotation#variable-r)**  |

## Public Types Documentation

### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,3,1> model::AxisRotation::VectorDim;
```


## Public Functions Documentation

### function AxisRotation

```cpp
inline AxisRotation(
    const VectorDim & P_in,
    const VectorDim & axis,
    const double & theta
)
```


### function operator()

```cpp
template <typename NodeType ,
int dofPerNode>
inline Eigen::Matrix< double, dofPerNode, 1 > & operator()(
    const NodeType & node,
    Eigen::Matrix< double, dofPerNode, 1 > & val
) const
```


## Public Attributes Documentation

### variable P

```cpp
const VectorDim P;
```


### variable R

```cpp
const Eigen::AngleAxisd R;
```


-------------------------------

Updated on 2026-07-29 at 15:56:19 +0000
