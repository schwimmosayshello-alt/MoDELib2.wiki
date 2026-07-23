---
title: model::MeshRegion

---

# model::MeshRegion



 [More...](#detailed-description)


`#include <MeshRegion.h>`

Inherits from std::set< const Simplex< dim, dim > * >, std::map< int, std::shared_ptr< PlanarMeshFace< dim > > >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [Simplex](Classes/classmodel_1_1_simplex.md)< dim, dim > | **[SimplexType](Classes/structmodel_1_1_mesh_region.md#typedef-simplextype)**  |
| typedef [MeshRegion](Classes/structmodel_1_1_mesh_region.md)< dim > | **[MeshRegionType](Classes/structmodel_1_1_mesh_region.md#typedef-meshregiontype)**  |
| typedef [MeshRegionObserver](Classes/structmodel_1_1_mesh_region_observer.md)< [MeshRegionType](Classes/structmodel_1_1_mesh_region.md#typedef-meshregiontype) > | **[MeshRegionObserverType](Classes/structmodel_1_1_mesh_region.md#typedef-meshregionobservertype)**  |
| typedef std::map< int, std::shared_ptr< [PlanarMeshFace](Classes/structmodel_1_1_planar_mesh_face.md)< dim > > > | **[MeshFacesContainerType](Classes/structmodel_1_1_mesh_region.md#typedef-meshfacescontainertype)**  |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](Classes/structmodel_1_1_mesh_region.md#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[MeshRegion](Classes/structmodel_1_1_mesh_region.md#function-meshregion)**([MeshRegionObserverType](Classes/structmodel_1_1_mesh_region.md#typedef-meshregionobservertype) & ro, const size_t & rID) |
| | **[~MeshRegion](Classes/structmodel_1_1_mesh_region.md#function-~meshregion)**() |
| void | **[update](Classes/structmodel_1_1_mesh_region.md#function-update)**() |
| const std::set< const [SimplexType](Classes/structmodel_1_1_mesh_region.md#typedef-simplextype) * > & | **[simplices](Classes/structmodel_1_1_mesh_region.md#function-simplices)**() const |
| std::set< const [SimplexType](Classes/structmodel_1_1_mesh_region.md#typedef-simplextype) * > & | **[simplices](Classes/structmodel_1_1_mesh_region.md#function-simplices)**() |
| const [MeshFacesContainerType](Classes/structmodel_1_1_mesh_region.md#typedef-meshfacescontainertype) & | **[faces](Classes/structmodel_1_1_mesh_region.md#function-faces)**() const |
| [MeshFacesContainerType](Classes/structmodel_1_1_mesh_region.md#typedef-meshfacescontainertype) & | **[faces](Classes/structmodel_1_1_mesh_region.md#function-faces)**() |
| [VectorDim](Classes/structmodel_1_1_mesh_region.md#typedef-vectordim) | **[outNormal](Classes/structmodel_1_1_mesh_region.md#function-outnormal)**(const std::set< size_t > & faceIDs) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const size_t | **[regionID](Classes/structmodel_1_1_mesh_region.md#variable-regionid)**  |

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

Updated on 2026-07-23 at 17:57:58 +0000