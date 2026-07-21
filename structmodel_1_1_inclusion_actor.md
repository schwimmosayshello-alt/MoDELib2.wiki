---
title: model::InclusionActor

---

# model::InclusionActor






`#include <InclusionActor.h>`

Inherits from QWidget

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< float, [dim](Classes/structmodel_1_1_inclusion_actor.md#variable-dim), 1 > | **[VectorDim](Classes/structmodel_1_1_inclusion_actor.md#typedef-vectordim)**  |
| typedef Eigen::Matrix< float, [dim](Classes/structmodel_1_1_inclusion_actor.md#variable-dim), [dim](Classes/structmodel_1_1_inclusion_actor.md#variable-dim), 1 > | **[MatrixDim](Classes/structmodel_1_1_inclusion_actor.md#typedef-matrixdim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[InclusionActor](Classes/structmodel_1_1_inclusion_actor.md#function-inclusionactor)**(vtkGenericOpenGLRenderWindow * const renWin, vtkRenderer * const renderer, const [DefectiveCrystal](Classes/classmodel_1_1_defective_crystal.md)< 3 > & configFields_in) |
| void | **[updateConfiguration](Classes/structmodel_1_1_inclusion_actor.md#function-updateconfiguration)**() |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dim](Classes/structmodel_1_1_inclusion_actor.md#variable-dim)**  |
| const [DefectiveCrystal](Classes/classmodel_1_1_defective_crystal.md)< 3 > & | **[defectiveCrystal](Classes/structmodel_1_1_inclusion_actor.md#variable-defectivecrystal)**  |
| const std::shared_ptr< [InclusionMicrostructure](Classes/structmodel_1_1_inclusion_microstructure.md)< 3 > > | **[inclusions](Classes/structmodel_1_1_inclusion_actor.md#variable-inclusions)**  |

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

Updated on 2026-07-21 at 19:07:55 +0000