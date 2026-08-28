---

![Diagram](images/structmodel_1_1_single_crystal_base__inherit__graph.jpg)
title: model::SingleCrystalBase

---

# model::SingleCrystalBase



 [More...](#detailed-description)


`#include <SingleCrystalBase.h>`

Inherits from [model::Lattice< dim >](classmodel_1_1_lattice), TypeTraits::PlaneNormalContainerType, TypeTraits::SlipSystemContainerType, TypeTraits::SecondPhaseContainerType, [model::StaticID< Lattice< dim > >](classmodel_1_1_static_i_d)

Inherited by [model::Grain< dim >](classmodel_1_1_grain)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [TypeTraits](structmodel_1_1_type_traits)< [SingleCrystalBase](structmodel_1_1_single_crystal_base)< dim > >::[LatticeType](structmodel_1_1_single_crystal_base#typedef-latticetype) | **[LatticeType](structmodel_1_1_single_crystal_base#typedef-latticetype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< [SingleCrystalBase](structmodel_1_1_single_crystal_base)< dim > >::[MatrixDim](structmodel_1_1_single_crystal_base#typedef-matrixdim) | **[MatrixDim](structmodel_1_1_single_crystal_base#typedef-matrixdim)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< [SingleCrystalBase](structmodel_1_1_single_crystal_base)< dim > >::[PlaneNormalContainerType](structmodel_1_1_single_crystal_base#typedef-planenormalcontainertype) | **[PlaneNormalContainerType](structmodel_1_1_single_crystal_base#typedef-planenormalcontainertype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< [SingleCrystalBase](structmodel_1_1_single_crystal_base)< dim > >::[SlipSystemContainerType](structmodel_1_1_single_crystal_base#typedef-slipsystemcontainertype) | **[SlipSystemContainerType](structmodel_1_1_single_crystal_base#typedef-slipsystemcontainertype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< [SingleCrystalBase](structmodel_1_1_single_crystal_base)< dim > >::[SecondPhaseContainerType](structmodel_1_1_single_crystal_base#typedef-secondphasecontainertype) | **[SecondPhaseContainerType](structmodel_1_1_single_crystal_base#typedef-secondphasecontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[SingleCrystalBase](structmodel_1_1_single_crystal_base#function-singlecrystalbase)**(const [PolycrystallineMaterialBase](structmodel_1_1_polycrystalline_material_base) & material, const [MatrixDim](structmodel_1_1_single_crystal_base#typedef-matrixdim) & Q) |
| const [PlaneNormalContainerType](structmodel_1_1_single_crystal_base#typedef-planenormalcontainertype) & | **[planeNormals](structmodel_1_1_single_crystal_base#function-planenormals)**() const |
| const [SlipSystemContainerType](structmodel_1_1_single_crystal_base#typedef-slipsystemcontainertype) & | **[slipSystems](structmodel_1_1_single_crystal_base#function-slipsystems)**() const |
| const [SecondPhaseContainerType](structmodel_1_1_single_crystal_base#typedef-secondphasecontainertype) & | **[secondPhases](structmodel_1_1_single_crystal_base#function-secondphases)**() const |
| const [GlidePlaneBase](structmodel_1_1_glide_plane_base) & | **[planeBase](structmodel_1_1_single_crystal_base#function-planebase)**(const size_t & planeID) const |
| const [SlipSystem](structmodel_1_1_slip_system) & | **[slipSystem](structmodel_1_1_single_crystal_base#function-slipsystem)**(const size_t & ssID) const |
| const [SecondPhase](structmodel_1_1_second_phase)< dim > & | **[secondPhase](structmodel_1_1_single_crystal_base#function-secondphase)**(const size_t & spID) const |

## Additional inherited members

**Public Types inherited from [model::Lattice< dim >](classmodel_1_1_lattice)**

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDimD](classmodel_1_1_lattice#typedef-vectordimd)**  |
| typedef Eigen::Matrix< long int, dim, 1 > | **[VectorDimI](classmodel_1_1_lattice#typedef-vectordimi)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDimD](classmodel_1_1_lattice#typedef-matrixdimd)**  |
| typedef [LatticeVector](classmodel_1_1_lattice_vector)< dim > | **[LatticeVectorType](classmodel_1_1_lattice#typedef-latticevectortype)**  |
| typedef [LatticeDirection](structmodel_1_1_lattice_direction)< dim > | **[LatticeDirectionType](classmodel_1_1_lattice#typedef-latticedirectiontype)**  |
| typedef [RationalLatticeDirection](structmodel_1_1_rational_lattice_direction)< dim > | **[RationalLatticeDirectionType](classmodel_1_1_lattice#typedef-rationallatticedirectiontype)**  |
| typedef [ReciprocalLatticeVector](classmodel_1_1_reciprocal_lattice_vector)< dim > | **[ReciprocalLatticeVectorType](classmodel_1_1_lattice#typedef-reciprocallatticevectortype)**  |
| typedef [ReciprocalLatticeDirection](structmodel_1_1_reciprocal_lattice_direction)< dim > | **[ReciprocalLatticeDirectionType](classmodel_1_1_lattice#typedef-reciprocallatticedirectiontype)**  |

**Public Functions inherited from [model::Lattice< dim >](classmodel_1_1_lattice)**

|                | Name           |
| -------------- | -------------- |
| [MatrixDimD](classmodel_1_1_lattice#typedef-matrixdimd) | **[getLatticeBasis](classmodel_1_1_lattice#function-getlatticebasis)**(const [MatrixDimD](classmodel_1_1_lattice#typedef-matrixdimd) & A, const [MatrixDimD](classmodel_1_1_lattice#typedef-matrixdimd) & Q) |
| Eigen::Matrix< long int, dim, 1 > | **[rationalApproximation](classmodel_1_1_lattice#function-rationalapproximation)**([VectorDimD](classmodel_1_1_lattice#typedef-vectordimd) nd) |
| | **[Lattice](classmodel_1_1_lattice#function-lattice)**(const [MatrixDimD](classmodel_1_1_lattice#typedef-matrixdimd) & A, const [MatrixDimD](classmodel_1_1_lattice#typedef-matrixdimd) & Q) |
| [LatticeVectorType](classmodel_1_1_lattice#typedef-latticevectortype) | **[snapToLattice](classmodel_1_1_lattice#function-snaptolattice)**(const [VectorDimD](classmodel_1_1_lattice#typedef-vectordimd) & d) const |
| [LatticeDirectionType](classmodel_1_1_lattice#typedef-latticedirectiontype) | **[latticeDirection](classmodel_1_1_lattice#function-latticedirection)**(const [VectorDimD](classmodel_1_1_lattice#typedef-vectordimd) & d) const |
| [ReciprocalLatticeDirectionType](classmodel_1_1_lattice#typedef-reciprocallatticedirectiontype) | **[reciprocalLatticeDirection](classmodel_1_1_lattice#function-reciprocallatticedirection)**(const [VectorDimD](classmodel_1_1_lattice#typedef-vectordimd) & d) const |
| [RationalLatticeDirectionType](classmodel_1_1_lattice#typedef-rationallatticedirectiontype) | **[rationalLatticeDirection](classmodel_1_1_lattice#function-rationallatticedirection)**(const [VectorDimD](classmodel_1_1_lattice#typedef-vectordimd) & d, const typename [BestRationalApproximation::LongIntType](classmodel_1_1_best_rational_approximation#typedef-longinttype) & maxDen =1000) const |
| [LatticeVectorType](classmodel_1_1_lattice#typedef-latticevectortype) | **[latticeVector](classmodel_1_1_lattice#function-latticevector)**(const [VectorDimD](classmodel_1_1_lattice#typedef-vectordimd) & p) const |
| [ReciprocalLatticeVectorType](classmodel_1_1_lattice#typedef-reciprocallatticevectortype) | **[reciprocalLatticeVector](classmodel_1_1_lattice#function-reciprocallatticevector)**(const [VectorDimD](classmodel_1_1_lattice#typedef-vectordimd) & p) const |
| | **[Lattice](classmodel_1_1_lattice#function-lattice)**(const [MatrixDimD](classmodel_1_1_lattice#typedef-matrixdimd) & A, const [MatrixDimD](classmodel_1_1_lattice#typedef-matrixdimd) & Q =MatrixDimD::Identity()) |
| [LatticeDirection](structmodel_1_1_lattice_direction)< dim > | **[latticeDirection](classmodel_1_1_lattice#function-latticedirection)**(const [VectorDimD](classmodel_1_1_lattice#typedef-vectordimd) & d) const |
| template <typename OtherDerived \> <br>[LatticeDirection](structmodel_1_1_lattice_direction)< dim > | **[latticeDirection](classmodel_1_1_lattice#function-latticedirection)**(const Eigen::MatrixBase< OtherDerived > & other) const |
| [ReciprocalLatticeDirection](structmodel_1_1_reciprocal_lattice_direction)< dim > | **[reciprocalLatticeDirection](classmodel_1_1_lattice#function-reciprocallatticedirection)**(const [VectorDimD](classmodel_1_1_lattice#typedef-vectordimd) & d) const |
| [RationalLatticeDirection](structmodel_1_1_rational_lattice_direction)< dim > | **[rationalLatticeDirection](classmodel_1_1_lattice#function-rationallatticedirection)**(const [VectorDimD](classmodel_1_1_lattice#typedef-vectordimd) & d, const typename [BestRationalApproximation::LongIntType](classmodel_1_1_best_rational_approximation#typedef-longinttype) & maxDen =1000) const |
| template <typename OtherDerived \> <br>[LatticeVector](classmodel_1_1_lattice_vector)< dim > | **[latticeVector](classmodel_1_1_lattice#function-latticevector)**(const Eigen::MatrixBase< OtherDerived > & other) const |
| [LatticeVector](classmodel_1_1_lattice_vector)< dim > | **[latticeVector](classmodel_1_1_lattice#function-latticevector)**(const [VectorDimD](classmodel_1_1_lattice#typedef-vectordimd) & p) const |
| [ReciprocalLatticeVector](classmodel_1_1_reciprocal_lattice_vector)< dim > | **[reciprocalLatticeVector](classmodel_1_1_lattice#function-reciprocallatticevector)**(const [VectorDimD](classmodel_1_1_lattice#typedef-vectordimd) & p) const |

**Public Attributes inherited from [model::Lattice< dim >](classmodel_1_1_lattice)**

|                | Name           |
| -------------- | -------------- |
| constexpr double | **[roundTol](classmodel_1_1_lattice#variable-roundtol)**  |
| const [MatrixDimD](classmodel_1_1_lattice#typedef-matrixdimd) | **[latticeBasis](classmodel_1_1_lattice#variable-latticebasis)**  |
| const [MatrixDimD](classmodel_1_1_lattice#typedef-matrixdimd) | **[reciprocalBasis](classmodel_1_1_lattice#variable-reciprocalbasis)**  |
| const [MatrixDimD](classmodel_1_1_lattice#typedef-matrixdimd) | **[C2G](classmodel_1_1_lattice#variable-c2g)**  |

**Public Functions inherited from [model::StaticID< Lattice< dim > >](classmodel_1_1_static_i_d)**

|                | Name           |
| -------------- | -------------- |
| | **[StaticID](classmodel_1_1_static_i_d#function-staticid)**() |
| | **[StaticID](classmodel_1_1_static_i_d#function-staticid)**(const [StaticID](classmodel_1_1_static_i_d) & ) |
| size_t | **[nextID](classmodel_1_1_static_i_d#function-nextid)**() |
| size_t & | **[get_count](classmodel_1_1_static_i_d#function-get-count)**() |
| void | **[set_count](classmodel_1_1_static_i_d#function-set-count)**(const size_t & newCount) |
| void | **[force_count](classmodel_1_1_static_i_d#function-force-count)**(const size_t & newCount) |
| void | **[set_increment](classmodel_1_1_static_i_d#function-set-increment)**(const size_t & newIncrement) |

**Public Attributes inherited from [model::StaticID< Lattice< dim > >](classmodel_1_1_static_i_d)**

|                | Name           |
| -------------- | -------------- |
| const size_t | **[sID](classmodel_1_1_static_i_d#variable-sid)** <br>The static ID of this.  |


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

Updated on 2026-08-28 at 17:54:00 +0000
