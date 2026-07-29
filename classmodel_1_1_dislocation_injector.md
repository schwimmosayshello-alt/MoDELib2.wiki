---

![Diagram](images/classmodel_1_1_dislocation_injector__coll__graph.jpg)
title: model::DislocationInjector

---

# model::DislocationInjector



 [More...](#detailed-description)


`#include <DislocationInjector.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [std::vector](infinite_displacement_8m#function-vector)< VectorDim > | **[straightLineBoundaryClosure](classmodel_1_1_dislocation_injector#function-straightlineboundaryclosure)**(const VectorDim & P0, const VectorDim & d, const VectorDim & n, const int & grainID, const [SimplicialMesh](classmodel_1_1_simplicial_mesh)< dim > & mesh) |
| [std::vector](infinite_displacement_8m#function-vector)< VectorDim > | **[straightLineBoundaryClosure](classmodel_1_1_dislocation_injector#function-straightlineboundaryclosure)**(const VectorDim & P0, const VectorDim & d, const [MeshPlane](structmodel_1_1_mesh_plane)< dim > & plane, const [SimplicialMesh](classmodel_1_1_simplicial_mesh)< dim > & mesh) |
| template <typename DislocationNetworkType \> <br>void | **[insertRandomStraightDislocation](classmodel_1_1_dislocation_injector#function-insertrandomstraightdislocation)**([DislocationNetworkType](py_mo_d_e_lib_8cxx#typedef-dislocationnetworktype) & DN) |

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

Updated on 2026-07-29 at 15:48:48 +0000
