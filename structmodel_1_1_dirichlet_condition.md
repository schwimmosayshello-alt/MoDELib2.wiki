---
title: model::DirichletCondition

---

# model::DirichletCondition






`#include <DirichletCondition.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DirichletCondition](Classes/structmodel_1_1_dirichlet_condition.md#function-dirichletcondition)**(const double & value_in) |
| template <typename NodeType ,int dofPerNode\> <br>Eigen::Matrix< double, dofPerNode, 1 > & | **[operator()](Classes/structmodel_1_1_dirichlet_condition.md#function-operator())**(const NodeType & , Eigen::Matrix< double, dofPerNode, 1 > & val) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const double | **[value](Classes/structmodel_1_1_dirichlet_condition.md#variable-value)**  |

## Public Functions Documentation

### function DirichletCondition

```cpp
inline DirichletCondition(
    const double & value_in
)
```


### function operator()

```cpp
template <typename NodeType ,
int dofPerNode>
inline Eigen::Matrix< double, dofPerNode, 1 > & operator()(
    const NodeType & ,
    Eigen::Matrix< double, dofPerNode, 1 > & val
) const
```


## Public Attributes Documentation

### variable value

```cpp
const double value;
```


-------------------------------

Updated on 2026-07-23 at 17:38:50 +0000