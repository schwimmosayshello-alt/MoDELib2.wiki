---

![Diagram](images/structmodel_1_1_f_e_mface_evaluation__inherit__graph.jpg)
title: model::FEMfaceEvaluation

---

# model::FEMfaceEvaluation



 [More...](#detailed-description)


`#include <FEMfaceEvaluation.h>`

Inherits from [model::FEMbaseEvaluation< ElementType, rows, cols >](structmodel_1_1_f_e_mbase_evaluation), Eigen::Matrix< double, rows, cols >

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[FEMfaceEvaluation](structmodel_1_1_f_e_mface_evaluation#function-femfaceevaluation)**(const ElementType & _ele, const Eigen::Matrix< double, [dim](structmodel_1_1_f_e_mface_evaluation#variable-dim)+1, 1 > & _domainBary, const int & _boundaryFace, const double & _weight) |
| const [FEMfaceEvaluation](structmodel_1_1_f_e_mface_evaluation) & | **[operator=](structmodel_1_1_f_e_mface_evaluation#function-operator=)**(const Eigen::Matrix< double, rows, cols > & val) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[dim](structmodel_1_1_f_e_mface_evaluation#variable-dim)**  |
| const ElementType & | **[ele](structmodel_1_1_f_e_mface_evaluation#variable-ele)**  |
| const Eigen::Matrix< double, [dim](structmodel_1_1_f_e_mface_evaluation#variable-dim)+1, 1 > | **[domainBary](structmodel_1_1_f_e_mface_evaluation#variable-domainbary)**  |
| const int | **[boundaryFace](structmodel_1_1_f_e_mface_evaluation#variable-boundaryface)**  |
| const double & | **[weight](structmodel_1_1_f_e_mface_evaluation#variable-weight)**  |

## Additional inherited members

**Public Types inherited from [model::FEMbaseEvaluation< ElementType, rows, cols >](structmodel_1_1_f_e_mbase_evaluation)**

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, ElementType::dim, 1 > | **[VectorDim](structmodel_1_1_f_e_mbase_evaluation#typedef-vectordim)**  |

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

Updated on 2026-08-12 at 16:23:40 +0000
