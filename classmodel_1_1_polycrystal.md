---
title: model::Polycrystal

---

# model::Polycrystal



 [More...](#detailed-description)


`#include <Polycrystal.h>`

Inherits from [model::PolycrystallineMaterialBase](Classes/structmodel_1_1_polycrystalline_material_base.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [SimplicialMesh](Classes/classmodel_1_1_simplicial_mesh.md)< dim > | **[SimplicialMeshType](Classes/classmodel_1_1_polycrystal.md#typedef-simplicialmeshtype)**  |
| typedef [MeshRegion](Classes/structmodel_1_1_mesh_region.md)< dim > | **[MeshRegionType](Classes/classmodel_1_1_polycrystal.md#typedef-meshregiontype)**  |
| typedef [MeshRegionObserver](Classes/structmodel_1_1_mesh_region_observer.md)< [MeshRegionType](Classes/classmodel_1_1_polycrystal.md#typedef-meshregiontype) > | **[MeshRegionObserverType](Classes/classmodel_1_1_polycrystal.md#typedef-meshregionobservertype)**  |
| typedef [LatticeVector](Classes/classmodel_1_1_lattice_vector.md)< dim > | **[LatticeVectorType](Classes/classmodel_1_1_polycrystal.md#typedef-latticevectortype)**  |
| typedef [ReciprocalLatticeVector](Classes/classmodel_1_1_reciprocal_lattice_vector.md)< dim > | **[ReciprocalLatticeVectorType](Classes/classmodel_1_1_polycrystal.md#typedef-reciprocallatticevectortype)**  |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](Classes/classmodel_1_1_polycrystal.md#typedef-vectordim)**  |
| typedef [Grain](Classes/classmodel_1_1_grain.md)< dim > | **[GrainType](Classes/classmodel_1_1_polycrystal.md#typedef-graintype)**  |
| typedef [GrainBoundary](Classes/classmodel_1_1_grain_boundary.md)< dim > | **[GrainBoundaryType](Classes/classmodel_1_1_polycrystal.md#typedef-grainboundarytype)**  |
| typedef std::map< size_t, std::shared_ptr< [Grain](Classes/classmodel_1_1_grain.md)< dim > > > | **[GrainContainerType](Classes/classmodel_1_1_polycrystal.md#typedef-graincontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Polycrystal](Classes/classmodel_1_1_polycrystal.md#function-polycrystal)**(const [std::string](Files/triangle_8cpp.md#variable-string) & polyFile, const [SimplicialMeshType](Classes/classmodel_1_1_polycrystal.md#typedef-simplicialmeshtype) & mesh_in) |
| const std::shared_ptr< [GrainType](Classes/classmodel_1_1_polycrystal.md#typedef-graintype) > & | **[grain](Classes/classmodel_1_1_polycrystal.md#function-grain)**(const size_t & k) const |
| const [GrainBoundaryType](Classes/classmodel_1_1_polycrystal.md#typedef-grainboundarytype) & | **[grainBoundary](Classes/classmodel_1_1_polycrystal.md#function-grainboundary)**(const size_t & i, const size_t & j) const |
| [LatticeVectorType](Classes/classmodel_1_1_polycrystal.md#typedef-latticevectortype) | **[latticeVectorFromPosition](Classes/classmodel_1_1_polycrystal.md#function-latticevectorfromposition)**(const [VectorDim](Classes/classmodel_1_1_polycrystal.md#typedef-vectordim) & p, const [Simplex](Classes/classmodel_1_1_simplex.md)< dim, dim > *const guess) const |
| [LatticeVectorType](Classes/classmodel_1_1_polycrystal.md#typedef-latticevectortype) | **[latticeVectorFromPosition](Classes/classmodel_1_1_polycrystal.md#function-latticevectorfromposition)**(const [VectorDim](Classes/classmodel_1_1_polycrystal.md#typedef-vectordim) & p) const |
| [ReciprocalLatticeVectorType](Classes/classmodel_1_1_polycrystal.md#typedef-reciprocallatticevectortype) | **[reciprocalLatticeVectorFromPosition](Classes/classmodel_1_1_polycrystal.md#function-reciprocallatticevectorfromposition)**(const [VectorDim](Classes/classmodel_1_1_polycrystal.md#typedef-vectordim) & p, const [Simplex](Classes/classmodel_1_1_simplex.md)< dim, dim > *const guess) const |
| [ReciprocalLatticeVectorType](Classes/classmodel_1_1_polycrystal.md#typedef-reciprocallatticevectortype) | **[reciprocalLatticeVectorFromPosition](Classes/classmodel_1_1_polycrystal.md#function-reciprocallatticevectorfromposition)**(const [VectorDim](Classes/classmodel_1_1_polycrystal.md#typedef-vectordim) & p) const |
| [VectorDim](Classes/classmodel_1_1_polycrystal.md#typedef-vectordim) | **[randomPoint](Classes/classmodel_1_1_polycrystal.md#function-randompoint)**() const |
| std::pair< [LatticeVector](Classes/classmodel_1_1_lattice_vector.md)< dim >, int > | **[randomLatticePointInMesh](Classes/classmodel_1_1_polycrystal.md#function-randomlatticepointinmesh)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [SimplicialMeshType](Classes/classmodel_1_1_polycrystal.md#typedef-simplicialmeshtype) & | **[mesh](Classes/classmodel_1_1_polycrystal.md#variable-mesh)**  |
| const std::map< size_t, std::shared_ptr< [Grain](Classes/classmodel_1_1_grain.md)< dim > > > | **[grains](Classes/classmodel_1_1_polycrystal.md#variable-grains)**  |
| const std::map< std::pair< size_t, size_t >, const [GrainBoundaryType](Classes/classmodel_1_1_polycrystal.md#typedef-grainboundarytype) *const  > | **[grainBoundaries](Classes/classmodel_1_1_polycrystal.md#variable-grainboundaries)**  |
| const double | **[Omega](Classes/classmodel_1_1_polycrystal.md#variable-omega)**  |

## Additional inherited members

**Public Functions inherited from [model::PolycrystallineMaterialBase](Classes/structmodel_1_1_polycrystalline_material_base.md)**

|                | Name           |
| -------------- | -------------- |
| const [std::string](Files/triangle_8cpp.md#variable-string) & | **[getMaterialFile](Classes/structmodel_1_1_polycrystalline_material_base.md#function-getmaterialfile)**(const [std::string](Files/triangle_8cpp.md#variable-string) & fileName) |
| | **[PolycrystallineMaterialBase](Classes/structmodel_1_1_polycrystalline_material_base.md#function-polycrystallinematerialbase)**(const [std::string](Files/triangle_8cpp.md#variable-string) & fileName, const double & absoluteTemperature) |
| bool | **[isEnabledPlane](Classes/structmodel_1_1_polycrystalline_material_base.md#function-isenabledplane)**(const [std::string](Files/triangle_8cpp.md#variable-string) & planeStr) const |
| bool | **[isEnabledSlipSystem](Classes/structmodel_1_1_polycrystalline_material_base.md#function-isenabledslipsystem)**(const [std::string](Files/triangle_8cpp.md#variable-string) & ssStr) const |

**Public Attributes inherited from [model::PolycrystallineMaterialBase](Classes/structmodel_1_1_polycrystalline_material_base.md)**

|                | Name           |
| -------------- | -------------- |
| constexpr double | **[kB_SI](Classes/structmodel_1_1_polycrystalline_material_base.md#variable-kb-si)**  |
| constexpr double | **[eV2J](Classes/structmodel_1_1_polycrystalline_material_base.md#variable-ev2j)**  |
| const [std::string](Files/triangle_8cpp.md#variable-string) | **[materialFile](Classes/structmodel_1_1_polycrystalline_material_base.md#variable-materialfile)**  |
| const [std::string](Files/triangle_8cpp.md#variable-string) | **[materialName](Classes/structmodel_1_1_polycrystalline_material_base.md#variable-materialname)**  |
| const [std::string](Files/triangle_8cpp.md#variable-string) | **[crystalStructure](Classes/structmodel_1_1_polycrystalline_material_base.md#variable-crystalstructure)**  |
| const int | **[atomsPerUnitCell](Classes/structmodel_1_1_polycrystalline_material_base.md#variable-atomsperunitcell)**  |
| const double | **[T](Classes/structmodel_1_1_polycrystalline_material_base.md#variable-t)**  |
| const double | **[Tm](Classes/structmodel_1_1_polycrystalline_material_base.md#variable-tm)**  |
| const double | **[mu0_SI](Classes/structmodel_1_1_polycrystalline_material_base.md#variable-mu0-si)**  |
| const double | **[mu1_SI](Classes/structmodel_1_1_polycrystalline_material_base.md#variable-mu1-si)**  |
| const double | **[mu_SI](Classes/structmodel_1_1_polycrystalline_material_base.md#variable-mu-si)**  |
| const double | **[nu](Classes/structmodel_1_1_polycrystalline_material_base.md#variable-nu)**  |
| const double | **[E_SI](Classes/structmodel_1_1_polycrystalline_material_base.md#variable-e-si)**  |
| const double | **[rho_SI](Classes/structmodel_1_1_polycrystalline_material_base.md#variable-rho-si)**  |
| const double | **[cs_SI](Classes/structmodel_1_1_polycrystalline_material_base.md#variable-cs-si)**  |
| const double | **[b_SI](Classes/structmodel_1_1_polycrystalline_material_base.md#variable-b-si)**  |
| const double | **[kB](Classes/structmodel_1_1_polycrystalline_material_base.md#variable-kb)**  |
| const double | **[mu](Classes/structmodel_1_1_polycrystalline_material_base.md#variable-mu)**  |
| const double | **[b](Classes/structmodel_1_1_polycrystalline_material_base.md#variable-b)**  |
| const double | **[cs](Classes/structmodel_1_1_polycrystalline_material_base.md#variable-cs)**  |
| const double | **[C1](Classes/structmodel_1_1_polycrystalline_material_base.md#variable-c1)**  |
| const double | **[C2](Classes/structmodel_1_1_polycrystalline_material_base.md#variable-c2)**  |
| const double | **[C3](Classes/structmodel_1_1_polycrystalline_material_base.md#variable-c3)**  |
| const double | **[C4](Classes/structmodel_1_1_polycrystalline_material_base.md#variable-c4)**  |
| const std::set< [std::string](Files/triangle_8cpp.md#variable-string) > | **[enabledSlipSystems](Classes/structmodel_1_1_polycrystalline_material_base.md#variable-enabledslipsystems)**  |
| const std::set< [std::string](Files/triangle_8cpp.md#variable-string) > | **[enabledSecondPhases](Classes/structmodel_1_1_polycrystalline_material_base.md#variable-enabledsecondphases)**  |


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

Updated on 2026-07-28 at 14:36:36 +0000