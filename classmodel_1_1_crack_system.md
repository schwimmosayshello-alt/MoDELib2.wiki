---
title: model::CrackSystem

---

# model::CrackSystem



 [More...](#detailed-description)


`#include <CrackSystem.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| VectorDim | **[displacement](Classes/classmodel_1_1_crack_system.md#function-displacement)**(const VectorDim & ) const |
| template <typename ElementType \> <br>void | **[displacement](Classes/classmodel_1_1_crack_system.md#function-displacement)**([std::vector](Files/infinite_displacement_8m.md#function-vector)< [FEMnodeEvaluation](Classes/structmodel_1_1_f_e_mnode_evaluation.md)< ElementType, dim, 1 >> & ) const |
| MatrixDim | **[stress](Classes/classmodel_1_1_crack_system.md#function-stress)**(const VectorDim & ) const |
| MatrixDim | **[plasticDistortion](Classes/classmodel_1_1_crack_system.md#function-plasticdistortion)**() const |
| MatrixDim | **[plasticDistortionRate](Classes/classmodel_1_1_crack_system.md#function-plasticdistortionrate)**() const |

## Detailed Description

```cpp
template <int dim>
class model::CrackSystem;
```

## Public Functions Documentation

### function displacement

```cpp
inline VectorDim displacement(
    const VectorDim & 
) const
```


Pposition vector 

The displacement field in the [DefectiveCrystal](Classes/classmodel_1_1_defective_crystal.md) at P


### function displacement

```cpp
template <typename ElementType >
inline void displacement(
    std::vector< FEMnodeEvaluation< ElementType, dim, 1 >> & 
) const
```


### function stress

```cpp
inline MatrixDim stress(
    const VectorDim & 
) const
```


Pposition vector 

The stress field in the [DefectiveCrystal](Classes/classmodel_1_1_defective_crystal.md) at P Note:


### function plasticDistortion

```cpp
inline MatrixDim plasticDistortion() const
```


Pposition vector 

The stress field in the [DefectiveCrystal](Classes/classmodel_1_1_defective_crystal.md) at P Note:


### function plasticDistortionRate

```cpp
inline MatrixDim plasticDistortionRate() const
```


Pposition vector 

The stress field in the [DefectiveCrystal](Classes/classmodel_1_1_defective_crystal.md) at P Note:


-------------------------------

Updated on 2026-07-19 at 19:11:57 +0000