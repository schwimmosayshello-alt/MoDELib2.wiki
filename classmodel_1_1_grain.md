---

![Diagram](images/classmodel_1_1_grain__inherit__graph.jpg)
title: model::Grain

---

# model::Grain



 [More...](#detailed-description)


`#include <Grain.h>`

Inherits from [model::SingleCrystalBase< dim >](structmodel_1_1_single_crystal_base), std::map< std::pair< size_t, size_t >, const std::shared_ptr< GrainBoundary< dim > > >, [model::Lattice< dim >](classmodel_1_1_lattice), [model::StaticID< Lattice< dim > >](classmodel_1_1_static_i_d)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Grain](classmodel_1_1_grain#function-grain)**(const [MeshRegionType](structmodel_1_1_mesh_region) & region_in, const [PolycrystallineMaterialBase](structmodel_1_1_polycrystalline_material_base) & material, const [std::string](triangle_8cpp#variable-string) & polyFile) |
| const GrainBoundaryContainerType & | **[grainBoundaries](classmodel_1_1_grain#function-grainboundaries)**() const |
| GrainBoundaryContainerType & | **[grainBoundaries](classmodel_1_1_grain#function-grainboundaries)**() |
| std::deque< const [GlidePlaneBase](structmodel_1_1_glide_plane_base) * > | **[conjugatePlaneNormal](classmodel_1_1_grain#function-conjugateplanenormal)**(const [LatticeVectorType](classmodel_1_1_lattice#typedef-latticevectortype) & B, const [ReciprocalLatticeDirectionType](classmodel_1_1_lattice#typedef-reciprocallatticedirectiontype) & N) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr double | **[roundTol](classmodel_1_1_grain#variable-roundtol)**  |
| const [MeshRegionType](structmodel_1_1_mesh_region) & | **[region](classmodel_1_1_grain#variable-region)**  |
| const size_t & | **[grainID](classmodel_1_1_grain#variable-grainid)**  |

## Additional inherited members

**Public Types inherited from [model::SingleCrystalBase< dim >](structmodel_1_1_single_crystal_base)**

|                | Name           |
| -------------- | -------------- |
| typedef [TypeTraits](structmodel_1_1_type_traits)< [SingleCrystalBase](structmodel_1_1_single_crystal_base)< dim > >::[MatrixDim](structmodel_1_1_single_crystal_base#typedef-matrixdim) | **[MatrixDim](structmodel_1_1_single_crystal_base#typedef-matrixdim)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< [SingleCrystalBase](structmodel_1_1_single_crystal_base)< dim > >::[PlaneNormalContainerType](structmodel_1_1_single_crystal_base#typedef-planenormalcontainertype) | **[PlaneNormalContainerType](structmodel_1_1_single_crystal_base#typedef-planenormalcontainertype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< [SingleCrystalBase](structmodel_1_1_single_crystal_base)< dim > >::[SlipSystemContainerType](structmodel_1_1_single_crystal_base#typedef-slipsystemcontainertype) | **[SlipSystemContainerType](structmodel_1_1_single_crystal_base#typedef-slipsystemcontainertype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< [SingleCrystalBase](structmodel_1_1_single_crystal_base)< dim > >::[SecondPhaseContainerType](structmodel_1_1_single_crystal_base#typedef-secondphasecontainertype) | **[SecondPhaseContainerType](structmodel_1_1_single_crystal_base#typedef-secondphasecontainertype)**  |

**Public Functions inherited from [model::SingleCrystalBase< dim >](structmodel_1_1_single_crystal_base)**

|                | Name           |
| -------------- | -------------- |
| | **[SingleCrystalBase](structmodel_1_1_single_crystal_base#function-singlecrystalbase)**(const [PolycrystallineMaterialBase](structmodel_1_1_polycrystalline_material_base) & material, const [MatrixDim](structmodel_1_1_single_crystal_base#typedef-matrixdim) & Q) |
| const [PlaneNormalContainerType](structmodel_1_1_single_crystal_base#typedef-planenormalcontainertype) & | **[planeNormals](structmodel_1_1_single_crystal_base#function-planenormals)**() const |
| const [SlipSystemContainerType](structmodel_1_1_single_crystal_base#typedef-slipsystemcontainertype) & | **[slipSystems](structmodel_1_1_single_crystal_base#function-slipsystems)**() const |
| const [SecondPhaseContainerType](structmodel_1_1_single_crystal_base#typedef-secondphasecontainertype) & | **[secondPhases](structmodel_1_1_single_crystal_base#function-secondphases)**() const |
| const [GlidePlaneBase](structmodel_1_1_glide_plane_base) & | **[planeBase](structmodel_1_1_single_crystal_base#function-planebase)**(const size_t & planeID) const |
| const [SlipSystem](structmodel_1_1_slip_system) & | **[slipSystem](structmodel_1_1_single_crystal_base#function-slipsystem)**(const size_t & ssID) const |
| const [SecondPhase](structmodel_1_1_second_phase)< dim > & | **[secondPhase](structmodel_1_1_single_crystal_base#function-secondphase)**(const size_t & spID) const |

**Public Types inherited from [model::Lattice< dim >](classmodel_1_1_lattice)**

|                | Name           |
| -------------- | -------------- |
| typedef [RationalLatticeDirection](structmodel_1_1_rational_lattice_direction)< dim > | **[RationalLatticeDirectionType](classmodel_1_1_lattice#typedef-rationallatticedirectiontype)**  |
| typedef [ReciprocalLatticeVector](classmodel_1_1_reciprocal_lattice_vector)< dim > | **[ReciprocalLatticeVectorType](classmodel_1_1_lattice#typedef-reciprocallatticevectortype)**  |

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

Updated on 2026-08-04 at 20:08:53 +0000
