---
title: model::SingleCrystalSelector

---

# model::SingleCrystalSelector



 [More...](#detailed-description)


`#include <SingleCrystalBase.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< [SingleCrystalBase](Classes/structmodel_1_1_single_crystal_base.md)< dim > >::[MatrixDim](Classes/structmodel_1_1_single_crystal_selector.md#typedef-matrixdim) | **[MatrixDim](Classes/structmodel_1_1_single_crystal_selector.md#typedef-matrixdim)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< [SingleCrystalBase](Classes/structmodel_1_1_single_crystal_base.md)< dim > >::[LatticeType](Classes/structmodel_1_1_single_crystal_selector.md#typedef-latticetype) | **[LatticeType](Classes/structmodel_1_1_single_crystal_selector.md#typedef-latticetype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< [SingleCrystalBase](Classes/structmodel_1_1_single_crystal_base.md)< dim > >::[PlaneNormalContainerType](Classes/structmodel_1_1_single_crystal_selector.md#typedef-planenormalcontainertype) | **[PlaneNormalContainerType](Classes/structmodel_1_1_single_crystal_selector.md#typedef-planenormalcontainertype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< [SingleCrystalBase](Classes/structmodel_1_1_single_crystal_base.md)< dim > >::[SlipSystemContainerType](Classes/structmodel_1_1_single_crystal_selector.md#typedef-slipsystemcontainertype) | **[SlipSystemContainerType](Classes/structmodel_1_1_single_crystal_selector.md#typedef-slipsystemcontainertype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< [SingleCrystalBase](Classes/structmodel_1_1_single_crystal_base.md)< dim > >::[SecondPhaseContainerType](Classes/structmodel_1_1_single_crystal_selector.md#typedef-secondphasecontainertype) | **[SecondPhaseContainerType](Classes/structmodel_1_1_single_crystal_selector.md#typedef-secondphasecontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [MatrixDim](Classes/structmodel_1_1_single_crystal_selector.md#typedef-matrixdim) | **[latticeBasis](Classes/structmodel_1_1_single_crystal_selector.md#function-latticebasis)**(const [PolycrystallineMaterialBase](Classes/structmodel_1_1_polycrystalline_material_base.md) & material) |
| [PlaneNormalContainerType](Classes/structmodel_1_1_single_crystal_selector.md#typedef-planenormalcontainertype) | **[planeNormals](Classes/structmodel_1_1_single_crystal_selector.md#function-planenormals)**(const [PolycrystallineMaterialBase](Classes/structmodel_1_1_polycrystalline_material_base.md) & material, const [LatticeType](Classes/structmodel_1_1_single_crystal_selector.md#typedef-latticetype) & lat) |
| [SlipSystemContainerType](Classes/structmodel_1_1_single_crystal_selector.md#typedef-slipsystemcontainertype) | **[slipSystems](Classes/structmodel_1_1_single_crystal_selector.md#function-slipsystems)**(const [PolycrystallineMaterialBase](Classes/structmodel_1_1_polycrystalline_material_base.md) & material, const [LatticeType](Classes/structmodel_1_1_single_crystal_selector.md#typedef-latticetype) & lat, const [PlaneNormalContainerType](Classes/structmodel_1_1_single_crystal_selector.md#typedef-planenormalcontainertype) & pnc) |
| [SecondPhaseContainerType](Classes/structmodel_1_1_single_crystal_selector.md#typedef-secondphasecontainertype) | **[secondPhases](Classes/structmodel_1_1_single_crystal_selector.md#function-secondphases)**(const [PolycrystallineMaterialBase](Classes/structmodel_1_1_polycrystalline_material_base.md) & material, const [LatticeType](Classes/structmodel_1_1_single_crystal_selector.md#typedef-latticetype) & lat, const [PlaneNormalContainerType](Classes/structmodel_1_1_single_crystal_selector.md#typedef-planenormalcontainertype) & pnc) |

## Detailed Description

```cpp
template <int dim>
struct model::SingleCrystalSelector;
```

## Public Types Documentation

### typedef MatrixDim

```cpp
typedef TypeTraits<SingleCrystalBase<dim> >::MatrixDim model::SingleCrystalSelector< dim >::MatrixDim;
```


### typedef LatticeType

```cpp
typedef TypeTraits<SingleCrystalBase<dim> >::LatticeType model::SingleCrystalSelector< dim >::LatticeType;
```


### typedef PlaneNormalContainerType

```cpp
typedef TypeTraits<SingleCrystalBase<dim> >::PlaneNormalContainerType model::SingleCrystalSelector< dim >::PlaneNormalContainerType;
```


### typedef SlipSystemContainerType

```cpp
typedef TypeTraits<SingleCrystalBase<dim> >::SlipSystemContainerType model::SingleCrystalSelector< dim >::SlipSystemContainerType;
```


### typedef SecondPhaseContainerType

```cpp
typedef TypeTraits<SingleCrystalBase<dim> >::SecondPhaseContainerType model::SingleCrystalSelector< dim >::SecondPhaseContainerType;
```


## Public Functions Documentation

### function latticeBasis

```cpp
static MatrixDim latticeBasis(
    const PolycrystallineMaterialBase & material
)
```


### function planeNormals

```cpp
static PlaneNormalContainerType planeNormals(
    const PolycrystallineMaterialBase & material,
    const LatticeType & lat
)
```


### function slipSystems

```cpp
static SlipSystemContainerType slipSystems(
    const PolycrystallineMaterialBase & material,
    const LatticeType & lat,
    const PlaneNormalContainerType & pnc
)
```


### function secondPhases

```cpp
static SecondPhaseContainerType secondPhases(
    const PolycrystallineMaterialBase & material,
    const LatticeType & lat,
    const PlaneNormalContainerType & pnc
)
```


-------------------------------

Updated on 2026-07-19 at 19:11:58 +0000