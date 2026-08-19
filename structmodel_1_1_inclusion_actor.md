---

![Diagram](images/structmodel_1_1_inclusion_actor__inherit__graph.jpg)
title: model::InclusionActor

---

# model::InclusionActor






`#include <InclusionActor.h>`

Inherits from QWidget

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< float, [dim](structmodel_1_1_inclusion_actor#variable-dim), 1 > | **[VectorDim](structmodel_1_1_inclusion_actor#typedef-vectordim)**  |
| typedef Eigen::Matrix< float, [dim](structmodel_1_1_inclusion_actor#variable-dim), [dim](structmodel_1_1_inclusion_actor#variable-dim), 1 > | **[MatrixDim](structmodel_1_1_inclusion_actor#typedef-matrixdim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[InclusionActor](structmodel_1_1_inclusion_actor#function-inclusionactor)**(vtkGenericOpenGLRenderWindow * const renWin, vtkRenderer * const renderer, const [DefectiveCrystal](classmodel_1_1_defective_crystal)< 3 > & configFields_in) |
| void | **[updateConfiguration](structmodel_1_1_inclusion_actor#function-updateconfiguration)**() |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dim](structmodel_1_1_inclusion_actor#variable-dim)**  |
| const [DefectiveCrystal](classmodel_1_1_defective_crystal)< 3 > & | **[defectiveCrystal](structmodel_1_1_inclusion_actor#variable-defectivecrystal)**  |
| const std::shared_ptr< [InclusionMicrostructure](structmodel_1_1_inclusion_microstructure)< 3 > > | **[inclusions](structmodel_1_1_inclusion_actor#variable-inclusions)**  |

## Public Types Documentation

### typedef VectorDim

```cpp
typedef Eigen::Matrix<float,dim,1> model::InclusionActor::VectorDim;
```


### typedef MatrixDim

```cpp
typedef Eigen::Matrix<float,dim,dim,1> model::InclusionActor::MatrixDim;
```


## Public Functions Documentation

### function InclusionActor

```cpp
InclusionActor(
    vtkGenericOpenGLRenderWindow * const renWin,
    vtkRenderer * const renderer,
    const DefectiveCrystal< 3 > & configFields_in
)
```


### function updateConfiguration

```cpp
void updateConfiguration()
```


## Public Attributes Documentation

### variable dim

```cpp
static constexpr int dim =3;
```


### variable defectiveCrystal

```cpp
const DefectiveCrystal< 3 > & defectiveCrystal;
```


### variable inclusions

```cpp
const std::shared_ptr< InclusionMicrostructure< 3 > > inclusions;
```


-------------------------------

Updated on 2026-08-19 at 15:33:36 +0000
