---

![Diagram](images/structmodel_1_1_mesh_region_boundary__inherit__graph.jpg)
title: model::MeshRegionBoundary

---

# model::MeshRegionBoundary



 [More...](#detailed-description)


`#include <MeshRegionBoundary.h>`

Inherits from std::set< const Simplex< dim, dim-1 > * >, std::map< int, std::shared_ptr< PlanarMeshFace< dim > > >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [Simplex](classmodel_1_1_simplex)< dim, dim-1 > | **[SimplexType](structmodel_1_1_mesh_region_boundary#typedef-simplextype)**  |
| typedef [PlanarMeshFace](structmodel_1_1_planar_mesh_face)< dim > | **[PlanarMeshFaceType](structmodel_1_1_mesh_region_boundary#typedef-planarmeshfacetype)**  |
| typedef std::map< int, std::shared_ptr< [PlanarMeshFaceType](structmodel_1_1_mesh_region_boundary#typedef-planarmeshfacetype) > > | **[MeshFacesContainerType](structmodel_1_1_mesh_region_boundary#typedef-meshfacescontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[MeshRegionBoundary](structmodel_1_1_mesh_region_boundary#function-meshregionboundary)**(const std::pair< size_t, size_t > & rbndID) |
| void | **[update](structmodel_1_1_mesh_region_boundary#function-update)**() |
| const std::set< const [SimplexType](structmodel_1_1_mesh_region_boundary#typedef-simplextype) * > & | **[simplices](structmodel_1_1_mesh_region_boundary#function-simplices)**() const |
| std::set< const [SimplexType](structmodel_1_1_mesh_region_boundary#typedef-simplextype) * > & | **[simplices](structmodel_1_1_mesh_region_boundary#function-simplices)**() |
| const [MeshFacesContainerType](structmodel_1_1_mesh_region_boundary#typedef-meshfacescontainertype) & | **[faces](structmodel_1_1_mesh_region_boundary#function-faces)**() const |
| [MeshFacesContainerType](structmodel_1_1_mesh_region_boundary#typedef-meshfacescontainertype) & | **[faces](structmodel_1_1_mesh_region_boundary#function-faces)**() |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const std::pair< int, int > | **[regionBndID](structmodel_1_1_mesh_region_boundary#variable-regionbndid)**  |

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

Updated on 2026-08-04 at 19:58:18 +0000
