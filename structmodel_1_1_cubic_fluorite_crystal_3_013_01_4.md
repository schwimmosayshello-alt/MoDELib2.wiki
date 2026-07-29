---

![Diagram](images/structmodel_1_1_cubic_fluorite_crystal_3_013_01_4__coll__graph.jpg)
title: model::CubicFluoriteCrystal< 3 >

---

# model::CubicFluoriteCrystal< 3 >






`#include <CubicFluoriteCrystal.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, [dim](structmodel_1_1_cubic_fluorite_crystal_3_013_01_4#variable-dim), 1 > | **[VectorDimD](structmodel_1_1_cubic_fluorite_crystal_3_013_01_4#typedef-vectordimd)**  |
| typedef Eigen::Matrix< long int, [dim](structmodel_1_1_cubic_fluorite_crystal_3_013_01_4#variable-dim), 1 > | **[VectorDimI](structmodel_1_1_cubic_fluorite_crystal_3_013_01_4#typedef-vectordimi)**  |
| typedef [LatticeVector](classmodel_1_1_lattice_vector)< [dim](structmodel_1_1_cubic_fluorite_crystal_3_013_01_4#variable-dim) > | **[LatticeVectorType](structmodel_1_1_cubic_fluorite_crystal_3_013_01_4#typedef-latticevectortype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< [SingleCrystalBase](structmodel_1_1_single_crystal_base)< [dim](structmodel_1_1_cubic_fluorite_crystal_3_013_01_4#variable-dim) > >::[LatticeType](structmodel_1_1_cubic_fluorite_crystal_3_013_01_4#typedef-latticetype) | **[LatticeType](structmodel_1_1_cubic_fluorite_crystal_3_013_01_4#typedef-latticetype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< [SingleCrystalBase](structmodel_1_1_single_crystal_base)< [dim](structmodel_1_1_cubic_fluorite_crystal_3_013_01_4#variable-dim) > >::[MatrixDim](structmodel_1_1_cubic_fluorite_crystal_3_013_01_4#typedef-matrixdim) | **[MatrixDim](structmodel_1_1_cubic_fluorite_crystal_3_013_01_4#typedef-matrixdim)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< [SingleCrystalBase](structmodel_1_1_single_crystal_base)< [dim](structmodel_1_1_cubic_fluorite_crystal_3_013_01_4#variable-dim) > >::[PlaneNormalContainerType](structmodel_1_1_cubic_fluorite_crystal_3_013_01_4#typedef-planenormalcontainertype) | **[PlaneNormalContainerType](structmodel_1_1_cubic_fluorite_crystal_3_013_01_4#typedef-planenormalcontainertype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< [SingleCrystalBase](structmodel_1_1_single_crystal_base)< [dim](structmodel_1_1_cubic_fluorite_crystal_3_013_01_4#variable-dim) > >::[SlipSystemContainerType](structmodel_1_1_cubic_fluorite_crystal_3_013_01_4#typedef-slipsystemcontainertype) | **[SlipSystemContainerType](structmodel_1_1_cubic_fluorite_crystal_3_013_01_4#typedef-slipsystemcontainertype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< [SingleCrystalBase](structmodel_1_1_single_crystal_base)< [dim](structmodel_1_1_cubic_fluorite_crystal_3_013_01_4#variable-dim) > >::[SecondPhaseContainerType](structmodel_1_1_cubic_fluorite_crystal_3_013_01_4#typedef-secondphasecontainertype) | **[SecondPhaseContainerType](structmodel_1_1_cubic_fluorite_crystal_3_013_01_4#typedef-secondphasecontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| Eigen::Matrix< double, [dim](structmodel_1_1_cubic_fluorite_crystal_3_013_01_4#variable-dim), [dim](structmodel_1_1_cubic_fluorite_crystal_3_013_01_4#variable-dim) > | **[getLatticeBasis](structmodel_1_1_cubic_fluorite_crystal_3_013_01_4#function-getlatticebasis)**() |
| [PlaneNormalContainerType](structmodel_1_1_cubic_fluorite_crystal_3_013_01_4#typedef-planenormalcontainertype) | **[planeNormals](structmodel_1_1_cubic_fluorite_crystal_3_013_01_4#function-planenormals)**(const [PolycrystallineMaterialBase](structmodel_1_1_polycrystalline_material_base) & material, const [LatticeType](structmodel_1_1_cubic_fluorite_crystal_3_013_01_4#typedef-latticetype) & lat) |
| [SlipSystemContainerType](structmodel_1_1_cubic_fluorite_crystal_3_013_01_4#typedef-slipsystemcontainertype) | **[slipSystems](structmodel_1_1_cubic_fluorite_crystal_3_013_01_4#function-slipsystems)**(const [PolycrystallineMaterialBase](structmodel_1_1_polycrystalline_material_base) & material, const [LatticeType](structmodel_1_1_cubic_fluorite_crystal_3_013_01_4#typedef-latticetype) & lat, const [PlaneNormalContainerType](structmodel_1_1_cubic_fluorite_crystal_3_013_01_4#typedef-planenormalcontainertype) & plN) |
| [SecondPhaseContainerType](structmodel_1_1_cubic_fluorite_crystal_3_013_01_4#typedef-secondphasecontainertype) | **[secondPhases](structmodel_1_1_cubic_fluorite_crystal_3_013_01_4#function-secondphases)**(const [PolycrystallineMaterialBase](structmodel_1_1_polycrystalline_material_base) & material, const [LatticeType](structmodel_1_1_cubic_fluorite_crystal_3_013_01_4#typedef-latticetype) & lat, const [PlaneNormalContainerType](structmodel_1_1_cubic_fluorite_crystal_3_013_01_4#typedef-planenormalcontainertype) & plN) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dim](structmodel_1_1_cubic_fluorite_crystal_3_013_01_4#variable-dim)**  |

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

Updated on 2026-07-29 at 15:53:54 +0000
