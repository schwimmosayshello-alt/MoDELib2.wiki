---
title: model::SingleCrystalBase

---

# model::SingleCrystalBase



 [More...](#detailed-description)


`#include <SingleCrystalBase.h>`

Inherits from [model::Lattice< dim >](Classes/classmodel_1_1_lattice.md), TypeTraits::PlaneNormalContainerType, TypeTraits::SlipSystemContainerType, TypeTraits::SecondPhaseContainerType, [model::StaticID< Lattice< dim > >](Classes/classmodel_1_1_static_i_d.md)

Inherited by [model::Grain< dim >](Classes/classmodel_1_1_grain.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< [SingleCrystalBase](Classes/structmodel_1_1_single_crystal_base.md)< dim > >::[LatticeType](Classes/structmodel_1_1_single_crystal_base.md#typedef-latticetype) | **[LatticeType](Classes/structmodel_1_1_single_crystal_base.md#typedef-latticetype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< [SingleCrystalBase](Classes/structmodel_1_1_single_crystal_base.md)< dim > >::[MatrixDim](Classes/structmodel_1_1_single_crystal_base.md#typedef-matrixdim) | **[MatrixDim](Classes/structmodel_1_1_single_crystal_base.md#typedef-matrixdim)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< [SingleCrystalBase](Classes/structmodel_1_1_single_crystal_base.md)< dim > >::[PlaneNormalContainerType](Classes/structmodel_1_1_single_crystal_base.md#typedef-planenormalcontainertype) | **[PlaneNormalContainerType](Classes/structmodel_1_1_single_crystal_base.md#typedef-planenormalcontainertype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< [SingleCrystalBase](Classes/structmodel_1_1_single_crystal_base.md)< dim > >::[SlipSystemContainerType](Classes/structmodel_1_1_single_crystal_base.md#typedef-slipsystemcontainertype) | **[SlipSystemContainerType](Classes/structmodel_1_1_single_crystal_base.md#typedef-slipsystemcontainertype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< [SingleCrystalBase](Classes/structmodel_1_1_single_crystal_base.md)< dim > >::[SecondPhaseContainerType](Classes/structmodel_1_1_single_crystal_base.md#typedef-secondphasecontainertype) | **[SecondPhaseContainerType](Classes/structmodel_1_1_single_crystal_base.md#typedef-secondphasecontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[SingleCrystalBase](Classes/structmodel_1_1_single_crystal_base.md#function-singlecrystalbase)**(const [PolycrystallineMaterialBase](Classes/structmodel_1_1_polycrystalline_material_base.md) & material, const [MatrixDim](Classes/structmodel_1_1_single_crystal_base.md#typedef-matrixdim) & Q) |
| const [PlaneNormalContainerType](Classes/structmodel_1_1_single_crystal_base.md#typedef-planenormalcontainertype) & | **[planeNormals](Classes/structmodel_1_1_single_crystal_base.md#function-planenormals)**() const |
| const [SlipSystemContainerType](Classes/structmodel_1_1_single_crystal_base.md#typedef-slipsystemcontainertype) & | **[slipSystems](Classes/structmodel_1_1_single_crystal_base.md#function-slipsystems)**() const |
| const [SecondPhaseContainerType](Classes/structmodel_1_1_single_crystal_base.md#typedef-secondphasecontainertype) & | **[secondPhases](Classes/structmodel_1_1_single_crystal_base.md#function-secondphases)**() const |
| const [GlidePlaneBase](Classes/structmodel_1_1_glide_plane_base.md) & | **[planeBase](Classes/structmodel_1_1_single_crystal_base.md#function-planebase)**(const size_t & planeID) const |
| const [SlipSystem](Classes/structmodel_1_1_slip_system.md) & | **[slipSystem](Classes/structmodel_1_1_single_crystal_base.md#function-slipsystem)**(const size_t & ssID) const |
| const [SecondPhase](Classes/structmodel_1_1_second_phase.md)< dim > & | **[secondPhase](Classes/structmodel_1_1_single_crystal_base.md#function-secondphase)**(const size_t & spID) const |

## Additional inherited members

**Public Types inherited from [model::Lattice< dim >](Classes/classmodel_1_1_lattice.md)**

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDimD](Classes/classmodel_1_1_lattice.md#typedef-vectordimd)**  |
| typedef Eigen::Matrix< long int, dim, 1 > | **[VectorDimI](Classes/classmodel_1_1_lattice.md#typedef-vectordimi)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDimD](Classes/classmodel_1_1_lattice.md#typedef-matrixdimd)**  |
| typedef [LatticeVector](Classes/classmodel_1_1_lattice_vector.md)< dim > | **[LatticeVectorType](Classes/classmodel_1_1_lattice.md#typedef-latticevectortype)**  |
| typedef [LatticeDirection](Classes/structmodel_1_1_lattice_direction.md)< dim > | **[LatticeDirectionType](Classes/classmodel_1_1_lattice.md#typedef-latticedirectiontype)**  |
| typedef [RationalLatticeDirection](Classes/structmodel_1_1_rational_lattice_direction.md)< dim > | **[RationalLatticeDirectionType](Classes/classmodel_1_1_lattice.md#typedef-rationallatticedirectiontype)**  |
| typedef [ReciprocalLatticeVector](Classes/classmodel_1_1_reciprocal_lattice_vector.md)< dim > | **[ReciprocalLatticeVectorType](Classes/classmodel_1_1_lattice.md#typedef-reciprocallatticevectortype)**  |
| typedef [ReciprocalLatticeDirection](Classes/structmodel_1_1_reciprocal_lattice_direction.md)< dim > | **[ReciprocalLatticeDirectionType](Classes/classmodel_1_1_lattice.md#typedef-reciprocallatticedirectiontype)**  |

**Public Functions inherited from [model::Lattice< dim >](Classes/classmodel_1_1_lattice.md)**

|                | Name           |
| -------------- | -------------- |
| [MatrixDimD](Classes/classmodel_1_1_lattice.md#typedef-matrixdimd) | **[getLatticeBasis](Classes/classmodel_1_1_lattice.md#function-getlatticebasis)**(const [MatrixDimD](Classes/classmodel_1_1_lattice.md#typedef-matrixdimd) & A, const [MatrixDimD](Classes/classmodel_1_1_lattice.md#typedef-matrixdimd) & Q) |
| Eigen::Matrix< long int, dim, 1 > | **[rationalApproximation](Classes/classmodel_1_1_lattice.md#function-rationalapproximation)**([VectorDimD](Classes/classmodel_1_1_lattice.md#typedef-vectordimd) nd) |
| | **[Lattice](Classes/classmodel_1_1_lattice.md#function-lattice)**(const [MatrixDimD](Classes/classmodel_1_1_lattice.md#typedef-matrixdimd) & A, const [MatrixDimD](Classes/classmodel_1_1_lattice.md#typedef-matrixdimd) & Q) |
| [LatticeVectorType](Classes/classmodel_1_1_lattice.md#typedef-latticevectortype) | **[snapToLattice](Classes/classmodel_1_1_lattice.md#function-snaptolattice)**(const [VectorDimD](Classes/classmodel_1_1_lattice.md#typedef-vectordimd) & d) const |
| [LatticeDirectionType](Classes/classmodel_1_1_lattice.md#typedef-latticedirectiontype) | **[latticeDirection](Classes/classmodel_1_1_lattice.md#function-latticedirection)**(const [VectorDimD](Classes/classmodel_1_1_lattice.md#typedef-vectordimd) & d) const |
| [ReciprocalLatticeDirectionType](Classes/classmodel_1_1_lattice.md#typedef-reciprocallatticedirectiontype) | **[reciprocalLatticeDirection](Classes/classmodel_1_1_lattice.md#function-reciprocallatticedirection)**(const [VectorDimD](Classes/classmodel_1_1_lattice.md#typedef-vectordimd) & d) const |
| [RationalLatticeDirectionType](Classes/classmodel_1_1_lattice.md#typedef-rationallatticedirectiontype) | **[rationalLatticeDirection](Classes/classmodel_1_1_lattice.md#function-rationallatticedirection)**(const [VectorDimD](Classes/classmodel_1_1_lattice.md#typedef-vectordimd) & d, const typename [BestRationalApproximation::LongIntType](Classes/classmodel_1_1_best_rational_approximation.md#typedef-longinttype) & maxDen =1000) const |
| [LatticeVectorType](Classes/classmodel_1_1_lattice.md#typedef-latticevectortype) | **[latticeVector](Classes/classmodel_1_1_lattice.md#function-latticevector)**(const [VectorDimD](Classes/classmodel_1_1_lattice.md#typedef-vectordimd) & p) const |
| [ReciprocalLatticeVectorType](Classes/classmodel_1_1_lattice.md#typedef-reciprocallatticevectortype) | **[reciprocalLatticeVector](Classes/classmodel_1_1_lattice.md#function-reciprocallatticevector)**(const [VectorDimD](Classes/classmodel_1_1_lattice.md#typedef-vectordimd) & p) const |
| | **[Lattice](Classes/classmodel_1_1_lattice.md#function-lattice)**(const [MatrixDimD](Classes/classmodel_1_1_lattice.md#typedef-matrixdimd) & A, const [MatrixDimD](Classes/classmodel_1_1_lattice.md#typedef-matrixdimd) & Q =MatrixDimD::Identity()) |
| [LatticeDirection](Classes/structmodel_1_1_lattice_direction.md)< dim > | **[latticeDirection](Classes/classmodel_1_1_lattice.md#function-latticedirection)**(const [VectorDimD](Classes/classmodel_1_1_lattice.md#typedef-vectordimd) & d) const |
| template <typename OtherDerived \> <br>[LatticeDirection](Classes/structmodel_1_1_lattice_direction.md)< dim > | **[latticeDirection](Classes/classmodel_1_1_lattice.md#function-latticedirection)**(const Eigen::MatrixBase< OtherDerived > & other) const |
| [ReciprocalLatticeDirection](Classes/structmodel_1_1_reciprocal_lattice_direction.md)< dim > | **[reciprocalLatticeDirection](Classes/classmodel_1_1_lattice.md#function-reciprocallatticedirection)**(const [VectorDimD](Classes/classmodel_1_1_lattice.md#typedef-vectordimd) & d) const |
| [RationalLatticeDirection](Classes/structmodel_1_1_rational_lattice_direction.md)< dim > | **[rationalLatticeDirection](Classes/classmodel_1_1_lattice.md#function-rationallatticedirection)**(const [VectorDimD](Classes/classmodel_1_1_lattice.md#typedef-vectordimd) & d, const typename [BestRationalApproximation::LongIntType](Classes/classmodel_1_1_best_rational_approximation.md#typedef-longinttype) & maxDen =1000) const |
| template <typename OtherDerived \> <br>[LatticeVector](Classes/classmodel_1_1_lattice_vector.md)< dim > | **[latticeVector](Classes/classmodel_1_1_lattice.md#function-latticevector)**(const Eigen::MatrixBase< OtherDerived > & other) const |
| [LatticeVector](Classes/classmodel_1_1_lattice_vector.md)< dim > | **[latticeVector](Classes/classmodel_1_1_lattice.md#function-latticevector)**(const [VectorDimD](Classes/classmodel_1_1_lattice.md#typedef-vectordimd) & p) const |
| [ReciprocalLatticeVector](Classes/classmodel_1_1_reciprocal_lattice_vector.md)< dim > | **[reciprocalLatticeVector](Classes/classmodel_1_1_lattice.md#function-reciprocallatticevector)**(const [VectorDimD](Classes/classmodel_1_1_lattice.md#typedef-vectordimd) & p) const |

**Public Attributes inherited from [model::Lattice< dim >](Classes/classmodel_1_1_lattice.md)**

|                | Name           |
| -------------- | -------------- |
| constexpr double | **[roundTol](Classes/classmodel_1_1_lattice.md#variable-roundtol)**  |
| const [MatrixDimD](Classes/classmodel_1_1_lattice.md#typedef-matrixdimd) | **[latticeBasis](Classes/classmodel_1_1_lattice.md#variable-latticebasis)**  |
| const [MatrixDimD](Classes/classmodel_1_1_lattice.md#typedef-matrixdimd) | **[reciprocalBasis](Classes/classmodel_1_1_lattice.md#variable-reciprocalbasis)**  |
| const [MatrixDimD](Classes/classmodel_1_1_lattice.md#typedef-matrixdimd) | **[C2G](Classes/classmodel_1_1_lattice.md#variable-c2g)**  |

**Public Functions inherited from [model::StaticID< Lattice< dim > >](Classes/classmodel_1_1_static_i_d.md)**

|                | Name           |
| -------------- | -------------- |
| | **[StaticID](Classes/classmodel_1_1_static_i_d.md#function-staticid)**() |
| | **[StaticID](Classes/classmodel_1_1_static_i_d.md#function-staticid)**(const [StaticID](Classes/classmodel_1_1_static_i_d.md) & ) |
| size_t | **[nextID](Classes/classmodel_1_1_static_i_d.md#function-nextid)**() |
| size_t & | **[get_count](Classes/classmodel_1_1_static_i_d.md#function-get-count)**() |
| void | **[set_count](Classes/classmodel_1_1_static_i_d.md#function-set-count)**(const size_t & newCount) |
| void | **[force_count](Classes/classmodel_1_1_static_i_d.md#function-force-count)**(const size_t & newCount) |
| void | **[set_increment](Classes/classmodel_1_1_static_i_d.md#function-set-increment)**(const size_t & newIncrement) |

**Public Attributes inherited from [model::StaticID< Lattice< dim > >](Classes/classmodel_1_1_static_i_d.md)**

|                | Name           |
| -------------- | -------------- |
| const size_t | **[sID](Classes/classmodel_1_1_static_i_d.md#variable-sid)** <br>The static ID of this.  |


## Detailed Description

```cpp
template <int dim>
struct model::SingleCrystalBase;
```

## Public Types Documentation

### typedef LatticeType

```cpp
typedef TypeTraits<SingleCrystalBase<dim> >::LatticeType model::SingleCrystalBase< dim >::LatticeType;
```


### typedef MatrixDim

```cpp
typedef TypeTraits<SingleCrystalBase<dim> >::MatrixDim model::SingleCrystalBase< dim >::MatrixDim;
```


### typedef PlaneNormalContainerType

```cpp
typedef TypeTraits<SingleCrystalBase<dim> >::PlaneNormalContainerType model::SingleCrystalBase< dim >::PlaneNormalContainerType;
```


### typedef SlipSystemContainerType

```cpp
typedef TypeTraits<SingleCrystalBase<dim> >::SlipSystemContainerType model::SingleCrystalBase< dim >::SlipSystemContainerType;
```


### typedef SecondPhaseContainerType

```cpp
typedef TypeTraits<SingleCrystalBase<dim> >::SecondPhaseContainerType model::SingleCrystalBase< dim >::SecondPhaseContainerType;
```


## Public Functions Documentation

### function SingleCrystalBase

```cpp
SingleCrystalBase(
    const PolycrystallineMaterialBase & material,
    const MatrixDim & Q
)
```


### function planeNormals

```cpp
const PlaneNormalContainerType & planeNormals() const
```


### function slipSystems

```cpp
const SlipSystemContainerType & slipSystems() const
```


### function secondPhases

```cpp
const SecondPhaseContainerType & secondPhases() const
```


### function planeBase

```cpp
const GlidePlaneBase & planeBase(
    const size_t & planeID
) const
```


### function slipSystem

```cpp
const SlipSystem & slipSystem(
    const size_t & ssID
) const
```


### function secondPhase

```cpp
const SecondPhase< dim > & secondPhase(
    const size_t & spID
) const
```


-------------------------------

Updated on 2026-07-21 at 19:11:21 +0000