---

![Diagram](images/classmodel_1_1_crack_system__coll__graph.jpg)
title: model::CrackSystem

---

# model::CrackSystem



 [More...](#detailed-description)


`#include <CrackSystem.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| VectorDim | **[displacement](classmodel_1_1_crack_system#function-displacement)**(const VectorDim & ) const |
| template <typename ElementType \> <br>void | **[displacement](classmodel_1_1_crack_system#function-displacement)**([std::vector](infinite_displacement_8m#function-vector)< [FEMnodeEvaluation](structmodel_1_1_f_e_mnode_evaluation)< ElementType, dim, 1 >> & ) const |
| MatrixDim | **[stress](classmodel_1_1_crack_system#function-stress)**(const VectorDim & ) const |
| MatrixDim | **[plasticDistortion](classmodel_1_1_crack_system#function-plasticdistortion)**() const |
| MatrixDim | **[plasticDistortionRate](classmodel_1_1_crack_system#function-plasticdistortionrate)**() const |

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

The displacement field in the [DefectiveCrystal](classmodel_1_1_defective_crystal) at P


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

The stress field in the [DefectiveCrystal](classmodel_1_1_defective_crystal) at P Note:


### function plasticDistortion

```cpp
inline MatrixDim plasticDistortion() const
```


Pposition vector 

The stress field in the [DefectiveCrystal](classmodel_1_1_defective_crystal) at P Note:


### function plasticDistortionRate

```cpp
inline MatrixDim plasticDistortionRate() const
```


Pposition vector 

The stress field in the [DefectiveCrystal](classmodel_1_1_defective_crystal) at P Note:


-------------------------------

Updated on 2026-07-29 at 15:48:48 +0000
