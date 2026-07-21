---
title: model::DislocationInjector

---

# model::DislocationInjector



 [More...](#detailed-description)


`#include <DislocationInjector.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< VectorDim > | **[straightLineBoundaryClosure](Classes/classmodel_1_1_dislocation_injector.md#function-straightlineboundaryclosure)**(const VectorDim & P0, const VectorDim & d, const VectorDim & n, const int & grainID, const [SimplicialMesh](Classes/classmodel_1_1_simplicial_mesh.md)< dim > & mesh) |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< VectorDim > | **[straightLineBoundaryClosure](Classes/classmodel_1_1_dislocation_injector.md#function-straightlineboundaryclosure)**(const VectorDim & P0, const VectorDim & d, const [MeshPlane](Classes/structmodel_1_1_mesh_plane.md)< dim > & plane, const [SimplicialMesh](Classes/classmodel_1_1_simplicial_mesh.md)< dim > & mesh) |
| template <typename DislocationNetworkType \> <br>void | **[insertRandomStraightDislocation](Classes/classmodel_1_1_dislocation_injector.md#function-insertrandomstraightdislocation)**([DislocationNetworkType](Files/py_mo_d_e_lib_8cxx.md#typedef-dislocationnetworktype) & DN) |

## Detailed Description

```cpp
template <int dim>
class model::DislocationInjector;
```

## Public Functions Documentation

### function straightLineBoundaryClosure

```cpp
static inline std::vector< VectorDim > straightLineBoundaryClosure(
    const VectorDim & P0,
    const VectorDim & d,
    const VectorDim & n,
    const int & grainID,
    const SimplicialMesh< dim > & mesh
)
```


### function straightLineBoundaryClosure

```cpp
static inline std::vector< VectorDim > straightLineBoundaryClosure(
    const VectorDim & P0,
    const VectorDim & d,
    const MeshPlane< dim > & plane,
    const SimplicialMesh< dim > & mesh
)
```


### function insertRandomStraightDislocation

```cpp
template <typename DislocationNetworkType >
inline void insertRandomStraightDislocation(
    DislocationNetworkType & DN
)
```


-------------------------------

Updated on 2026-07-21 at 19:07:54 +0000