---

![Diagram](images/structmodel_1_1_dirichlet_condition__coll__graph.jpg)
title: model::DirichletCondition

---

# model::DirichletCondition






`#include <DirichletCondition.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DirichletCondition](structmodel_1_1_dirichlet_condition#function-dirichletcondition)**(const double & value_in) |
| template <typename NodeType ,int dofPerNode\> <br>Eigen::Matrix< double, dofPerNode, 1 > & | **[operator()](structmodel_1_1_dirichlet_condition#function-operator())**(const NodeType & , Eigen::Matrix< double, dofPerNode, 1 > & val) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const double | **[value](structmodel_1_1_dirichlet_condition#variable-value)**  |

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

Updated on 2026-07-29 at 15:47:13 +0000
