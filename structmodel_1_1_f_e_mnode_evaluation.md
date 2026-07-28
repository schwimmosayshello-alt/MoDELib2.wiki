---
title: model::FEMnodeEvaluation

---

# model::FEMnodeEvaluation



 [More...](#detailed-description)


`#include <FEMnodeEvaluation.h>`

Inherits from [model::FEMbaseEvaluation< ElementType, rows, cols >](Classes/structmodel_1_1_f_e_mbase_evaluation.md), Eigen::Matrix< double, rows, cols >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, ElementType::dim, 1 > | **[VectorDim](Classes/structmodel_1_1_f_e_mnode_evaluation.md#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[FEMnodeEvaluation](Classes/structmodel_1_1_f_e_mnode_evaluation.md#function-femnodeevaluation)**(const size_t & _pointID, const [VectorDim](Classes/structmodel_1_1_f_e_mbase_evaluation.md#typedef-vectordim) & _P) |
| const [FEMnodeEvaluation](Classes/structmodel_1_1_f_e_mnode_evaluation.md) & | **[operator=](Classes/structmodel_1_1_f_e_mnode_evaluation.md#function-operator=)**(const Eigen::Matrix< double, rows, cols > & val) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const size_t | **[pointID](Classes/structmodel_1_1_f_e_mnode_evaluation.md#variable-pointid)**  |

## Additional inherited members

**Public Functions inherited from [model::FEMbaseEvaluation< ElementType, rows, cols >](Classes/structmodel_1_1_f_e_mbase_evaluation.md)**

|                | Name           |
| -------------- | -------------- |
| | **[FEMbaseEvaluation](Classes/structmodel_1_1_f_e_mbase_evaluation.md#function-fembaseevaluation)**(const [VectorDim](Classes/structmodel_1_1_f_e_mbase_evaluation.md#typedef-vectordim) & _P) |

**Public Attributes inherited from [model::FEMbaseEvaluation< ElementType, rows, cols >](Classes/structmodel_1_1_f_e_mbase_evaluation.md)**

|                | Name           |
| -------------- | -------------- |
| const [VectorDim](Classes/structmodel_1_1_f_e_mbase_evaluation.md#typedef-vectordim) | **[P](Classes/structmodel_1_1_f_e_mbase_evaluation.md#variable-p)**  |


## Detailed Description

```cpp
template <typename ElementType ,
int rows,
int cols>
struct model::FEMnodeEvaluation;
```

## Public Types Documentation

### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,ElementType::dim,1> model::FEMnodeEvaluation< ElementType, rows, cols >::VectorDim;
```


## Public Functions Documentation

### function FEMnodeEvaluation

```cpp
inline FEMnodeEvaluation(
    const size_t & _pointID,
    const VectorDim & _P
)
```


### function operator=

```cpp
inline const FEMnodeEvaluation & operator=(
    const Eigen::Matrix< double, rows, cols > & val
)
```


## Public Attributes Documentation

### variable pointID

```cpp
const size_t pointID;
```


-------------------------------

Updated on 2026-07-28 at 14:46:03 +0000