---
title: model::FEMfaceEvaluation

---

# model::FEMfaceEvaluation



 [More...](#detailed-description)


`#include <FEMfaceEvaluation.h>`

Inherits from [model::FEMbaseEvaluation< ElementType, rows, cols >](Classes/structmodel_1_1_f_e_mbase_evaluation.md), Eigen::Matrix< double, rows, cols >

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[FEMfaceEvaluation](Classes/structmodel_1_1_f_e_mface_evaluation.md#function-femfaceevaluation)**(const ElementType & _ele, const Eigen::Matrix< double, [dim](Classes/structmodel_1_1_f_e_mface_evaluation.md#variable-dim)+1, 1 > & _domainBary, const int & _boundaryFace, const double & _weight) |
| const [FEMfaceEvaluation](Classes/structmodel_1_1_f_e_mface_evaluation.md) & | **[operator=](Classes/structmodel_1_1_f_e_mface_evaluation.md#function-operator=)**(const Eigen::Matrix< double, rows, cols > & val) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[dim](Classes/structmodel_1_1_f_e_mface_evaluation.md#variable-dim)**  |
| const ElementType & | **[ele](Classes/structmodel_1_1_f_e_mface_evaluation.md#variable-ele)**  |
| const Eigen::Matrix< double, [dim](Classes/structmodel_1_1_f_e_mface_evaluation.md#variable-dim)+1, 1 > | **[domainBary](Classes/structmodel_1_1_f_e_mface_evaluation.md#variable-domainbary)**  |
| const int | **[boundaryFace](Classes/structmodel_1_1_f_e_mface_evaluation.md#variable-boundaryface)**  |
| const double & | **[weight](Classes/structmodel_1_1_f_e_mface_evaluation.md#variable-weight)**  |

## Additional inherited members

**Public Types inherited from [model::FEMbaseEvaluation< ElementType, rows, cols >](Classes/structmodel_1_1_f_e_mbase_evaluation.md)**

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, ElementType::dim, 1 > | **[VectorDim](Classes/structmodel_1_1_f_e_mbase_evaluation.md#typedef-vectordim)**  |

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
struct model::FEMfaceEvaluation;
```

## Public Functions Documentation

### function FEMfaceEvaluation

```cpp
inline FEMfaceEvaluation(
    const ElementType & _ele,
    const Eigen::Matrix< double, dim+1, 1 > & _domainBary,
    const int & _boundaryFace,
    const double & _weight
)
```


### function operator=

```cpp
inline const FEMfaceEvaluation & operator=(
    const Eigen::Matrix< double, rows, cols > & val
)
```


## Public Attributes Documentation

### variable dim

```cpp
static constexpr static int dim =ElementType::dim;
```


### variable ele

```cpp
const ElementType & ele;
```


### variable domainBary

```cpp
const Eigen::Matrix< double, dim+1, 1 > domainBary;
```


### variable boundaryFace

```cpp
const int boundaryFace;
```


### variable weight

```cpp
const double & weight;
```


-------------------------------

Updated on 2026-07-21 at 19:07:54 +0000