---
title: model::CubicFluoriteCrystal< 3 >

---

# model::CubicFluoriteCrystal< 3 >






`#include <CubicFluoriteCrystal.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, [dim](Classes/structmodel_1_1_cubic_fluorite_crystal_3_013_01_4.md#variable-dim), 1 > | **[VectorDimD](Classes/structmodel_1_1_cubic_fluorite_crystal_3_013_01_4.md#typedef-vectordimd)**  |
| typedef Eigen::Matrix< long int, [dim](Classes/structmodel_1_1_cubic_fluorite_crystal_3_013_01_4.md#variable-dim), 1 > | **[VectorDimI](Classes/structmodel_1_1_cubic_fluorite_crystal_3_013_01_4.md#typedef-vectordimi)**  |
| typedef [LatticeVector](Classes/classmodel_1_1_lattice_vector.md)< [dim](Classes/structmodel_1_1_cubic_fluorite_crystal_3_013_01_4.md#variable-dim) > | **[LatticeVectorType](Classes/structmodel_1_1_cubic_fluorite_crystal_3_013_01_4.md#typedef-latticevectortype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< [SingleCrystalBase](Classes/structmodel_1_1_single_crystal_base.md)< [dim](Classes/structmodel_1_1_cubic_fluorite_crystal_3_013_01_4.md#variable-dim) > >::[LatticeType](Classes/structmodel_1_1_cubic_fluorite_crystal_3_013_01_4.md#typedef-latticetype) | **[LatticeType](Classes/structmodel_1_1_cubic_fluorite_crystal_3_013_01_4.md#typedef-latticetype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< [SingleCrystalBase](Classes/structmodel_1_1_single_crystal_base.md)< [dim](Classes/structmodel_1_1_cubic_fluorite_crystal_3_013_01_4.md#variable-dim) > >::[MatrixDim](Classes/structmodel_1_1_cubic_fluorite_crystal_3_013_01_4.md#typedef-matrixdim) | **[MatrixDim](Classes/structmodel_1_1_cubic_fluorite_crystal_3_013_01_4.md#typedef-matrixdim)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< [SingleCrystalBase](Classes/structmodel_1_1_single_crystal_base.md)< [dim](Classes/structmodel_1_1_cubic_fluorite_crystal_3_013_01_4.md#variable-dim) > >::[PlaneNormalContainerType](Classes/structmodel_1_1_cubic_fluorite_crystal_3_013_01_4.md#typedef-planenormalcontainertype) | **[PlaneNormalContainerType](Classes/structmodel_1_1_cubic_fluorite_crystal_3_013_01_4.md#typedef-planenormalcontainertype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< [SingleCrystalBase](Classes/structmodel_1_1_single_crystal_base.md)< [dim](Classes/structmodel_1_1_cubic_fluorite_crystal_3_013_01_4.md#variable-dim) > >::[SlipSystemContainerType](Classes/structmodel_1_1_cubic_fluorite_crystal_3_013_01_4.md#typedef-slipsystemcontainertype) | **[SlipSystemContainerType](Classes/structmodel_1_1_cubic_fluorite_crystal_3_013_01_4.md#typedef-slipsystemcontainertype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< [SingleCrystalBase](Classes/structmodel_1_1_single_crystal_base.md)< [dim](Classes/structmodel_1_1_cubic_fluorite_crystal_3_013_01_4.md#variable-dim) > >::[SecondPhaseContainerType](Classes/structmodel_1_1_cubic_fluorite_crystal_3_013_01_4.md#typedef-secondphasecontainertype) | **[SecondPhaseContainerType](Classes/structmodel_1_1_cubic_fluorite_crystal_3_013_01_4.md#typedef-secondphasecontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| Eigen::Matrix< double, [dim](Classes/structmodel_1_1_cubic_fluorite_crystal_3_013_01_4.md#variable-dim), [dim](Classes/structmodel_1_1_cubic_fluorite_crystal_3_013_01_4.md#variable-dim) > | **[getLatticeBasis](Classes/structmodel_1_1_cubic_fluorite_crystal_3_013_01_4.md#function-getlatticebasis)**() |
| [PlaneNormalContainerType](Classes/structmodel_1_1_cubic_fluorite_crystal_3_013_01_4.md#typedef-planenormalcontainertype) | **[planeNormals](Classes/structmodel_1_1_cubic_fluorite_crystal_3_013_01_4.md#function-planenormals)**(const [PolycrystallineMaterialBase](Classes/structmodel_1_1_polycrystalline_material_base.md) & material, const [LatticeType](Classes/structmodel_1_1_cubic_fluorite_crystal_3_013_01_4.md#typedef-latticetype) & lat) |
| [SlipSystemContainerType](Classes/structmodel_1_1_cubic_fluorite_crystal_3_013_01_4.md#typedef-slipsystemcontainertype) | **[slipSystems](Classes/structmodel_1_1_cubic_fluorite_crystal_3_013_01_4.md#function-slipsystems)**(const [PolycrystallineMaterialBase](Classes/structmodel_1_1_polycrystalline_material_base.md) & material, const [LatticeType](Classes/structmodel_1_1_cubic_fluorite_crystal_3_013_01_4.md#typedef-latticetype) & lat, const [PlaneNormalContainerType](Classes/structmodel_1_1_cubic_fluorite_crystal_3_013_01_4.md#typedef-planenormalcontainertype) & plN) |
| [SecondPhaseContainerType](Classes/structmodel_1_1_cubic_fluorite_crystal_3_013_01_4.md#typedef-secondphasecontainertype) | **[secondPhases](Classes/structmodel_1_1_cubic_fluorite_crystal_3_013_01_4.md#function-secondphases)**(const [PolycrystallineMaterialBase](Classes/structmodel_1_1_polycrystalline_material_base.md) & material, const [LatticeType](Classes/structmodel_1_1_cubic_fluorite_crystal_3_013_01_4.md#typedef-latticetype) & lat, const [PlaneNormalContainerType](Classes/structmodel_1_1_cubic_fluorite_crystal_3_013_01_4.md#typedef-planenormalcontainertype) & plN) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dim](Classes/structmodel_1_1_cubic_fluorite_crystal_3_013_01_4.md#variable-dim)**  |

## Public Types Documentation

### typedef VectorDimD

```cpp
typedef Eigen::Matrix<double,dim,1> model::CubicFluoriteCrystal< 3 >::VectorDimD;
```


### typedef VectorDimI

```cpp
typedef Eigen::Matrix<long int,dim,1> model::CubicFluoriteCrystal< 3 >::VectorDimI;
```


### typedef LatticeVectorType

```cpp
typedef LatticeVector<dim> model::CubicFluoriteCrystal< 3 >::LatticeVectorType;
```


### typedef LatticeType

```cpp
typedef TypeTraits<SingleCrystalBase<dim> >::LatticeType model::CubicFluoriteCrystal< 3 >::LatticeType;
```


### typedef MatrixDim

```cpp
typedef TypeTraits<SingleCrystalBase<dim> >::MatrixDim model::CubicFluoriteCrystal< 3 >::MatrixDim;
```


### typedef PlaneNormalContainerType

```cpp
typedef TypeTraits<SingleCrystalBase<dim> >::PlaneNormalContainerType model::CubicFluoriteCrystal< 3 >::PlaneNormalContainerType;
```


### typedef SlipSystemContainerType

```cpp
typedef TypeTraits<SingleCrystalBase<dim> >::SlipSystemContainerType model::CubicFluoriteCrystal< 3 >::SlipSystemContainerType;
```


### typedef SecondPhaseContainerType

```cpp
typedef TypeTraits<SingleCrystalBase<dim> >::SecondPhaseContainerType model::CubicFluoriteCrystal< 3 >::SecondPhaseContainerType;
```


## Public Functions Documentation

### function getLatticeBasis

```cpp
static Eigen::Matrix< double, dim, dim > getLatticeBasis()
```


The matrix of lattice vectors (cartesian cooridinates in columns), in units of the crystallographic Burgers vector.


### function planeNormals

```cpp
static PlaneNormalContainerType planeNormals(
    const PolycrystallineMaterialBase & material,
    const LatticeType & lat
)
```


a std::vector of ReciprocalLatticeDirection(s) corresponding the slip plane normals of the FCC lattice


### function slipSystems

```cpp
static SlipSystemContainerType slipSystems(
    const PolycrystallineMaterialBase & material,
    const LatticeType & lat,
    const PlaneNormalContainerType & plN
)
```


a std::vector of ReciprocalLatticeDirection(s) corresponding the slip systems of the Hexagonal lattice


### function secondPhases

```cpp
static SecondPhaseContainerType secondPhases(
    const PolycrystallineMaterialBase & material,
    const LatticeType & lat,
    const PlaneNormalContainerType & plN
)
```


## Public Attributes Documentation

### variable dim

```cpp
static constexpr int dim =3;
```


-------------------------------

Updated on 2026-07-23 at 17:38:51 +0000