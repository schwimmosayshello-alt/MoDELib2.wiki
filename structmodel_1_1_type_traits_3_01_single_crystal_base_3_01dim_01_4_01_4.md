---
title: model::TypeTraits< SingleCrystalBase< dim > >

---

# model::TypeTraits< SingleCrystalBase< dim > >



 [More...](#detailed-description)


`#include <SingleCrystalTraits.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [Lattice](Classes/classmodel_1_1_lattice.md)< dim > | **[LatticeType](Classes/structmodel_1_1_type_traits_3_01_single_crystal_base_3_01dim_01_4_01_4.md#typedef-latticetype)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDim](Classes/structmodel_1_1_type_traits_3_01_single_crystal_base_3_01dim_01_4_01_4.md#typedef-matrixdim)**  |
| typedef std::map< size_t, std::shared_ptr< [GlidePlaneBase](Classes/structmodel_1_1_glide_plane_base.md) > > | **[PlaneNormalContainerType](Classes/structmodel_1_1_type_traits_3_01_single_crystal_base_3_01dim_01_4_01_4.md#typedef-planenormalcontainertype)**  |
| typedef std::map< size_t, std::shared_ptr< [SlipSystem](Classes/structmodel_1_1_slip_system.md) > > | **[SlipSystemContainerType](Classes/structmodel_1_1_type_traits_3_01_single_crystal_base_3_01dim_01_4_01_4.md#typedef-slipsystemcontainertype)**  |
| typedef std::map< size_t, std::shared_ptr< [SecondPhase](Classes/structmodel_1_1_second_phase.md)< dim > > > | **[SecondPhaseContainerType](Classes/structmodel_1_1_type_traits_3_01_single_crystal_base_3_01dim_01_4_01_4.md#typedef-secondphasecontainertype)**  |

## Detailed Description

```cpp
template <int dim>
struct model::TypeTraits< SingleCrystalBase< dim > >;
```

## Public Types Documentation

### typedef LatticeType

```cpp
typedef Lattice<dim> model::TypeTraits< SingleCrystalBase< dim > >::LatticeType;
```


### typedef MatrixDim

```cpp
typedef Eigen::Matrix<double,dim,dim> model::TypeTraits< SingleCrystalBase< dim > >::MatrixDim;
```


### typedef PlaneNormalContainerType

```cpp
typedef std::map<size_t,std::shared_ptr<GlidePlaneBase> > model::TypeTraits< SingleCrystalBase< dim > >::PlaneNormalContainerType;
```


### typedef SlipSystemContainerType

```cpp
typedef std::map<size_t,std::shared_ptr<SlipSystem> > model::TypeTraits< SingleCrystalBase< dim > >::SlipSystemContainerType;
```


### typedef SecondPhaseContainerType

```cpp
typedef std::map<size_t,std::shared_ptr<SecondPhase<dim> > > model::TypeTraits< SingleCrystalBase< dim > >::SecondPhaseContainerType;
```


-------------------------------

Updated on 2026-07-23 at 17:57:59 +0000