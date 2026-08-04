---

![Diagram](images/classmodel_1_1_simplicial_mesh__inherit__graph.jpg)
title: model::SimplicialMesh

---

# model::SimplicialMesh



 [More...](#detailed-description)


`#include <SimplicialMesh.h>`

Inherits from [model::SimplexObserver< _dim >](structmodel_1_1_simplex_observer), [model::MeshRegionObserver< MeshRegion< _dim > >](structmodel_1_1_mesh_region_observer), [model::SimplexReader< _dim >](structmodel_1_1_simplex_reader), std::map< SimplexTraits< _dim, _dim >::SimplexIDType, const Simplex< _dim, _dim > >, std::map< std::pair< size_t, size_t >, MeshRegionBoundary< _dim > >, [model::SimplexObserverRecursion< dim, dim >](structmodel_1_1_simplex_observer_recursion), [model::SimplexObserverBase< dim, order >](structmodel_1_1_simplex_observer_base), [model::SimplexReaderBase< dim >](structmodel_1_1_simplex_reader_base)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::map< typename [SimplexTraits](structmodel_1_1_simplex_traits)< [dim](classmodel_1_1_simplicial_mesh#variable-dim), [dim](classmodel_1_1_simplicial_mesh#variable-dim) >::[SimplexIDType](structmodel_1_1_simplex_observer_base#typedef-simplexidtype), const [Simplex](classmodel_1_1_simplex)< [dim](classmodel_1_1_simplicial_mesh#variable-dim), [dim](classmodel_1_1_simplicial_mesh#variable-dim) > > | **[SimplexMapType](classmodel_1_1_simplicial_mesh#typedef-simplexmaptype)**  |
| typedef [IDreader](classmodel_1_1_i_dreader)< 1, [dim](classmodel_1_1_simplicial_mesh#variable-dim)+2, size_t > | **[ElementReaderType](classmodel_1_1_simplicial_mesh#typedef-elementreadertype)**  |
| typedef [MeshRegion](structmodel_1_1_mesh_region)< [dim](classmodel_1_1_simplicial_mesh#variable-dim) > | **[MeshRegionType](classmodel_1_1_simplicial_mesh#typedef-meshregiontype)**  |
| typedef [MeshRegionObserver](structmodel_1_1_mesh_region_observer)< [MeshRegionType](classmodel_1_1_simplicial_mesh#typedef-meshregiontype) > | **[MeshRegionObserverType](classmodel_1_1_simplicial_mesh#typedef-meshregionobservertype)**  |
| typedef [MeshRegionBoundary](structmodel_1_1_mesh_region_boundary)< [dim](classmodel_1_1_simplicial_mesh#variable-dim) > | **[MeshRegionBoundaryType](classmodel_1_1_simplicial_mesh#typedef-meshregionboundarytype)**  |
| typedef std::pair< size_t, size_t > | **[MeshRegionIDType](classmodel_1_1_simplicial_mesh#typedef-meshregionidtype)**  |
| typedef std::map< [MeshRegionIDType](classmodel_1_1_simplicial_mesh#typedef-meshregionidtype), [MeshRegionBoundaryType](classmodel_1_1_simplicial_mesh#typedef-meshregionboundarytype) > | **[MeshRegionBoundaryContainerType](classmodel_1_1_simplicial_mesh#typedef-meshregionboundarycontainertype)**  |
| typedef Eigen::Matrix< double, [dim](classmodel_1_1_simplicial_mesh#variable-dim), Eigen::Dynamic > | **[PeriodicBasisType](classmodel_1_1_simplicial_mesh#typedef-periodicbasistype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[SimplicialMesh](classmodel_1_1_simplicial_mesh#function-simplicialmesh)**() |
| | **[SimplicialMesh](classmodel_1_1_simplicial_mesh#function-simplicialmesh)**(const [std::string](triangle_8cpp#variable-string) & meshFileName, const Eigen::Matrix< double, [dim](classmodel_1_1_simplicial_mesh#variable-dim), [dim](classmodel_1_1_simplicial_mesh#variable-dim) > & A, const Eigen::Matrix< double, [dim](classmodel_1_1_simplicial_mesh#variable-dim), 1 > & x0, const std::set< int > & periodicFaceIDs) |
| void | **[readMesh](classmodel_1_1_simplicial_mesh#function-readmesh)**(const [std::string](triangle_8cpp#variable-string) & meshFileName, const Eigen::Matrix< double, [dim](classmodel_1_1_simplicial_mesh#variable-dim), [dim](classmodel_1_1_simplicial_mesh#variable-dim) > & A, const Eigen::Matrix< double, [dim](classmodel_1_1_simplicial_mesh#variable-dim), 1 > & x0, const std::set< int > & periodicFaceIDs) |
| const [SimplexMapType](structmodel_1_1_simplex_observer_base#typedef-simplexmaptype) & | **[simplices](classmodel_1_1_simplicial_mesh#function-simplices)**() const |
| [SimplexMapType](structmodel_1_1_simplex_observer_base#typedef-simplexmaptype) & | **[simplices](classmodel_1_1_simplicial_mesh#function-simplices)**() |
| void | **[updateRegions](classmodel_1_1_simplicial_mesh#function-updateregions)**() |
| void | **[updateRegionBoundaries](classmodel_1_1_simplicial_mesh#function-updateregionboundaries)**() |
| void | **[identifyParallelFaces](classmodel_1_1_simplicial_mesh#function-identifyparallelfaces)**(const std::set< int > & periodicFaceIDs) |
| Eigen::Matrix< double, [dim](classmodel_1_1_simplicial_mesh#variable-dim), Eigen::Dynamic > | **[periodicBasis](classmodel_1_1_simplicial_mesh#function-periodicbasis)**() const |
| void | **[insertSimplex](classmodel_1_1_simplicial_mesh#function-insertsimplex)**(const typename [SimplexTraits](structmodel_1_1_simplex_traits)< [dim](classmodel_1_1_simplicial_mesh#variable-dim), [dim](classmodel_1_1_simplicial_mesh#variable-dim) >::[SimplexIDType](structmodel_1_1_simplex_observer_base#typedef-simplexidtype) & xIN, const int & regionID) |
| std::pair< bool, const [Simplex](classmodel_1_1_simplex)< _dim, _dim > * > | **[search](classmodel_1_1_simplicial_mesh#function-search)**(const Eigen::Matrix< double, [dim](classmodel_1_1_simplicial_mesh#variable-dim), 1 > & P) const |
| std::pair< bool, const [Simplex](classmodel_1_1_simplex)< _dim, _dim > * > | **[searchWithGuess](classmodel_1_1_simplicial_mesh#function-searchwithguess)**(const Eigen::Matrix< double, [dim](classmodel_1_1_simplicial_mesh#variable-dim), 1 > & P, const [Simplex](classmodel_1_1_simplex)< [dim](classmodel_1_1_simplicial_mesh#variable-dim), [dim](classmodel_1_1_simplicial_mesh#variable-dim) > *const guess) const |
| std::pair< bool, const [Simplex](classmodel_1_1_simplex)< _dim, _dim > * > | **[searchRegion](classmodel_1_1_simplicial_mesh#function-searchregion)**(const int & regionID, const Eigen::Matrix< double, [dim](classmodel_1_1_simplicial_mesh#variable-dim), 1 > & P) const |
| std::pair< bool, const [Simplex](classmodel_1_1_simplex)< _dim, _dim > * > | **[searchRegionWithGuess](classmodel_1_1_simplicial_mesh#function-searchregionwithguess)**(const Eigen::Matrix< double, [dim](classmodel_1_1_simplicial_mesh#variable-dim), 1 > & P, const [Simplex](classmodel_1_1_simplex)< [dim](classmodel_1_1_simplicial_mesh#variable-dim), [dim](classmodel_1_1_simplicial_mesh#variable-dim) > *const guess) const |
| std::pair< bool, const [Simplex](classmodel_1_1_simplex)< _dim, _dim > * > | **[searchWithGuess](classmodel_1_1_simplicial_mesh#function-searchwithguess)**(const bool & searchAllRegions, const Eigen::Matrix< double, [dim](classmodel_1_1_simplicial_mesh#variable-dim), 1 > & P, const [Simplex](classmodel_1_1_simplex)< [dim](classmodel_1_1_simplicial_mesh#variable-dim), [dim](classmodel_1_1_simplicial_mesh#variable-dim) > *const guess, std::set< const [Simplex](classmodel_1_1_simplex)< [dim](classmodel_1_1_simplicial_mesh#variable-dim), [dim](classmodel_1_1_simplicial_mesh#variable-dim) > * > & searchSet) const |
| void | **[checkSearch](classmodel_1_1_simplicial_mesh#function-checksearch)**(const bool & searchAllRegions, const Eigen::Matrix< double, [dim](classmodel_1_1_simplicial_mesh#variable-dim), 1 > & P, const [Simplex](classmodel_1_1_simplex)< [dim](classmodel_1_1_simplicial_mesh#variable-dim), [dim](classmodel_1_1_simplicial_mesh#variable-dim) > *const guess, const std::pair< bool, const [Simplex](classmodel_1_1_simplex)< [dim](classmodel_1_1_simplicial_mesh#variable-dim), [dim](classmodel_1_1_simplicial_mesh#variable-dim) > * > & lastSearched) const |
| std::pair< bool, const [Simplex](classmodel_1_1_simplex)< _dim, _dim > * > | **[isStrictlyInsideMesh](classmodel_1_1_simplicial_mesh#function-isstrictlyinsidemesh)**(const Eigen::Matrix< double, [dim](classmodel_1_1_simplicial_mesh#variable-dim), 1 > & P, const [Simplex](classmodel_1_1_simplex)< [dim](classmodel_1_1_simplicial_mesh#variable-dim), [dim](classmodel_1_1_simplicial_mesh#variable-dim) > *const guess, const double & tol) const |
| std::pair< bool, const [Simplex](classmodel_1_1_simplex)< _dim, _dim > * > | **[isOnMeshBoundary](classmodel_1_1_simplicial_mesh#function-isonmeshboundary)**(const Eigen::Matrix< double, [dim](classmodel_1_1_simplicial_mesh#variable-dim), 1 > & P, const [Simplex](classmodel_1_1_simplex)< [dim](classmodel_1_1_simplicial_mesh#variable-dim), [dim](classmodel_1_1_simplicial_mesh#variable-dim) > *const guess, const double & tol) const |
| const Eigen::Matrix< double, _dim, 1 > & | **[xMin](classmodel_1_1_simplicial_mesh#function-xmin)**() const |
| const double & | **[xMin](classmodel_1_1_simplicial_mesh#function-xmin)**(const int & k) const |
| const Eigen::Matrix< double, _dim, 1 > & | **[xMax](classmodel_1_1_simplicial_mesh#function-xmax)**() const |
| const double & | **[xMax](classmodel_1_1_simplicial_mesh#function-xmax)**(const int & k) const |
| const Eigen::Matrix< double, _dim, 1 > & | **[xCenter](classmodel_1_1_simplicial_mesh#function-xcenter)**() const |
| const double & | **[volume](classmodel_1_1_simplicial_mesh#function-volume)**() const |
| const [MeshRegionBoundaryContainerType](classmodel_1_1_simplicial_mesh#typedef-meshregionboundarycontainertype) & | **[regionBoundaries](classmodel_1_1_simplicial_mesh#function-regionboundaries)**() const |
| [MeshRegionBoundaryContainerType](classmodel_1_1_simplicial_mesh#typedef-meshregionboundarycontainertype) & | **[regionBoundaries](classmodel_1_1_simplicial_mesh#function-regionboundaries)**() |
| const [MeshRegionBoundaryType](classmodel_1_1_simplicial_mesh#typedef-meshregionboundarytype) & | **[regionBoundary](classmodel_1_1_simplicial_mesh#function-regionboundary)**(const int & i, const int & j) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dim](classmodel_1_1_simplicial_mesh#variable-dim)**  |

## Additional inherited members

**Public Functions inherited from [model::SimplexObserver< _dim >](structmodel_1_1_simplex_observer)**

|                | Name           |
| -------------- | -------------- |
| template <short int o\> <br>[SimplexObserverBase](structmodel_1_1_simplex_observer_base)< dim, o > & | **[observer](structmodel_1_1_simplex_observer#function-observer)**() |
| template <short int o\> <br>const [SimplexObserverBase](structmodel_1_1_simplex_observer_base)< dim, o > & | **[observer](structmodel_1_1_simplex_observer#function-observer)**() const |
| void | **[info](structmodel_1_1_simplex_observer#function-info)**() const |

**Public Types inherited from [model::MeshRegionObserver< MeshRegion< _dim > >](structmodel_1_1_mesh_region_observer)**

|                | Name           |
| -------------- | -------------- |
| typedef RegionType::SimplexType | **[SimplexType](structmodel_1_1_mesh_region_observer#typedef-simplextype)**  |
| typedef std::map< size_t, RegionType *const  > | **[RegionMapType](structmodel_1_1_mesh_region_observer#typedef-regionmaptype)**  |
| typedef std::shared_ptr< RegionType > | **[SharedPtrType](structmodel_1_1_mesh_region_observer#typedef-sharedptrtype)**  |

**Public Functions inherited from [model::MeshRegionObserver< MeshRegion< _dim > >](structmodel_1_1_mesh_region_observer)**

|                | Name           |
| -------------- | -------------- |
| const [RegionMapType](structmodel_1_1_mesh_region_observer#typedef-regionmaptype) & | **[regions](structmodel_1_1_mesh_region_observer#function-regions)**() const |
| [RegionMapType](structmodel_1_1_mesh_region_observer#typedef-regionmaptype) & | **[regions](structmodel_1_1_mesh_region_observer#function-regions)**() |
| RegionType * | **[region](structmodel_1_1_mesh_region_observer#function-region)**(const size_t & k) |
| const RegionType * | **[region](structmodel_1_1_mesh_region_observer#function-region)**(const size_t & k) const |
| [SharedPtrType](structmodel_1_1_mesh_region_observer#typedef-sharedptrtype) | **[getSharedRegion](structmodel_1_1_mesh_region_observer#function-getsharedregion)**(const size_t & k) |

**Public Functions inherited from [model::SimplexReader< _dim >](structmodel_1_1_simplex_reader)**

|                | Name           |
| -------------- | -------------- |
| void | **[read](structmodel_1_1_simplex_reader#function-read)**(const int & meshID) |

**Public Functions inherited from [model::SimplexObserverRecursion< dim, dim >](structmodel_1_1_simplex_observer_recursion)**

|                | Name           |
| -------------- | -------------- |
| void | **[info](structmodel_1_1_simplex_observer_recursion#function-info)**() const |

**Public Types inherited from [model::SimplexObserverBase< dim, order >](structmodel_1_1_simplex_observer_base)**

|                | Name           |
| -------------- | -------------- |
| typedef [SimplexTraits](structmodel_1_1_simplex_traits)< dim, [order](triangle_8cpp#variable-order) >::[SimplexIDType](structmodel_1_1_simplex_observer_base#typedef-simplexidtype) | **[SimplexIDType](structmodel_1_1_simplex_observer_base#typedef-simplexidtype)**  |
| typedef [Simplex](classmodel_1_1_simplex)< dim, [order](triangle_8cpp#variable-order) > | **[SimplexType](structmodel_1_1_simplex_observer_base#typedef-simplextype)**  |
| typedef SimplexMapType::const_iterator | **[const_iterator](structmodel_1_1_simplex_observer_base#typedef-const-iterator)**  |
| typedef SimplexMapType::iterator | **[iterator](structmodel_1_1_simplex_observer_base#typedef-iterator)**  |
| typedef std::shared_ptr< [SimplexType](structmodel_1_1_simplex_observer_base#typedef-simplextype) > | **[SharedPtrType](structmodel_1_1_simplex_observer_base#typedef-sharedptrtype)**  |

**Public Functions inherited from [model::SimplexObserverBase< dim, order >](structmodel_1_1_simplex_observer_base)**

|                | Name           |
| -------------- | -------------- |
| [SharedPtrType](structmodel_1_1_simplex_observer_base#typedef-sharedptrtype) | **[sharedSimplex](structmodel_1_1_simplex_observer_base#function-sharedsimplex)**([SimplicialMesh](classmodel_1_1_simplicial_mesh)< dim > *const mesh, const [SimplexIDType](structmodel_1_1_simplex_observer_base#typedef-simplexidtype) & xID) |
| const [SimplexType](structmodel_1_1_simplex_observer_base#typedef-simplextype) & | **[simplex](structmodel_1_1_simplex_observer_base#function-simplex)**(const [SimplexIDType](structmodel_1_1_simplex_observer_base#typedef-simplexidtype) & xID) const |
| std::array< std::shared_ptr< [Simplex](classmodel_1_1_simplex)< dim, [order](triangle_8cpp#variable-order)-1 > >, [SimplexTraits](structmodel_1_1_simplex_traits)< dim, [order](triangle_8cpp#variable-order) >::nFaces > | **[faces](structmodel_1_1_simplex_observer_base#function-faces)**([SimplicialMesh](classmodel_1_1_simplicial_mesh)< dim > *const mesh, const [SimplexIDType](structmodel_1_1_simplex_observer_base#typedef-simplexidtype) & xID) |
| void | **[removeSimplex](structmodel_1_1_simplex_observer_base#function-removesimplex)**(const [Simplex](classmodel_1_1_simplex)< dim, [order](triangle_8cpp#variable-order) > & s) |

**Public Types inherited from [model::SimplexReaderBase< dim >](structmodel_1_1_simplex_reader_base)**

|                | Name           |
| -------------- | -------------- |
| typedef std::map< size_t, Eigen::Matrix< double, dim, 1 > > | **[NodeContainerType](structmodel_1_1_simplex_reader_base#typedef-nodecontainertype)**  |
| typedef std::map< size_t, std::pair< typename [SimplexTraits](structmodel_1_1_simplex_traits)< dim, dim >::SimplexIDType, size_t > > | **[ElementContainerType](structmodel_1_1_simplex_reader_base#typedef-elementcontainertype)**  |

**Public Functions inherited from [model::SimplexReaderBase< dim >](structmodel_1_1_simplex_reader_base)**

|                | Name           |
| -------------- | -------------- |
| const [NodeContainerType](structmodel_1_1_simplex_reader_base#typedef-nodecontainertype) & | **[nodes](structmodel_1_1_simplex_reader_base#function-nodes)**() const |
| [NodeContainerType](structmodel_1_1_simplex_reader_base#typedef-nodecontainertype) & | **[nodes](structmodel_1_1_simplex_reader_base#function-nodes)**() |
| const [ElementContainerType](structmodel_1_1_simplex_reader_base#typedef-elementcontainertype) & | **[elements](structmodel_1_1_simplex_reader_base#function-elements)**() const |
| [ElementContainerType](structmodel_1_1_simplex_reader_base#typedef-elementcontainertype) & | **[elements](structmodel_1_1_simplex_reader_base#function-elements)**() |
| void | **[clear](structmodel_1_1_simplex_reader_base#function-clear)**() |
| [SimplexReaderBase](structmodel_1_1_simplex_reader_base)< dim > & | **[simplexReader](structmodel_1_1_simplex_reader_base#function-simplexreader)**() |
| const [SimplexReaderBase](structmodel_1_1_simplex_reader_base)< dim > & | **[simplexReader](structmodel_1_1_simplex_reader_base#function-simplexreader)**() const |
| const Eigen::Matrix< double, dim, 1 > & | **[get_P0](structmodel_1_1_simplex_reader_base#function-get-p0)**(const typename [SimplexTraits](structmodel_1_1_simplex_traits)< dim, 0 >::SimplexIDType & xID) |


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

a pair, where: -pair.first is a boolean indicating whether the search succesfully found a [Simplex<dim,dim>](classmodel_1_1_simplex_3_01dim_00_01dim_01_4) which includes P. -pair.second is a pointer to the last [Simplex<dim,dim>](classmodel_1_1_simplex_3_01dim_00_01dim_01_4) searched.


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

a pair, where: -pair.first is a boolean indicating whether the search succesfully found a [Simplex<dim,dim>](classmodel_1_1_simplex_3_01dim_00_01dim_01_4) which includes P. -pair.second is a pointer to the last [Simplex<dim,dim>](classmodel_1_1_simplex_3_01dim_00_01dim_01_4) searched.


### function searchRegion

```cpp
std::pair< bool, const Simplex< _dim, _dim > * > searchRegion(
    const int & regionID,
    const Eigen::Matrix< double, dim, 1 > & P
) const
```


Pposition to search for 

a pair, where: -pair.first is a boolean indicating whether the search succesfully found a [Simplex<dim,dim>](classmodel_1_1_simplex_3_01dim_00_01dim_01_4) which includes P. -pair.second is a pointer to the last [Simplex<dim,dim>](classmodel_1_1_simplex_3_01dim_00_01dim_01_4) searched.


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

a pair, where: -pair.first is a boolean indicating whether the search succesfully found a [Simplex<dim,dim>](classmodel_1_1_simplex_3_01dim_00_01dim_01_4) which includes P. -pair.second is a pointer to the last [Simplex<dim,dim>](classmodel_1_1_simplex_3_01dim_00_01dim_01_4) searched.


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

a pair, where: -pair.first is a boolean indicating whether the search succesfully found a [Simplex<dim,dim>](classmodel_1_1_simplex_3_01dim_00_01dim_01_4) which includes P. -pair.second is a pointer to the last [Simplex<dim,dim>](classmodel_1_1_simplex_3_01dim_00_01dim_01_4) searched.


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

Updated on 2026-08-04 at 20:05:21 +0000
