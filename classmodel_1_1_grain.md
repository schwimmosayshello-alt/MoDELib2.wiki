---
title: model::Grain

---

# model::Grain



 [More...](#detailed-description)


`#include <Grain.h>`

Inherits from [model::SingleCrystalBase< dim >](Classes/structmodel_1_1_single_crystal_base.md), std::map< std::pair< size_t, size_t >, const std::shared_ptr< GrainBoundary< dim > > >, [model::Lattice< dim >](Classes/classmodel_1_1_lattice.md), [model::StaticID< Lattice< dim > >](Classes/classmodel_1_1_static_i_d.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Grain](Classes/classmodel_1_1_grain.md#function-grain)**(const [MeshRegionType](Classes/structmodel_1_1_mesh_region.md) & region_in, const [PolycrystallineMaterialBase](Classes/structmodel_1_1_polycrystalline_material_base.md) & material, const [std::string](Files/triangle_8cpp.md#variable-string) & polyFile) |
| const GrainBoundaryContainerType & | **[grainBoundaries](Classes/classmodel_1_1_grain.md#function-grainboundaries)**() const |
| GrainBoundaryContainerType & | **[grainBoundaries](Classes/classmodel_1_1_grain.md#function-grainboundaries)**() |
| std::deque< const [GlidePlaneBase](Classes/structmodel_1_1_glide_plane_base.md) * > | **[conjugatePlaneNormal](Classes/classmodel_1_1_grain.md#function-conjugateplanenormal)**(const [LatticeVectorType](Classes/classmodel_1_1_lattice.md#typedef-latticevectortype) & B, const [ReciprocalLatticeDirectionType](Classes/classmodel_1_1_lattice.md#typedef-reciprocallatticedirectiontype) & N) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr double | **[roundTol](Classes/classmodel_1_1_grain.md#variable-roundtol)**  |
| const [MeshRegionType](Classes/structmodel_1_1_mesh_region.md) & | **[region](Classes/classmodel_1_1_grain.md#variable-region)**  |
| const size_t & | **[grainID](Classes/classmodel_1_1_grain.md#variable-grainid)**  |

## Additional inherited members

**Public Types inherited from [model::SingleCrystalBase< dim >](Classes/structmodel_1_1_single_crystal_base.md)**

|                | Name           |
| -------------- | -------------- |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< [SingleCrystalBase](Classes/structmodel_1_1_single_crystal_base.md)< dim > >::[MatrixDim](Classes/structmodel_1_1_single_crystal_base.md#typedef-matrixdim) | **[MatrixDim](Classes/structmodel_1_1_single_crystal_base.md#typedef-matrixdim)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< [SingleCrystalBase](Classes/structmodel_1_1_single_crystal_base.md)< dim > >::[PlaneNormalContainerType](Classes/structmodel_1_1_single_crystal_base.md#typedef-planenormalcontainertype) | **[PlaneNormalContainerType](Classes/structmodel_1_1_single_crystal_base.md#typedef-planenormalcontainertype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< [SingleCrystalBase](Classes/structmodel_1_1_single_crystal_base.md)< dim > >::[SlipSystemContainerType](Classes/structmodel_1_1_single_crystal_base.md#typedef-slipsystemcontainertype) | **[SlipSystemContainerType](Classes/structmodel_1_1_single_crystal_base.md#typedef-slipsystemcontainertype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< [SingleCrystalBase](Classes/structmodel_1_1_single_crystal_base.md)< dim > >::[SecondPhaseContainerType](Classes/structmodel_1_1_single_crystal_base.md#typedef-secondphasecontainertype) | **[SecondPhaseContainerType](Classes/structmodel_1_1_single_crystal_base.md#typedef-secondphasecontainertype)**  |

**Public Functions inherited from [model::SingleCrystalBase< dim >](Classes/structmodel_1_1_single_crystal_base.md)**

|                | Name           |
| -------------- | -------------- |
| | **[SingleCrystalBase](Classes/structmodel_1_1_single_crystal_base.md#function-singlecrystalbase)**(const [PolycrystallineMaterialBase](Classes/structmodel_1_1_polycrystalline_material_base.md) & material, const [MatrixDim](Classes/structmodel_1_1_single_crystal_base.md#typedef-matrixdim) & Q) |
| const [PlaneNormalContainerType](Classes/structmodel_1_1_single_crystal_base.md#typedef-planenormalcontainertype) & | **[planeNormals](Classes/structmodel_1_1_single_crystal_base.md#function-planenormals)**() const |
| const [SlipSystemContainerType](Classes/structmodel_1_1_single_crystal_base.md#typedef-slipsystemcontainertype) & | **[slipSystems](Classes/structmodel_1_1_single_crystal_base.md#function-slipsystems)**() const |
| const [SecondPhaseContainerType](Classes/structmodel_1_1_single_crystal_base.md#typedef-secondphasecontainertype) & | **[secondPhases](Classes/structmodel_1_1_single_crystal_base.md#function-secondphases)**() const |
| const [GlidePlaneBase](Classes/structmodel_1_1_glide_plane_base.md) & | **[planeBase](Classes/structmodel_1_1_single_crystal_base.md#function-planebase)**(const size_t & planeID) const |
| const [SlipSystem](Classes/structmodel_1_1_slip_system.md) & | **[slipSystem](Classes/structmodel_1_1_single_crystal_base.md#function-slipsystem)**(const size_t & ssID) const |
| const [SecondPhase](Classes/structmodel_1_1_second_phase.md)< dim > & | **[secondPhase](Classes/structmodel_1_1_single_crystal_base.md#function-secondphase)**(const size_t & spID) const |

**Public Types inherited from [model::Lattice< dim >](Classes/classmodel_1_1_lattice.md)**

|                | Name           |
| -------------- | -------------- |
| typedef [RationalLatticeDirection](Classes/structmodel_1_1_rational_lattice_direction.md)< dim > | **[RationalLatticeDirectionType](Classes/classmodel_1_1_lattice.md#typedef-rationallatticedirectiontype)**  |
| typedef [ReciprocalLatticeVector](Classes/classmodel_1_1_reciprocal_lattice_vector.md)< dim > | **[ReciprocalLatticeVectorType](Classes/classmodel_1_1_lattice.md#typedef-reciprocallatticevectortype)**  |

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
class model::Grain;
```

## Public Functions Documentation

### function Grain

```cpp
Grain(
    const MeshRegionType & region_in,
    const PolycrystallineMaterialBase & material,
    const std::string & polyFile
)
```


### function grainBoundaries

```cpp
const GrainBoundaryContainerType & grainBoundaries() const
```


### function grainBoundaries

```cpp
GrainBoundaryContainerType & grainBoundaries()
```


### function conjugatePlaneNormal

```cpp
std::deque< const GlidePlaneBase * > conjugatePlaneNormal(
    const LatticeVectorType & B,
    const ReciprocalLatticeDirectionType & N
) const
```


## Public Attributes Documentation

### variable roundTol

```cpp
static constexpr double roundTol =FLT_EPSILON;
```


### variable region

```cpp
const MeshRegionType & region;
```


### variable grainID

```cpp
const size_t & grainID;
```


-------------------------------

Updated on 2026-07-28 at 14:36:36 +0000