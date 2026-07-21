---
title: model::FEMbaseEvaluation

---

# model::FEMbaseEvaluation



 [More...](#detailed-description)


`#include <FEMbaseEvaluation.h>`

Inherits from Eigen::Matrix< double, rows, cols >

Inherited by [model::FEMdomainEvaluation< ElementType, rows, cols >](Classes/structmodel_1_1_f_e_mdomain_evaluation.md), [model::FEMfaceEvaluation< ElementType, rows, cols >](Classes/structmodel_1_1_f_e_mface_evaluation.md), [model::FEMnodeEvaluation< ElementType, rows, cols >](Classes/structmodel_1_1_f_e_mnode_evaluation.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, ElementType::dim, 1 > | **[VectorDim](Classes/structmodel_1_1_f_e_mbase_evaluation.md#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[FEMbaseEvaluation](Classes/structmodel_1_1_f_e_mbase_evaluation.md#function-fembaseevaluation)**(const [VectorDim](Classes/structmodel_1_1_f_e_mbase_evaluation.md#typedef-vectordim) & _P) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [VectorDim](Classes/structmodel_1_1_f_e_mbase_evaluation.md#typedef-vectordim) | **[P](Classes/structmodel_1_1_f_e_mbase_evaluation.md#variable-p)**  |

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

Updated on 2026-07-21 at 19:11:21 +0000