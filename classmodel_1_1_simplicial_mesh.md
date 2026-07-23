---
title: model::SimplicialMesh

---

# model::SimplicialMesh



 [More...](#detailed-description)


`#include <SimplicialMesh.h>`

Inherits from [model::SimplexObserver< _dim >](Classes/structmodel_1_1_simplex_observer.md), [model::MeshRegionObserver< MeshRegion< _dim > >](Classes/structmodel_1_1_mesh_region_observer.md), [model::SimplexReader< _dim >](Classes/structmodel_1_1_simplex_reader.md), std::map< SimplexTraits< _dim, _dim >::SimplexIDType, const Simplex< _dim, _dim > >, std::map< std::pair< size_t, size_t >, MeshRegionBoundary< _dim > >, [model::SimplexObserverRecursion< dim, dim >](Classes/structmodel_1_1_simplex_observer_recursion.md), [model::SimplexObserverBase< dim, order >](Classes/structmodel_1_1_simplex_observer_base.md), [model::SimplexReaderBase< dim >](Classes/structmodel_1_1_simplex_reader_base.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::map< typename [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< [dim](Classes/classmodel_1_1_simplicial_mesh.md#variable-dim), [dim](Classes/classmodel_1_1_simplicial_mesh.md#variable-dim) >::[SimplexIDType](Classes/structmodel_1_1_simplex_observer_base.md#typedef-simplexidtype), const [Simplex](Classes/classmodel_1_1_simplex.md)< [dim](Classes/classmodel_1_1_simplicial_mesh.md#variable-dim), [dim](Classes/classmodel_1_1_simplicial_mesh.md#variable-dim) > > | **[SimplexMapType](Classes/classmodel_1_1_simplicial_mesh.md#typedef-simplexmaptype)**  |
| typedef [IDreader](Classes/classmodel_1_1_i_dreader.md)< 1, [dim](Classes/classmodel_1_1_simplicial_mesh.md#variable-dim)+2, size_t > | **[ElementReaderType](Classes/classmodel_1_1_simplicial_mesh.md#typedef-elementreadertype)**  |
| typedef [MeshRegion](Classes/structmodel_1_1_mesh_region.md)< [dim](Classes/classmodel_1_1_simplicial_mesh.md#variable-dim) > | **[MeshRegionType](Classes/classmodel_1_1_simplicial_mesh.md#typedef-meshregiontype)**  |
| typedef [MeshRegionObserver](Classes/structmodel_1_1_mesh_region_observer.md)< [MeshRegionType](Classes/classmodel_1_1_simplicial_mesh.md#typedef-meshregiontype) > | **[MeshRegionObserverType](Classes/classmodel_1_1_simplicial_mesh.md#typedef-meshregionobservertype)**  |
| typedef [MeshRegionBoundary](Classes/structmodel_1_1_mesh_region_boundary.md)< [dim](Classes/classmodel_1_1_simplicial_mesh.md#variable-dim) > | **[MeshRegionBoundaryType](Classes/classmodel_1_1_simplicial_mesh.md#typedef-meshregionboundarytype)**  |
| typedef std::pair< size_t, size_t > | **[MeshRegionIDType](Classes/classmodel_1_1_simplicial_mesh.md#typedef-meshregionidtype)**  |
| typedef std::map< [MeshRegionIDType](Classes/classmodel_1_1_simplicial_mesh.md#typedef-meshregionidtype), [MeshRegionBoundaryType](Classes/classmodel_1_1_simplicial_mesh.md#typedef-meshregionboundarytype) > | **[MeshRegionBoundaryContainerType](Classes/classmodel_1_1_simplicial_mesh.md#typedef-meshregionboundarycontainertype)**  |
| typedef Eigen::Matrix< double, [dim](Classes/classmodel_1_1_simplicial_mesh.md#variable-dim), Eigen::Dynamic > | **[PeriodicBasisType](Classes/classmodel_1_1_simplicial_mesh.md#typedef-periodicbasistype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[SimplicialMesh](Classes/classmodel_1_1_simplicial_mesh.md#function-simplicialmesh)**() |
| | **[SimplicialMesh](Classes/classmodel_1_1_simplicial_mesh.md#function-simplicialmesh)**(const [std::string](Files/triangle_8cpp.md#variable-string) & meshFileName, const Eigen::Matrix< double, [dim](Classes/classmodel_1_1_simplicial_mesh.md#variable-dim), [dim](Classes/classmodel_1_1_simplicial_mesh.md#variable-dim) > & A, const Eigen::Matrix< double, [dim](Classes/classmodel_1_1_simplicial_mesh.md#variable-dim), 1 > & x0, const std::set< int > & periodicFaceIDs) |
| void | **[readMesh](Classes/classmodel_1_1_simplicial_mesh.md#function-readmesh)**(const [std::string](Files/triangle_8cpp.md#variable-string) & meshFileName, const Eigen::Matrix< double, [dim](Classes/classmodel_1_1_simplicial_mesh.md#variable-dim), [dim](Classes/classmodel_1_1_simplicial_mesh.md#variable-dim) > & A, const Eigen::Matrix< double, [dim](Classes/classmodel_1_1_simplicial_mesh.md#variable-dim), 1 > & x0, const std::set< int > & periodicFaceIDs) |
| const [SimplexMapType](Classes/structmodel_1_1_simplex_observer_base.md#typedef-simplexmaptype) & | **[simplices](Classes/classmodel_1_1_simplicial_mesh.md#function-simplices)**() const |
| [SimplexMapType](Classes/structmodel_1_1_simplex_observer_base.md#typedef-simplexmaptype) & | **[simplices](Classes/classmodel_1_1_simplicial_mesh.md#function-simplices)**() |
| void | **[updateRegions](Classes/classmodel_1_1_simplicial_mesh.md#function-updateregions)**() |
| void | **[updateRegionBoundaries](Classes/classmodel_1_1_simplicial_mesh.md#function-updateregionboundaries)**() |
| void | **[identifyParallelFaces](Classes/classmodel_1_1_simplicial_mesh.md#function-identifyparallelfaces)**(const std::set< int > & periodicFaceIDs) |
| Eigen::Matrix< double, [dim](Classes/classmodel_1_1_simplicial_mesh.md#variable-dim), Eigen::Dynamic > | **[periodicBasis](Classes/classmodel_1_1_simplicial_mesh.md#function-periodicbasis)**() const |
| void | **[insertSimplex](Classes/classmodel_1_1_simplicial_mesh.md#function-insertsimplex)**(const typename [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< [dim](Classes/classmodel_1_1_simplicial_mesh.md#variable-dim), [dim](Classes/classmodel_1_1_simplicial_mesh.md#variable-dim) >::[SimplexIDType](Classes/structmodel_1_1_simplex_observer_base.md#typedef-simplexidtype) & xIN, const int & regionID) |
| std::pair< bool, const [Simplex](Classes/classmodel_1_1_simplex.md)< _dim, _dim > * > | **[search](Classes/classmodel_1_1_simplicial_mesh.md#function-search)**(const Eigen::Matrix< double, [dim](Classes/classmodel_1_1_simplicial_mesh.md#variable-dim), 1 > & P) const |
| std::pair< bool, const [Simplex](Classes/classmodel_1_1_simplex.md)< _dim, _dim > * > | **[searchWithGuess](Classes/classmodel_1_1_simplicial_mesh.md#function-searchwithguess)**(const Eigen::Matrix< double, [dim](Classes/classmodel_1_1_simplicial_mesh.md#variable-dim), 1 > & P, const [Simplex](Classes/classmodel_1_1_simplex.md)< [dim](Classes/classmodel_1_1_simplicial_mesh.md#variable-dim), [dim](Classes/classmodel_1_1_simplicial_mesh.md#variable-dim) > *const guess) const |
| std::pair< bool, const [Simplex](Classes/classmodel_1_1_simplex.md)< _dim, _dim > * > | **[searchRegion](Classes/classmodel_1_1_simplicial_mesh.md#function-searchregion)**(const int & regionID, const Eigen::Matrix< double, [dim](Classes/classmodel_1_1_simplicial_mesh.md#variable-dim), 1 > & P) const |
| std::pair< bool, const [Simplex](Classes/classmodel_1_1_simplex.md)< _dim, _dim > * > | **[searchRegionWithGuess](Classes/classmodel_1_1_simplicial_mesh.md#function-searchregionwithguess)**(const Eigen::Matrix< double, [dim](Classes/classmodel_1_1_simplicial_mesh.md#variable-dim), 1 > & P, const [Simplex](Classes/classmodel_1_1_simplex.md)< [dim](Classes/classmodel_1_1_simplicial_mesh.md#variable-dim), [dim](Classes/classmodel_1_1_simplicial_mesh.md#variable-dim) > *const guess) const |
| std::pair< bool, const [Simplex](Classes/classmodel_1_1_simplex.md)< _dim, _dim > * > | **[searchWithGuess](Classes/classmodel_1_1_simplicial_mesh.md#function-searchwithguess)**(const bool & searchAllRegions, const Eigen::Matrix< double, [dim](Classes/classmodel_1_1_simplicial_mesh.md#variable-dim), 1 > & P, const [Simplex](Classes/classmodel_1_1_simplex.md)< [dim](Classes/classmodel_1_1_simplicial_mesh.md#variable-dim), [dim](Classes/classmodel_1_1_simplicial_mesh.md#variable-dim) > *const guess, std::set< const [Simplex](Classes/classmodel_1_1_simplex.md)< [dim](Classes/classmodel_1_1_simplicial_mesh.md#variable-dim), [dim](Classes/classmodel_1_1_simplicial_mesh.md#variable-dim) > * > & searchSet) const |
| void | **[checkSearch](Classes/classmodel_1_1_simplicial_mesh.md#function-checksearch)**(const bool & searchAllRegions, const Eigen::Matrix< double, [dim](Classes/classmodel_1_1_simplicial_mesh.md#variable-dim), 1 > & P, const [Simplex](Classes/classmodel_1_1_simplex.md)< [dim](Classes/classmodel_1_1_simplicial_mesh.md#variable-dim), [dim](Classes/classmodel_1_1_simplicial_mesh.md#variable-dim) > *const guess, const std::pair< bool, const [Simplex](Classes/classmodel_1_1_simplex.md)< [dim](Classes/classmodel_1_1_simplicial_mesh.md#variable-dim), [dim](Classes/classmodel_1_1_simplicial_mesh.md#variable-dim) > * > & lastSearched) const |
| std::pair< bool, const [Simplex](Classes/classmodel_1_1_simplex.md)< _dim, _dim > * > | **[isStrictlyInsideMesh](Classes/classmodel_1_1_simplicial_mesh.md#function-isstrictlyinsidemesh)**(const Eigen::Matrix< double, [dim](Classes/classmodel_1_1_simplicial_mesh.md#variable-dim), 1 > & P, const [Simplex](Classes/classmodel_1_1_simplex.md)< [dim](Classes/classmodel_1_1_simplicial_mesh.md#variable-dim), [dim](Classes/classmodel_1_1_simplicial_mesh.md#variable-dim) > *const guess, const double & tol) const |
| std::pair< bool, const [Simplex](Classes/classmodel_1_1_simplex.md)< _dim, _dim > * > | **[isOnMeshBoundary](Classes/classmodel_1_1_simplicial_mesh.md#function-isonmeshboundary)**(const Eigen::Matrix< double, [dim](Classes/classmodel_1_1_simplicial_mesh.md#variable-dim), 1 > & P, const [Simplex](Classes/classmodel_1_1_simplex.md)< [dim](Classes/classmodel_1_1_simplicial_mesh.md#variable-dim), [dim](Classes/classmodel_1_1_simplicial_mesh.md#variable-dim) > *const guess, const double & tol) const |
| const Eigen::Matrix< double, _dim, 1 > & | **[xMin](Classes/classmodel_1_1_simplicial_mesh.md#function-xmin)**() const |
| const double & | **[xMin](Classes/classmodel_1_1_simplicial_mesh.md#function-xmin)**(const int & k) const |
| const Eigen::Matrix< double, _dim, 1 > & | **[xMax](Classes/classmodel_1_1_simplicial_mesh.md#function-xmax)**() const |
| const double & | **[xMax](Classes/classmodel_1_1_simplicial_mesh.md#function-xmax)**(const int & k) const |
| const Eigen::Matrix< double, _dim, 1 > & | **[xCenter](Classes/classmodel_1_1_simplicial_mesh.md#function-xcenter)**() const |
| const double & | **[volume](Classes/classmodel_1_1_simplicial_mesh.md#function-volume)**() const |
| const [MeshRegionBoundaryContainerType](Classes/classmodel_1_1_simplicial_mesh.md#typedef-meshregionboundarycontainertype) & | **[regionBoundaries](Classes/classmodel_1_1_simplicial_mesh.md#function-regionboundaries)**() const |
| [MeshRegionBoundaryContainerType](Classes/classmodel_1_1_simplicial_mesh.md#typedef-meshregionboundarycontainertype) & | **[regionBoundaries](Classes/classmodel_1_1_simplicial_mesh.md#function-regionboundaries)**() |
| const [MeshRegionBoundaryType](Classes/classmodel_1_1_simplicial_mesh.md#typedef-meshregionboundarytype) & | **[regionBoundary](Classes/classmodel_1_1_simplicial_mesh.md#function-regionboundary)**(const int & i, const int & j) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dim](Classes/classmodel_1_1_simplicial_mesh.md#variable-dim)**  |

## Additional inherited members

**Public Functions inherited from [model::SimplexObserver< _dim >](Classes/structmodel_1_1_simplex_observer.md)**

|                | Name           |
| -------------- | -------------- |
| template <short int o\> <br>[SimplexObserverBase](Classes/structmodel_1_1_simplex_observer_base.md)< dim, o > & | **[observer](Classes/structmodel_1_1_simplex_observer.md#function-observer)**() |
| template <short int o\> <br>const [SimplexObserverBase](Classes/structmodel_1_1_simplex_observer_base.md)< dim, o > & | **[observer](Classes/structmodel_1_1_simplex_observer.md#function-observer)**() const |
| void | **[info](Classes/structmodel_1_1_simplex_observer.md#function-info)**() const |

**Public Types inherited from [model::MeshRegionObserver< MeshRegion< _dim > >](Classes/structmodel_1_1_mesh_region_observer.md)**

|                | Name           |
| -------------- | -------------- |
| typedef RegionType::SimplexType | **[SimplexType](Classes/structmodel_1_1_mesh_region_observer.md#typedef-simplextype)**  |
| typedef std::map< size_t, RegionType *const  > | **[RegionMapType](Classes/structmodel_1_1_mesh_region_observer.md#typedef-regionmaptype)**  |
| typedef std::shared_ptr< RegionType > | **[SharedPtrType](Classes/structmodel_1_1_mesh_region_observer.md#typedef-sharedptrtype)**  |

**Public Functions inherited from [model::MeshRegionObserver< MeshRegion< _dim > >](Classes/structmodel_1_1_mesh_region_observer.md)**

|                | Name           |
| -------------- | -------------- |
| const [RegionMapType](Classes/structmodel_1_1_mesh_region_observer.md#typedef-regionmaptype) & | **[regions](Classes/structmodel_1_1_mesh_region_observer.md#function-regions)**() const |
| [RegionMapType](Classes/structmodel_1_1_mesh_region_observer.md#typedef-regionmaptype) & | **[regions](Classes/structmodel_1_1_mesh_region_observer.md#function-regions)**() |
| RegionType * | **[region](Classes/structmodel_1_1_mesh_region_observer.md#function-region)**(const size_t & k) |
| const RegionType * | **[region](Classes/structmodel_1_1_mesh_region_observer.md#function-region)**(const size_t & k) const |
| [SharedPtrType](Classes/structmodel_1_1_mesh_region_observer.md#typedef-sharedptrtype) | **[getSharedRegion](Classes/structmodel_1_1_mesh_region_observer.md#function-getsharedregion)**(const size_t & k) |

**Public Functions inherited from [model::SimplexReader< _dim >](Classes/structmodel_1_1_simplex_reader.md)**

|                | Name           |
| -------------- | -------------- |
| void | **[read](Classes/structmodel_1_1_simplex_reader.md#function-read)**(const int & meshID) |

**Public Functions inherited from [model::SimplexObserverRecursion< dim, dim >](Classes/structmodel_1_1_simplex_observer_recursion.md)**

|                | Name           |
| -------------- | -------------- |
| void | **[info](Classes/structmodel_1_1_simplex_observer_recursion.md#function-info)**() const |

**Public Types inherited from [model::SimplexObserverBase< dim, order >](Classes/structmodel_1_1_simplex_observer_base.md)**

|                | Name           |
| -------------- | -------------- |
| typedef [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< dim, [order](Files/triangle_8cpp.md#variable-order) >::[SimplexIDType](Classes/structmodel_1_1_simplex_observer_base.md#typedef-simplexidtype) | **[SimplexIDType](Classes/structmodel_1_1_simplex_observer_base.md#typedef-simplexidtype)**  |
| typedef [Simplex](Classes/classmodel_1_1_simplex.md)< dim, [order](Files/triangle_8cpp.md#variable-order) > | **[SimplexType](Classes/structmodel_1_1_simplex_observer_base.md#typedef-simplextype)**  |
| typedef SimplexMapType::const_iterator | **[const_iterator](Classes/structmodel_1_1_simplex_observer_base.md#typedef-const-iterator)**  |
| typedef SimplexMapType::iterator | **[iterator](Classes/structmodel_1_1_simplex_observer_base.md#typedef-iterator)**  |
| typedef std::shared_ptr< [SimplexType](Classes/structmodel_1_1_simplex_observer_base.md#typedef-simplextype) > | **[SharedPtrType](Classes/structmodel_1_1_simplex_observer_base.md#typedef-sharedptrtype)**  |

**Public Functions inherited from [model::SimplexObserverBase< dim, order >](Classes/structmodel_1_1_simplex_observer_base.md)**

|                | Name           |
| -------------- | -------------- |
| [SharedPtrType](Classes/structmodel_1_1_simplex_observer_base.md#typedef-sharedptrtype) | **[sharedSimplex](Classes/structmodel_1_1_simplex_observer_base.md#function-sharedsimplex)**([SimplicialMesh](Classes/classmodel_1_1_simplicial_mesh.md)< dim > *const mesh, const [SimplexIDType](Classes/structmodel_1_1_simplex_observer_base.md#typedef-simplexidtype) & xID) |
| const [SimplexType](Classes/structmodel_1_1_simplex_observer_base.md#typedef-simplextype) & | **[simplex](Classes/structmodel_1_1_simplex_observer_base.md#function-simplex)**(const [SimplexIDType](Classes/structmodel_1_1_simplex_observer_base.md#typedef-simplexidtype) & xID) const |
| std::array< std::shared_ptr< [Simplex](Classes/classmodel_1_1_simplex.md)< dim, [order](Files/triangle_8cpp.md#variable-order)-1 > >, [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< dim, [order](Files/triangle_8cpp.md#variable-order) >::nFaces > | **[faces](Classes/structmodel_1_1_simplex_observer_base.md#function-faces)**([SimplicialMesh](Classes/classmodel_1_1_simplicial_mesh.md)< dim > *const mesh, const [SimplexIDType](Classes/structmodel_1_1_simplex_observer_base.md#typedef-simplexidtype) & xID) |
| void | **[removeSimplex](Classes/structmodel_1_1_simplex_observer_base.md#function-removesimplex)**(const [Simplex](Classes/classmodel_1_1_simplex.md)< dim, [order](Files/triangle_8cpp.md#variable-order) > & s) |

**Public Types inherited from [model::SimplexReaderBase< dim >](Classes/structmodel_1_1_simplex_reader_base.md)**

|                | Name           |
| -------------- | -------------- |
| typedef std::map< size_t, Eigen::Matrix< double, dim, 1 > > | **[NodeContainerType](Classes/structmodel_1_1_simplex_reader_base.md#typedef-nodecontainertype)**  |
| typedef std::map< size_t, std::pair< typename [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< dim, dim >::SimplexIDType, size_t > > | **[ElementContainerType](Classes/structmodel_1_1_simplex_reader_base.md#typedef-elementcontainertype)**  |

**Public Functions inherited from [model::SimplexReaderBase< dim >](Classes/structmodel_1_1_simplex_reader_base.md)**

|                | Name           |
| -------------- | -------------- |
| const [NodeContainerType](Classes/structmodel_1_1_simplex_reader_base.md#typedef-nodecontainertype) & | **[nodes](Classes/structmodel_1_1_simplex_reader_base.md#function-nodes)**() const |
| [NodeContainerType](Classes/structmodel_1_1_simplex_reader_base.md#typedef-nodecontainertype) & | **[nodes](Classes/structmodel_1_1_simplex_reader_base.md#function-nodes)**() |
| const [ElementContainerType](Classes/structmodel_1_1_simplex_reader_base.md#typedef-elementcontainertype) & | **[elements](Classes/structmodel_1_1_simplex_reader_base.md#function-elements)**() const |
| [ElementContainerType](Classes/structmodel_1_1_simplex_reader_base.md#typedef-elementcontainertype) & | **[elements](Classes/structmodel_1_1_simplex_reader_base.md#function-elements)**() |
| void | **[clear](Classes/structmodel_1_1_simplex_reader_base.md#function-clear)**() |
| [SimplexReaderBase](Classes/structmodel_1_1_simplex_reader_base.md)< dim > & | **[simplexReader](Classes/structmodel_1_1_simplex_reader_base.md#function-simplexreader)**() |
| const [SimplexReaderBase](Classes/structmodel_1_1_simplex_reader_base.md)< dim > & | **[simplexReader](Classes/structmodel_1_1_simplex_reader_base.md#function-simplexreader)**() const |
| const Eigen::Matrix< double, dim, 1 > & | **[get_P0](Classes/structmodel_1_1_simplex_reader_base.md#function-get-p0)**(const typename [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< dim, 0 >::SimplexIDType & xID) |


## Detailed Description

```cpp
template <int _dim>
class model::SimplicialMesh;
```

## Public Types Documentation

### typedef SimplexMapType

```cpp
typedef std::map<typename SimplexTraits<dim,dim>::SimplexIDType, const Simplex<dim,dim> > model::SimplicialMesh< _dim >::SimplexMapType;
```


### typedef ElementReaderType

```cpp
typedef IDreader<1,dim+2,size_t> model::SimplicialMesh< _dim >::ElementReaderType;
```


### typedef MeshRegionType

```cpp
typedef MeshRegion<dim> model::SimplicialMesh< _dim >::MeshRegionType;
```


### typedef MeshRegionObserverType

```cpp
typedef MeshRegionObserver<MeshRegionType> model::SimplicialMesh< _dim >::MeshRegionObserverType;
```


### typedef MeshRegionBoundaryType

```cpp
typedef MeshRegionBoundary<dim> model::SimplicialMesh< _dim >::MeshRegionBoundaryType;
```


### typedef MeshRegionIDType

```cpp
typedef std::pair<size_t,size_t> model::SimplicialMesh< _dim >::MeshRegionIDType;
```


### typedef MeshRegionBoundaryContainerType

```cpp
typedef std::map<MeshRegionIDType,MeshRegionBoundaryType> model::SimplicialMesh< _dim >::MeshRegionBoundaryContainerType;
```


### typedef PeriodicBasisType

```cpp
typedef Eigen::Matrix<double,dim,Eigen::Dynamic> model::SimplicialMesh< _dim >::PeriodicBasisType;
```


## Public Functions Documentation

### function SimplicialMesh

```cpp
SimplicialMesh()
```


### function SimplicialMesh

```cpp
SimplicialMesh(
    const std::string & meshFileName,
    const Eigen::Matrix< double, dim, dim > & A,
    const Eigen::Matrix< double, dim, 1 > & x0,
    const std::set< int > & periodicFaceIDs
)
```


### function readMesh

```cpp
void readMesh(
    const std::string & meshFileName,
    const Eigen::Matrix< double, dim, dim > & A,
    const Eigen::Matrix< double, dim, 1 > & x0,
    const std::set< int > & periodicFaceIDs
)
```


### function simplices

```cpp
const SimplexMapType & simplices() const
```


### function simplices

```cpp
SimplexMapType & simplices()
```


### function updateRegions

```cpp
void updateRegions()
```


### function updateRegionBoundaries

```cpp
void updateRegionBoundaries()
```


### function identifyParallelFaces

```cpp
void identifyParallelFaces(
    const std::set< int > & periodicFaceIDs
)
```


### function periodicBasis

```cpp
Eigen::Matrix< double, dim, Eigen::Dynamic > periodicBasis() const
```


### function insertSimplex

```cpp
void insertSimplex(
    const typename SimplexTraits< dim, dim >::SimplexIDType & xIN,
    const int & regionID
)
```


xINthe (unsorted) array of mesh node IDs defining a simplex Inserts a Simplex<dim> into the mesh, with ID equal to the sorted array xIN.


### function search

```cpp
std::pair< bool, const Simplex< _dim, _dim > * > search(
    const Eigen::Matrix< double, dim, 1 > & P
) const
```


Pposition to search for 

a pair, where: -pair.first is a boolean indicating whether the search succesfully found a [Simplex<dim,dim>](Classes/classmodel_1_1_simplex_3_01dim_00_01dim_01_4.md) which includes P. -pair.second is a pointer to the last [Simplex<dim,dim>](Classes/classmodel_1_1_simplex_3_01dim_00_01dim_01_4.md) searched.


By default the search starts at this->begin()->second


### function searchWithGuess

```cpp
std::pair< bool, const Simplex< _dim, _dim > * > searchWithGuess(
    const Eigen::Matrix< double, dim, 1 > & P,
    const Simplex< dim, dim > *const guess
) const
```


Pposition to search for 

guessSimplex* where the search starts 

a pair, where: -pair.first is a boolean indicating whether the search succesfully found a [Simplex<dim,dim>](Classes/classmodel_1_1_simplex_3_01dim_00_01dim_01_4.md) which includes P. -pair.second is a pointer to the last [Simplex<dim,dim>](Classes/classmodel_1_1_simplex_3_01dim_00_01dim_01_4.md) searched.


### function searchRegion

```cpp
std::pair< bool, const Simplex< _dim, _dim > * > searchRegion(
    const int & regionID,
    const Eigen::Matrix< double, dim, 1 > & P
) const
```


Pposition to search for 

a pair, where: -pair.first is a boolean indicating whether the search succesfully found a [Simplex<dim,dim>](Classes/classmodel_1_1_simplex_3_01dim_00_01dim_01_4.md) which includes P. -pair.second is a pointer to the last [Simplex<dim,dim>](Classes/classmodel_1_1_simplex_3_01dim_00_01dim_01_4.md) searched.


By default the search starts at this->begin()->second


### function searchRegionWithGuess

```cpp
std::pair< bool, const Simplex< _dim, _dim > * > searchRegionWithGuess(
    const Eigen::Matrix< double, dim, 1 > & P,
    const Simplex< dim, dim > *const guess
) const
```


Pposition to search for 

guessSimplex* where the search starts 

a pair, where: -pair.first is a boolean indicating whether the search succesfully found a [Simplex<dim,dim>](Classes/classmodel_1_1_simplex_3_01dim_00_01dim_01_4.md) which includes P. -pair.second is a pointer to the last [Simplex<dim,dim>](Classes/classmodel_1_1_simplex_3_01dim_00_01dim_01_4.md) searched.


### function searchWithGuess

```cpp
std::pair< bool, const Simplex< _dim, _dim > * > searchWithGuess(
    const bool & searchAllRegions,
    const Eigen::Matrix< double, dim, 1 > & P,
    const Simplex< dim, dim > *const guess,
    std::set< const Simplex< dim, dim > * > & searchSet
) const
```


Pposition to search for 

guessSimplex* where the search starts. If searchAllRegions=false, only the region of guess is searched 

a pair, where: -pair.first is a boolean indicating whether the search succesfully found a [Simplex<dim,dim>](Classes/classmodel_1_1_simplex_3_01dim_00_01dim_01_4.md) which includes P. -pair.second is a pointer to the last [Simplex<dim,dim>](Classes/classmodel_1_1_simplex_3_01dim_00_01dim_01_4.md) searched.


### function checkSearch

```cpp
void checkSearch(
    const bool & searchAllRegions,
    const Eigen::Matrix< double, dim, 1 > & P,
    const Simplex< dim, dim > *const guess,
    const std::pair< bool, const Simplex< dim, dim > * > & lastSearched
) const
```


### function isStrictlyInsideMesh

```cpp
std::pair< bool, const Simplex< _dim, _dim > * > isStrictlyInsideMesh(
    const Eigen::Matrix< double, dim, 1 > & P,
    const Simplex< dim, dim > *const guess,
    const double & tol
) const
```


### function isOnMeshBoundary

```cpp
std::pair< bool, const Simplex< _dim, _dim > * > isOnMeshBoundary(
    const Eigen::Matrix< double, dim, 1 > & P,
    const Simplex< dim, dim > *const guess,
    const double & tol
) const
```


### function xMin

```cpp
const Eigen::Matrix< double, _dim, 1 > & xMin() const
```


### function xMin

```cpp
const double & xMin(
    const int & k
) const
```


### function xMax

```cpp
const Eigen::Matrix< double, _dim, 1 > & xMax() const
```


### function xMax

```cpp
const double & xMax(
    const int & k
) const
```


### function xCenter

```cpp
const Eigen::Matrix< double, _dim, 1 > & xCenter() const
```


### function volume

```cpp
const double & volume() const
```


### function regionBoundaries

```cpp
const MeshRegionBoundaryContainerType & regionBoundaries() const
```


### function regionBoundaries

```cpp
MeshRegionBoundaryContainerType & regionBoundaries()
```


### function regionBoundary

```cpp
const MeshRegionBoundaryType & regionBoundary(
    const int & i,
    const int & j
) const
```


## Public Attributes Documentation

### variable dim

```cpp
static constexpr int dim =_dim;
```


-------------------------------

Updated on 2026-07-23 at 17:38:51 +0000