---

![Diagram](images/structmodel_1_1_type_traits_3_01_single_crystal_base_3_01dim_01_4_01_4__coll__graph.jpg)
title: model::TypeTraits< SingleCrystalBase< dim > >

---

# model::TypeTraits< SingleCrystalBase< dim > >



 [More...](#detailed-description)


`#include <SingleCrystalTraits.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [Lattice](classmodel_1_1_lattice)< dim > | **[LatticeType](structmodel_1_1_type_traits_3_01_single_crystal_base_3_01dim_01_4_01_4#typedef-latticetype)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDim](structmodel_1_1_type_traits_3_01_single_crystal_base_3_01dim_01_4_01_4#typedef-matrixdim)**  |
| typedef std::map< size_t, std::shared_ptr< [GlidePlaneBase](structmodel_1_1_glide_plane_base) > > | **[PlaneNormalContainerType](structmodel_1_1_type_traits_3_01_single_crystal_base_3_01dim_01_4_01_4#typedef-planenormalcontainertype)**  |
| typedef std::map< size_t, std::shared_ptr< [SlipSystem](structmodel_1_1_slip_system) > > | **[SlipSystemContainerType](structmodel_1_1_type_traits_3_01_single_crystal_base_3_01dim_01_4_01_4#typedef-slipsystemcontainertype)**  |
| typedef std::map< size_t, std::shared_ptr< [SecondPhase](structmodel_1_1_second_phase)< dim > > > | **[SecondPhaseContainerType](structmodel_1_1_type_traits_3_01_single_crystal_base_3_01dim_01_4_01_4#typedef-secondphasecontainertype)**  |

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

Updated on 2026-07-29 at 15:56:19 +0000
