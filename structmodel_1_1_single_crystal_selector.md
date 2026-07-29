---

![Diagram](images/structmodel_1_1_single_crystal_selector__coll__graph.jpg)
title: model::SingleCrystalSelector

---

# model::SingleCrystalSelector



 [More...](#detailed-description)


`#include <SingleCrystalBase.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [TypeTraits](structmodel_1_1_type_traits)< [SingleCrystalBase](structmodel_1_1_single_crystal_base)< dim > >::[MatrixDim](structmodel_1_1_single_crystal_selector#typedef-matrixdim) | **[MatrixDim](structmodel_1_1_single_crystal_selector#typedef-matrixdim)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< [SingleCrystalBase](structmodel_1_1_single_crystal_base)< dim > >::[LatticeType](structmodel_1_1_single_crystal_selector#typedef-latticetype) | **[LatticeType](structmodel_1_1_single_crystal_selector#typedef-latticetype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< [SingleCrystalBase](structmodel_1_1_single_crystal_base)< dim > >::[PlaneNormalContainerType](structmodel_1_1_single_crystal_selector#typedef-planenormalcontainertype) | **[PlaneNormalContainerType](structmodel_1_1_single_crystal_selector#typedef-planenormalcontainertype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< [SingleCrystalBase](structmodel_1_1_single_crystal_base)< dim > >::[SlipSystemContainerType](structmodel_1_1_single_crystal_selector#typedef-slipsystemcontainertype) | **[SlipSystemContainerType](structmodel_1_1_single_crystal_selector#typedef-slipsystemcontainertype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< [SingleCrystalBase](structmodel_1_1_single_crystal_base)< dim > >::[SecondPhaseContainerType](structmodel_1_1_single_crystal_selector#typedef-secondphasecontainertype) | **[SecondPhaseContainerType](structmodel_1_1_single_crystal_selector#typedef-secondphasecontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [MatrixDim](structmodel_1_1_single_crystal_selector#typedef-matrixdim) | **[latticeBasis](structmodel_1_1_single_crystal_selector#function-latticebasis)**(const [PolycrystallineMaterialBase](structmodel_1_1_polycrystalline_material_base) & material) |
| [PlaneNormalContainerType](structmodel_1_1_single_crystal_selector#typedef-planenormalcontainertype) | **[planeNormals](structmodel_1_1_single_crystal_selector#function-planenormals)**(const [PolycrystallineMaterialBase](structmodel_1_1_polycrystalline_material_base) & material, const [LatticeType](structmodel_1_1_single_crystal_selector#typedef-latticetype) & lat) |
| [SlipSystemContainerType](structmodel_1_1_single_crystal_selector#typedef-slipsystemcontainertype) | **[slipSystems](structmodel_1_1_single_crystal_selector#function-slipsystems)**(const [PolycrystallineMaterialBase](structmodel_1_1_polycrystalline_material_base) & material, const [LatticeType](structmodel_1_1_single_crystal_selector#typedef-latticetype) & lat, const [PlaneNormalContainerType](structmodel_1_1_single_crystal_selector#typedef-planenormalcontainertype) & pnc) |
| [SecondPhaseContainerType](structmodel_1_1_single_crystal_selector#typedef-secondphasecontainertype) | **[secondPhases](structmodel_1_1_single_crystal_selector#function-secondphases)**(const [PolycrystallineMaterialBase](structmodel_1_1_polycrystalline_material_base) & material, const [LatticeType](structmodel_1_1_single_crystal_selector#typedef-latticetype) & lat, const [PlaneNormalContainerType](structmodel_1_1_single_crystal_selector#typedef-planenormalcontainertype) & pnc) |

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

Updated on 2026-07-29 at 15:38:56 +0000
