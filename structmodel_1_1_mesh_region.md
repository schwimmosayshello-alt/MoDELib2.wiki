---

![Diagram](images/structmodel_1_1_mesh_region__inherit__graph.jpg)
title: model::MeshRegion

---

# model::MeshRegion



 [More...](#detailed-description)


`#include <MeshRegion.h>`

Inherits from std::set< const Simplex< dim, dim > * >, std::map< int, std::shared_ptr< PlanarMeshFace< dim > > >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [Simplex](classmodel_1_1_simplex)< dim, dim > | **[SimplexType](structmodel_1_1_mesh_region#typedef-simplextype)**  |
| typedef [MeshRegion](structmodel_1_1_mesh_region)< dim > | **[MeshRegionType](structmodel_1_1_mesh_region#typedef-meshregiontype)**  |
| typedef [MeshRegionObserver](structmodel_1_1_mesh_region_observer)< [MeshRegionType](structmodel_1_1_mesh_region#typedef-meshregiontype) > | **[MeshRegionObserverType](structmodel_1_1_mesh_region#typedef-meshregionobservertype)**  |
| typedef std::map< int, std::shared_ptr< [PlanarMeshFace](structmodel_1_1_planar_mesh_face)< dim > > > | **[MeshFacesContainerType](structmodel_1_1_mesh_region#typedef-meshfacescontainertype)**  |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](structmodel_1_1_mesh_region#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[MeshRegion](structmodel_1_1_mesh_region#function-meshregion)**([MeshRegionObserverType](structmodel_1_1_mesh_region#typedef-meshregionobservertype) & ro, const size_t & rID) |
| | **[~MeshRegion](structmodel_1_1_mesh_region#function-~meshregion)**() |
| void | **[update](structmodel_1_1_mesh_region#function-update)**() |
| const std::set< const [SimplexType](structmodel_1_1_mesh_region#typedef-simplextype) * > & | **[simplices](structmodel_1_1_mesh_region#function-simplices)**() const |
| std::set< const [SimplexType](structmodel_1_1_mesh_region#typedef-simplextype) * > & | **[simplices](structmodel_1_1_mesh_region#function-simplices)**() |
| const [MeshFacesContainerType](structmodel_1_1_mesh_region#typedef-meshfacescontainertype) & | **[faces](structmodel_1_1_mesh_region#function-faces)**() const |
| [MeshFacesContainerType](structmodel_1_1_mesh_region#typedef-meshfacescontainertype) & | **[faces](structmodel_1_1_mesh_region#function-faces)**() |
| [VectorDim](structmodel_1_1_mesh_region#typedef-vectordim) | **[outNormal](structmodel_1_1_mesh_region#function-outnormal)**(const std::set< size_t > & faceIDs) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const size_t | **[regionID](structmodel_1_1_mesh_region#variable-regionid)**  |

## Detailed Description

```cpp
template <int dim>
struct model::MeshRegion;
```

## Public Types Documentation

### typedef SimplexType

```cpp
typedef Simplex<dim,dim> model::MeshRegion< dim >::SimplexType;
```


### typedef MeshRegionType

```cpp
typedef MeshRegion<dim> model::MeshRegion< dim >::MeshRegionType;
```


### typedef MeshRegionObserverType

```cpp
typedef MeshRegionObserver<MeshRegionType> model::MeshRegion< dim >::MeshRegionObserverType;
```


### typedef MeshFacesContainerType

```cpp
typedef std::map<int,std::shared_ptr<PlanarMeshFace<dim> > > model::MeshRegion< dim >::MeshFacesContainerType;
```


### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,dim,1> model::MeshRegion< dim >::VectorDim;
```


## Public Functions Documentation

### function MeshRegion

```cpp
MeshRegion(
    MeshRegionObserverType & ro,
    const size_t & rID
)
```


### function ~MeshRegion

```cpp
~MeshRegion()
```


### function update

```cpp
void update()
```


### function simplices

```cpp
const std::set< const SimplexType * > & simplices() const
```


### function simplices

```cpp
std::set< const SimplexType * > & simplices()
```


### function faces

```cpp
const MeshFacesContainerType & faces() const
```


### function faces

```cpp
MeshFacesContainerType & faces()
```


### function outNormal

```cpp
VectorDim outNormal(
    const std::set< size_t > & faceIDs
) const
```


## Public Attributes Documentation

### variable regionID

```cpp
const size_t regionID;
```


-------------------------------

Updated on 2026-08-28 at 15:28:56 +0000
