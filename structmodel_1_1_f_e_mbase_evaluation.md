---

![Diagram](images/structmodel_1_1_f_e_mbase_evaluation__inherit__graph.jpg)
title: model::FEMbaseEvaluation

---

# model::FEMbaseEvaluation



 [More...](#detailed-description)


`#include <FEMbaseEvaluation.h>`

Inherits from Eigen::Matrix< double, rows, cols >

Inherited by [model::FEMdomainEvaluation< ElementType, rows, cols >](structmodel_1_1_f_e_mdomain_evaluation), [model::FEMfaceEvaluation< ElementType, rows, cols >](structmodel_1_1_f_e_mface_evaluation), [model::FEMnodeEvaluation< ElementType, rows, cols >](structmodel_1_1_f_e_mnode_evaluation)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, ElementType::dim, 1 > | **[VectorDim](structmodel_1_1_f_e_mbase_evaluation#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[FEMbaseEvaluation](structmodel_1_1_f_e_mbase_evaluation#function-fembaseevaluation)**(const [VectorDim](structmodel_1_1_f_e_mbase_evaluation#typedef-vectordim) & _P) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [VectorDim](structmodel_1_1_f_e_mbase_evaluation#typedef-vectordim) | **[P](structmodel_1_1_f_e_mbase_evaluation#variable-p)**  |

## Detailed Description

```cpp
template <typename ElementType ,
int rows,
int cols>
struct model::FEMbaseEvaluation;
```

## Public Types Documentation

### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,ElementType::dim,1> model::FEMbaseEvaluation< ElementType, rows, cols >::VectorDim;
```


## Public Functions Documentation

### function FEMbaseEvaluation

```cpp
inline FEMbaseEvaluation(
    const VectorDim & _P
)
```


## Public Attributes Documentation

### variable P

```cpp
const VectorDim P;
```


-------------------------------

Updated on 2026-08-28 at 15:30:37 +0000
