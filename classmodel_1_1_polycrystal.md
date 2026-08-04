---

![Diagram](images/classmodel_1_1_polycrystal__inherit__graph.jpg)
title: model::Polycrystal

---

# model::Polycrystal



 [More...](#detailed-description)


`#include <Polycrystal.h>`

Inherits from [model::PolycrystallineMaterialBase](structmodel_1_1_polycrystalline_material_base)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [SimplicialMesh](classmodel_1_1_simplicial_mesh)< dim > | **[SimplicialMeshType](classmodel_1_1_polycrystal#typedef-simplicialmeshtype)**  |
| typedef [MeshRegion](structmodel_1_1_mesh_region)< dim > | **[MeshRegionType](classmodel_1_1_polycrystal#typedef-meshregiontype)**  |
| typedef [MeshRegionObserver](structmodel_1_1_mesh_region_observer)< [MeshRegionType](classmodel_1_1_polycrystal#typedef-meshregiontype) > | **[MeshRegionObserverType](classmodel_1_1_polycrystal#typedef-meshregionobservertype)**  |
| typedef [LatticeVector](classmodel_1_1_lattice_vector)< dim > | **[LatticeVectorType](classmodel_1_1_polycrystal#typedef-latticevectortype)**  |
| typedef [ReciprocalLatticeVector](classmodel_1_1_reciprocal_lattice_vector)< dim > | **[ReciprocalLatticeVectorType](classmodel_1_1_polycrystal#typedef-reciprocallatticevectortype)**  |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](classmodel_1_1_polycrystal#typedef-vectordim)**  |
| typedef [Grain](classmodel_1_1_grain)< dim > | **[GrainType](classmodel_1_1_polycrystal#typedef-graintype)**  |
| typedef [GrainBoundary](classmodel_1_1_grain_boundary)< dim > | **[GrainBoundaryType](classmodel_1_1_polycrystal#typedef-grainboundarytype)**  |
| typedef std::map< size_t, std::shared_ptr< [Grain](classmodel_1_1_grain)< dim > > > | **[GrainContainerType](classmodel_1_1_polycrystal#typedef-graincontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Polycrystal](classmodel_1_1_polycrystal#function-polycrystal)**(const [std::string](triangle_8cpp#variable-string) & polyFile, const [SimplicialMeshType](classmodel_1_1_polycrystal#typedef-simplicialmeshtype) & mesh_in) |
| const std::shared_ptr< [GrainType](classmodel_1_1_polycrystal#typedef-graintype) > & | **[grain](classmodel_1_1_polycrystal#function-grain)**(const size_t & k) const |
| const [GrainBoundaryType](classmodel_1_1_polycrystal#typedef-grainboundarytype) & | **[grainBoundary](classmodel_1_1_polycrystal#function-grainboundary)**(const size_t & i, const size_t & j) const |
| [LatticeVectorType](classmodel_1_1_polycrystal#typedef-latticevectortype) | **[latticeVectorFromPosition](classmodel_1_1_polycrystal#function-latticevectorfromposition)**(const [VectorDim](classmodel_1_1_polycrystal#typedef-vectordim) & p, const [Simplex](classmodel_1_1_simplex)< dim, dim > *const guess) const |
| [LatticeVectorType](classmodel_1_1_polycrystal#typedef-latticevectortype) | **[latticeVectorFromPosition](classmodel_1_1_polycrystal#function-latticevectorfromposition)**(const [VectorDim](classmodel_1_1_polycrystal#typedef-vectordim) & p) const |
| [ReciprocalLatticeVectorType](classmodel_1_1_polycrystal#typedef-reciprocallatticevectortype) | **[reciprocalLatticeVectorFromPosition](classmodel_1_1_polycrystal#function-reciprocallatticevectorfromposition)**(const [VectorDim](classmodel_1_1_polycrystal#typedef-vectordim) & p, const [Simplex](classmodel_1_1_simplex)< dim, dim > *const guess) const |
| [ReciprocalLatticeVectorType](classmodel_1_1_polycrystal#typedef-reciprocallatticevectortype) | **[reciprocalLatticeVectorFromPosition](classmodel_1_1_polycrystal#function-reciprocallatticevectorfromposition)**(const [VectorDim](classmodel_1_1_polycrystal#typedef-vectordim) & p) const |
| [VectorDim](classmodel_1_1_polycrystal#typedef-vectordim) | **[randomPoint](classmodel_1_1_polycrystal#function-randompoint)**() const |
| std::pair< [LatticeVector](classmodel_1_1_lattice_vector)< dim >, int > | **[randomLatticePointInMesh](classmodel_1_1_polycrystal#function-randomlatticepointinmesh)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [SimplicialMeshType](classmodel_1_1_polycrystal#typedef-simplicialmeshtype) & | **[mesh](classmodel_1_1_polycrystal#variable-mesh)**  |
| const std::map< size_t, std::shared_ptr< [Grain](classmodel_1_1_grain)< dim > > > | **[grains](classmodel_1_1_polycrystal#variable-grains)**  |
| const std::map< std::pair< size_t, size_t >, const [GrainBoundaryType](classmodel_1_1_polycrystal#typedef-grainboundarytype) *const  > | **[grainBoundaries](classmodel_1_1_polycrystal#variable-grainboundaries)**  |
| const double | **[Omega](classmodel_1_1_polycrystal#variable-omega)**  |

## Additional inherited members

**Public Functions inherited from [model::PolycrystallineMaterialBase](structmodel_1_1_polycrystalline_material_base)**

|                | Name           |
| -------------- | -------------- |
| const [std::string](triangle_8cpp#variable-string) & | **[getMaterialFile](structmodel_1_1_polycrystalline_material_base#function-getmaterialfile)**(const [std::string](triangle_8cpp#variable-string) & fileName) |
| | **[PolycrystallineMaterialBase](structmodel_1_1_polycrystalline_material_base#function-polycrystallinematerialbase)**(const [std::string](triangle_8cpp#variable-string) & fileName, const double & absoluteTemperature) |
| bool | **[isEnabledPlane](structmodel_1_1_polycrystalline_material_base#function-isenabledplane)**(const [std::string](triangle_8cpp#variable-string) & planeStr) const |
| bool | **[isEnabledSlipSystem](structmodel_1_1_polycrystalline_material_base#function-isenabledslipsystem)**(const [std::string](triangle_8cpp#variable-string) & ssStr) const |

**Public Attributes inherited from [model::PolycrystallineMaterialBase](structmodel_1_1_polycrystalline_material_base)**

|                | Name           |
| -------------- | -------------- |
| constexpr double | **[kB_SI](structmodel_1_1_polycrystalline_material_base#variable-kb-si)**  |
| constexpr double | **[eV2J](structmodel_1_1_polycrystalline_material_base#variable-ev2j)**  |
| const [std::string](triangle_8cpp#variable-string) | **[materialFile](structmodel_1_1_polycrystalline_material_base#variable-materialfile)**  |
| const [std::string](triangle_8cpp#variable-string) | **[materialName](structmodel_1_1_polycrystalline_material_base#variable-materialname)**  |
| const [std::string](triangle_8cpp#variable-string) | **[crystalStructure](structmodel_1_1_polycrystalline_material_base#variable-crystalstructure)**  |
| const int | **[atomsPerUnitCell](structmodel_1_1_polycrystalline_material_base#variable-atomsperunitcell)**  |
| const double | **[T](structmodel_1_1_polycrystalline_material_base#variable-t)**  |
| const double | **[Tm](structmodel_1_1_polycrystalline_material_base#variable-tm)**  |
| const double | **[mu0_SI](structmodel_1_1_polycrystalline_material_base#variable-mu0-si)**  |
| const double | **[mu1_SI](structmodel_1_1_polycrystalline_material_base#variable-mu1-si)**  |
| const double | **[mu_SI](structmodel_1_1_polycrystalline_material_base#variable-mu-si)**  |
| const double | **[nu](structmodel_1_1_polycrystalline_material_base#variable-nu)**  |
| const double | **[E_SI](structmodel_1_1_polycrystalline_material_base#variable-e-si)**  |
| const double | **[rho_SI](structmodel_1_1_polycrystalline_material_base#variable-rho-si)**  |
| const double | **[cs_SI](structmodel_1_1_polycrystalline_material_base#variable-cs-si)**  |
| const double | **[b_SI](structmodel_1_1_polycrystalline_material_base#variable-b-si)**  |
| const double | **[kB](structmodel_1_1_polycrystalline_material_base#variable-kb)**  |
| const double | **[mu](structmodel_1_1_polycrystalline_material_base#variable-mu)**  |
| const double | **[b](structmodel_1_1_polycrystalline_material_base#variable-b)**  |
| const double | **[cs](structmodel_1_1_polycrystalline_material_base#variable-cs)**  |
| const double | **[C1](structmodel_1_1_polycrystalline_material_base#variable-c1)**  |
| const double | **[C2](structmodel_1_1_polycrystalline_material_base#variable-c2)**  |
| const double | **[C3](structmodel_1_1_polycrystalline_material_base#variable-c3)**  |
| const double | **[C4](structmodel_1_1_polycrystalline_material_base#variable-c4)**  |
| const std::set< [std::string](triangle_8cpp#variable-string) > | **[enabledSlipSystems](structmodel_1_1_polycrystalline_material_base#variable-enabledslipsystems)**  |
| const std::set< [std::string](triangle_8cpp#variable-string) > | **[enabledSecondPhases](structmodel_1_1_polycrystalline_material_base#variable-enabledsecondphases)**  |


## Detailed Description

```cpp
template <int dim>
class model::Polycrystal;
```

## Public Types Documentation

### typedef SimplicialMeshType

```cpp
typedef SimplicialMesh<dim> model::Polycrystal< dim >::SimplicialMeshType;
```


### typedef MeshRegionType

```cpp
typedef MeshRegion<dim> model::Polycrystal< dim >::MeshRegionType;
```


### typedef MeshRegionObserverType

```cpp
typedef MeshRegionObserver<MeshRegionType> model::Polycrystal< dim >::MeshRegionObserverType;
```


### typedef LatticeVectorType

```cpp
typedef LatticeVector<dim> model::Polycrystal< dim >::LatticeVectorType;
```


### typedef ReciprocalLatticeVectorType

```cpp
typedef ReciprocalLatticeVector<dim> model::Polycrystal< dim >::ReciprocalLatticeVectorType;
```


### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,dim,1> model::Polycrystal< dim >::VectorDim;
```


### typedef GrainType

```cpp
typedef Grain<dim> model::Polycrystal< dim >::GrainType;
```


### typedef GrainBoundaryType

```cpp
typedef GrainBoundary<dim> model::Polycrystal< dim >::GrainBoundaryType;
```


### typedef GrainContainerType

```cpp
typedef std::map<size_t,std::shared_ptr<Grain<dim> > > model::Polycrystal< dim >::GrainContainerType;
```


## Public Functions Documentation

### function Polycrystal

```cpp
Polycrystal(
    const std::string & polyFile,
    const SimplicialMeshType & mesh_in
)
```


### function grain

```cpp
const std::shared_ptr< GrainType > & grain(
    const size_t & k
) const
```


### function grainBoundary

```cpp
const GrainBoundaryType & grainBoundary(
    const size_t & i,
    const size_t & j
) const
```


### function latticeVectorFromPosition

```cpp
LatticeVectorType latticeVectorFromPosition(
    const VectorDim & p,
    const Simplex< dim, dim > *const guess
) const
```


### function latticeVectorFromPosition

```cpp
LatticeVectorType latticeVectorFromPosition(
    const VectorDim & p
) const
```


### function reciprocalLatticeVectorFromPosition

```cpp
ReciprocalLatticeVectorType reciprocalLatticeVectorFromPosition(
    const VectorDim & p,
    const Simplex< dim, dim > *const guess
) const
```


### function reciprocalLatticeVectorFromPosition

```cpp
ReciprocalLatticeVectorType reciprocalLatticeVectorFromPosition(
    const VectorDim & p
) const
```


### function randomPoint

```cpp
VectorDim randomPoint() const
```


### function randomLatticePointInMesh

```cpp
std::pair< LatticeVector< dim >, int > randomLatticePointInMesh() const
```


## Public Attributes Documentation

### variable mesh

```cpp
const SimplicialMeshType & mesh;
```


### variable grains

```cpp
const std::map< size_t, std::shared_ptr< Grain< dim > > > grains;
```


### variable grainBoundaries

```cpp
const std::map< std::pair< size_t, size_t >, const GrainBoundaryType *const  > grainBoundaries;
```


### variable Omega

```cpp
const double Omega;
```


-------------------------------

Updated on 2026-08-04 at 20:08:53 +0000
