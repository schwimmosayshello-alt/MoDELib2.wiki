---

![Diagram](images/structmodel_1_1_f_e_mnode_evaluation__inherit__graph.jpg)
title: model::FEMnodeEvaluation

---

# model::FEMnodeEvaluation



 [More...](#detailed-description)


`#include <FEMnodeEvaluation.h>`

Inherits from [model::FEMbaseEvaluation< ElementType, rows, cols >](structmodel_1_1_f_e_mbase_evaluation), Eigen::Matrix< double, rows, cols >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, ElementType::dim, 1 > | **[VectorDim](structmodel_1_1_f_e_mnode_evaluation#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[FEMnodeEvaluation](structmodel_1_1_f_e_mnode_evaluation#function-femnodeevaluation)**(const size_t & _pointID, const [VectorDim](structmodel_1_1_f_e_mbase_evaluation#typedef-vectordim) & _P) |
| const [FEMnodeEvaluation](structmodel_1_1_f_e_mnode_evaluation) & | **[operator=](structmodel_1_1_f_e_mnode_evaluation#function-operator=)**(const Eigen::Matrix< double, rows, cols > & val) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const size_t | **[pointID](structmodel_1_1_f_e_mnode_evaluation#variable-pointid)**  |

## Additional inherited members

**Public Functions inherited from [model::FEMbaseEvaluation< ElementType, rows, cols >](structmodel_1_1_f_e_mbase_evaluation)**

|                | Name           |
| -------------- | -------------- |
| | **[FEMbaseEvaluation](structmodel_1_1_f_e_mbase_evaluation#function-fembaseevaluation)**(const [VectorDim](structmodel_1_1_f_e_mbase_evaluation#typedef-vectordim) & _P) |

**Public Attributes inherited from [model::FEMbaseEvaluation< ElementType, rows, cols >](structmodel_1_1_f_e_mbase_evaluation)**

|                | Name           |
| -------------- | -------------- |
| const [VectorDim](structmodel_1_1_f_e_mbase_evaluation#typedef-vectordim) | **[P](structmodel_1_1_f_e_mbase_evaluation#variable-p)**  |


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

Updated on 2026-07-29 at 15:53:54 +0000
