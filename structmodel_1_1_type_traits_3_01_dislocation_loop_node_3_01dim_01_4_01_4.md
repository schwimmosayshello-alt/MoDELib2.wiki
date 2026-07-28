---
title: model::TypeTraits< DislocationLoopNode< dim > >

---

# model::TypeTraits< DislocationLoopNode< dim > >



 [More...](#detailed-description)


`#include <DislocationNetworkTraits.h>`

Inherits from [model::DislocationNetworkTraitsBase< dim >](Classes/structmodel_1_1_dislocation_network_traits_base.md)

## Additional inherited members

**Public Types inherited from [model::DislocationNetworkTraitsBase< dim >](Classes/structmodel_1_1_dislocation_network_traits_base.md)**

|                | Name           |
| -------------- | -------------- |
| enum| **[MeshLocation](Classes/structmodel_1_1_dislocation_network_traits_base.md#enum-meshlocation)** { outsideMesh, insideMesh, onMeshBoundary, onRegionBoundary} |
| typedef [DislocationNetwork](Classes/classmodel_1_1_dislocation_network.md)< [dim](Classes/structmodel_1_1_dislocation_network_traits_base.md#variable-dim) > | **[LoopNetworkType](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-loopnetworktype)**  |
| typedef [DislocationLoop](Classes/classmodel_1_1_dislocation_loop.md)< [dim](Classes/structmodel_1_1_dislocation_network_traits_base.md#variable-dim) > | **[LoopType](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-looptype)**  |
| typedef [DislocationLoopNode](Classes/classmodel_1_1_dislocation_loop_node.md)< [dim](Classes/structmodel_1_1_dislocation_network_traits_base.md#variable-dim) > | **[LoopNodeType](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-loopnodetype)**  |
| typedef [DislocationLoopLink](Classes/classmodel_1_1_dislocation_loop_link.md)< [dim](Classes/structmodel_1_1_dislocation_network_traits_base.md#variable-dim) > | **[LoopLinkType](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-looplinktype)**  |
| typedef [DislocationNode](Classes/classmodel_1_1_dislocation_node.md)< [dim](Classes/structmodel_1_1_dislocation_network_traits_base.md#variable-dim) > | **[NetworkNodeType](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-networknodetype)**  |
| typedef [DislocationSegment](Classes/classmodel_1_1_dislocation_segment.md)< [dim](Classes/structmodel_1_1_dislocation_network_traits_base.md#variable-dim) > | **[NetworkLinkType](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-networklinktype)**  |
| typedef [LatticeVector](Classes/classmodel_1_1_lattice_vector.md)< [dim](Classes/structmodel_1_1_dislocation_network_traits_base.md#variable-dim) > | **[LatticeVectorType](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-latticevectortype)**  |
| typedef [ReciprocalLatticeVector](Classes/classmodel_1_1_reciprocal_lattice_vector.md)< [dim](Classes/structmodel_1_1_dislocation_network_traits_base.md#variable-dim) > | **[ReciprocalLatticeVectorType](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-reciprocallatticevectortype)**  |
| typedef [ReciprocalLatticeDirection](Classes/structmodel_1_1_reciprocal_lattice_direction.md)< [dim](Classes/structmodel_1_1_dislocation_network_traits_base.md#variable-dim) > | **[ReciprocalLatticeDirectionType](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-reciprocallatticedirectiontype)**  |
| typedef [RationalLatticeDirection](Classes/structmodel_1_1_rational_lattice_direction.md)< [dim](Classes/structmodel_1_1_dislocation_network_traits_base.md#variable-dim) > | **[RationalLatticeDirectionType](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-rationallatticedirectiontype)**  |
| typedef [RationalLatticeDirectionType](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-rationallatticedirectiontype) | **[FlowType](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-flowtype)**  |
| typedef Eigen::Matrix< double, [dim](Classes/structmodel_1_1_dislocation_network_traits_base.md#variable-dim), 1 > | **[VectorDim](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-vectordim)**  |
| typedef Eigen::Matrix< double, [dim](Classes/structmodel_1_1_dislocation_network_traits_base.md#variable-dim)-1, 1 > | **[VectorLowerDim](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-vectorlowerdim)**  |
| typedef Eigen::Matrix< double, [dim](Classes/structmodel_1_1_dislocation_network_traits_base.md#variable-dim), [dim](Classes/structmodel_1_1_dislocation_network_traits_base.md#variable-dim) > | **[MatrixDim](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-matrixdim)**  |
| typedef [Grain](Classes/classmodel_1_1_grain.md)< [dim](Classes/structmodel_1_1_dislocation_network_traits_base.md#variable-dim) > | **[GrainType](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-graintype)**  |
| typedef [GlidePlane](Classes/structmodel_1_1_glide_plane.md)< [dim](Classes/structmodel_1_1_dislocation_network_traits_base.md#variable-dim) > | **[GlidePlaneType](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-glideplanetype)**  |
| typedef [PeriodicGlidePlane](Classes/classmodel_1_1_periodic_glide_plane.md)< [dim](Classes/structmodel_1_1_dislocation_network_traits_base.md#variable-dim) > | **[PeriodicGlidePlaneType](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-periodicglideplanetype)**  |

**Public Attributes inherited from [model::DislocationNetworkTraitsBase< dim >](Classes/structmodel_1_1_dislocation_network_traits_base.md)**

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dim](Classes/structmodel_1_1_dislocation_network_traits_base.md#variable-dim)**  |


## Detailed Description

```cpp
template <int dim>
struct model::TypeTraits< DislocationLoopNode< dim > >;
```

-------------------------------

Updated on 2026-07-28 at 14:46:03 +0000