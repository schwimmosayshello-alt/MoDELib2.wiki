---

![Diagram](images/classmodel_1_1_at_point__coll__graph.jpg)
title: model::AtPoint

---

# model::AtPoint






`#include <AtPoint.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename FiniteElementType \> <br>| **[AtPoint](classmodel_1_1_at_point#function-atpoint)**(const FiniteElementType & , const Eigen::VectorXd & P0_in) |
| template <typename NodeType \> <br>bool | **[operator()](classmodel_1_1_at_point#function-operator())**(const NodeType & node) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const Eigen::VectorXd | **[P0](classmodel_1_1_at_point#variable-p0)**  |

## Public Functions Documentation

### function AtPoint

```cpp
template <typename FiniteElementType >
inline AtPoint(
    const FiniteElementType & ,
    const Eigen::VectorXd & P0_in
)
```


### function operator()

```cpp
template <typename NodeType >
inline bool operator()(
    const NodeType & node
) const
```


## Public Attributes Documentation

### variable P0

```cpp
const Eigen::VectorXd P0;
```


-------------------------------

Updated on 2026-07-29 at 15:48:48 +0000
