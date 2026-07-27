---
title: model::AxisRotation

---

# model::AxisRotation






`#include <AxisRotation.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, 3, 1 > | **[VectorDim](Classes/structmodel_1_1_axis_rotation.md#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[AxisRotation](Classes/structmodel_1_1_axis_rotation.md#function-axisrotation)**(const [VectorDim](Classes/structmodel_1_1_axis_rotation.md#typedef-vectordim) & P_in, const [VectorDim](Classes/structmodel_1_1_axis_rotation.md#typedef-vectordim) & axis, const double & theta) |
| template <typename NodeType ,int dofPerNode\> <br>Eigen::Matrix< double, dofPerNode, 1 > & | **[operator()](Classes/structmodel_1_1_axis_rotation.md#function-operator())**(const NodeType & node, Eigen::Matrix< double, dofPerNode, 1 > & val) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [VectorDim](Classes/structmodel_1_1_axis_rotation.md#typedef-vectordim) | **[P](Classes/structmodel_1_1_axis_rotation.md#variable-p)**  |
| const Eigen::AngleAxisd | **[R](Classes/structmodel_1_1_axis_rotation.md#variable-r)**  |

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

Updated on 2026-07-27 at 18:56:10 +0000