---
title: model::MeshRegionBoundary

---

# model::MeshRegionBoundary



 [More...](#detailed-description)


`#include <MeshRegionBoundary.h>`

Inherits from std::set< const Simplex< dim, dim-1 > * >, std::map< int, std::shared_ptr< PlanarMeshFace< dim > > >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [Simplex](Classes/classmodel_1_1_simplex.md)< dim, dim-1 > | **[SimplexType](Classes/structmodel_1_1_mesh_region_boundary.md#typedef-simplextype)**  |
| typedef [PlanarMeshFace](Classes/structmodel_1_1_planar_mesh_face.md)< dim > | **[PlanarMeshFaceType](Classes/structmodel_1_1_mesh_region_boundary.md#typedef-planarmeshfacetype)**  |
| typedef std::map< int, std::shared_ptr< [PlanarMeshFaceType](Classes/structmodel_1_1_mesh_region_boundary.md#typedef-planarmeshfacetype) > > | **[MeshFacesContainerType](Classes/structmodel_1_1_mesh_region_boundary.md#typedef-meshfacescontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[MeshRegionBoundary](Classes/structmodel_1_1_mesh_region_boundary.md#function-meshregionboundary)**(const std::pair< size_t, size_t > & rbndID) |
| void | **[update](Classes/structmodel_1_1_mesh_region_boundary.md#function-update)**() |
| const std::set< const [SimplexType](Classes/structmodel_1_1_mesh_region_boundary.md#typedef-simplextype) * > & | **[simplices](Classes/structmodel_1_1_mesh_region_boundary.md#function-simplices)**() const |
| std::set< const [SimplexType](Classes/structmodel_1_1_mesh_region_boundary.md#typedef-simplextype) * > & | **[simplices](Classes/structmodel_1_1_mesh_region_boundary.md#function-simplices)**() |
| const [MeshFacesContainerType](Classes/structmodel_1_1_mesh_region_boundary.md#typedef-meshfacescontainertype) & | **[faces](Classes/structmodel_1_1_mesh_region_boundary.md#function-faces)**() const |
| [MeshFacesContainerType](Classes/structmodel_1_1_mesh_region_boundary.md#typedef-meshfacescontainertype) & | **[faces](Classes/structmodel_1_1_mesh_region_boundary.md#function-faces)**() |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const std::pair< int, int > | **[regionBndID](Classes/structmodel_1_1_mesh_region_boundary.md#variable-regionbndid)**  |

## Detailed Description

```cpp
template <int dim>
struct model::MeshRegionBoundary;
```

## Public Types Documentation

### typedef SimplexType

```cpp
typedef Simplex<dim,dim-1> model::MeshRegionBoundary< dim >::SimplexType;
```


### typedef PlanarMeshFaceType

```cpp
typedef PlanarMeshFace<dim> model::MeshRegionBoundary< dim >::PlanarMeshFaceType;
```


### typedef MeshFacesContainerType

```cpp
typedef std::map<int,std::shared_ptr<PlanarMeshFaceType> > model::MeshRegionBoundary< dim >::MeshFacesContainerType;
```


## Public Functions Documentation

### function MeshRegionBoundary

```cpp
MeshRegionBoundary(
    const std::pair< size_t, size_t > & rbndID
)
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


## Public Attributes Documentation

### variable regionBndID

```cpp
const std::pair< int, int > regionBndID;
```


-------------------------------

Updated on 2026-07-27 at 18:56:10 +0000