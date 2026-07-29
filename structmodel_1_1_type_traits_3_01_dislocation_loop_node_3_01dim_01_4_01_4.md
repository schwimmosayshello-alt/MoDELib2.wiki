---

![Diagram](images/structmodel_1_1_type_traits_3_01_dislocation_loop_node_3_01dim_01_4_01_4__inherit__graph.jpg)
title: model::TypeTraits< DislocationLoopNode< dim > >

---

# model::TypeTraits< DislocationLoopNode< dim > >



 [More...](#detailed-description)


`#include <DislocationNetworkTraits.h>`

Inherits from [model::DislocationNetworkTraitsBase< dim >](structmodel_1_1_dislocation_network_traits_base)

## Additional inherited members

**Public Types inherited from [model::DislocationNetworkTraitsBase< dim >](structmodel_1_1_dislocation_network_traits_base)**

|                | Name           |
| -------------- | -------------- |
| enum| **[MeshLocation](structmodel_1_1_dislocation_network_traits_base#enum-meshlocation)** { outsideMesh, insideMesh, onMeshBoundary, onRegionBoundary} |
| typedef [DislocationNetwork](classmodel_1_1_dislocation_network)< [dim](structmodel_1_1_dislocation_network_traits_base#variable-dim) > | **[LoopNetworkType](structmodel_1_1_dislocation_network_traits_base#typedef-loopnetworktype)**  |
| typedef [DislocationLoop](classmodel_1_1_dislocation_loop)< [dim](structmodel_1_1_dislocation_network_traits_base#variable-dim) > | **[LoopType](structmodel_1_1_dislocation_network_traits_base#typedef-looptype)**  |
| typedef [DislocationLoopNode](classmodel_1_1_dislocation_loop_node)< [dim](structmodel_1_1_dislocation_network_traits_base#variable-dim) > | **[LoopNodeType](structmodel_1_1_dislocation_network_traits_base#typedef-loopnodetype)**  |
| typedef [DislocationLoopLink](classmodel_1_1_dislocation_loop_link)< [dim](structmodel_1_1_dislocation_network_traits_base#variable-dim) > | **[LoopLinkType](structmodel_1_1_dislocation_network_traits_base#typedef-looplinktype)**  |
| typedef [DislocationNode](classmodel_1_1_dislocation_node)< [dim](structmodel_1_1_dislocation_network_traits_base#variable-dim) > | **[NetworkNodeType](structmodel_1_1_dislocation_network_traits_base#typedef-networknodetype)**  |
| typedef [DislocationSegment](classmodel_1_1_dislocation_segment)< [dim](structmodel_1_1_dislocation_network_traits_base#variable-dim) > | **[NetworkLinkType](structmodel_1_1_dislocation_network_traits_base#typedef-networklinktype)**  |
| typedef [LatticeVector](classmodel_1_1_lattice_vector)< [dim](structmodel_1_1_dislocation_network_traits_base#variable-dim) > | **[LatticeVectorType](structmodel_1_1_dislocation_network_traits_base#typedef-latticevectortype)**  |
| typedef [ReciprocalLatticeVector](classmodel_1_1_reciprocal_lattice_vector)< [dim](structmodel_1_1_dislocation_network_traits_base#variable-dim) > | **[ReciprocalLatticeVectorType](structmodel_1_1_dislocation_network_traits_base#typedef-reciprocallatticevectortype)**  |
| typedef [ReciprocalLatticeDirection](structmodel_1_1_reciprocal_lattice_direction)< [dim](structmodel_1_1_dislocation_network_traits_base#variable-dim) > | **[ReciprocalLatticeDirectionType](structmodel_1_1_dislocation_network_traits_base#typedef-reciprocallatticedirectiontype)**  |
| typedef [RationalLatticeDirection](structmodel_1_1_rational_lattice_direction)< [dim](structmodel_1_1_dislocation_network_traits_base#variable-dim) > | **[RationalLatticeDirectionType](structmodel_1_1_dislocation_network_traits_base#typedef-rationallatticedirectiontype)**  |
| typedef [RationalLatticeDirectionType](structmodel_1_1_dislocation_network_traits_base#typedef-rationallatticedirectiontype) | **[FlowType](structmodel_1_1_dislocation_network_traits_base#typedef-flowtype)**  |
| typedef Eigen::Matrix< double, [dim](structmodel_1_1_dislocation_network_traits_base#variable-dim), 1 > | **[VectorDim](structmodel_1_1_dislocation_network_traits_base#typedef-vectordim)**  |
| typedef Eigen::Matrix< double, [dim](structmodel_1_1_dislocation_network_traits_base#variable-dim)-1, 1 > | **[VectorLowerDim](structmodel_1_1_dislocation_network_traits_base#typedef-vectorlowerdim)**  |
| typedef Eigen::Matrix< double, [dim](structmodel_1_1_dislocation_network_traits_base#variable-dim), [dim](structmodel_1_1_dislocation_network_traits_base#variable-dim) > | **[MatrixDim](structmodel_1_1_dislocation_network_traits_base#typedef-matrixdim)**  |
| typedef [Grain](classmodel_1_1_grain)< [dim](structmodel_1_1_dislocation_network_traits_base#variable-dim) > | **[GrainType](structmodel_1_1_dislocation_network_traits_base#typedef-graintype)**  |
| typedef [GlidePlane](structmodel_1_1_glide_plane)< [dim](structmodel_1_1_dislocation_network_traits_base#variable-dim) > | **[GlidePlaneType](structmodel_1_1_dislocation_network_traits_base#typedef-glideplanetype)**  |
| typedef [PeriodicGlidePlane](classmodel_1_1_periodic_glide_plane)< [dim](structmodel_1_1_dislocation_network_traits_base#variable-dim) > | **[PeriodicGlidePlaneType](structmodel_1_1_dislocation_network_traits_base#typedef-periodicglideplanetype)**  |

**Public Attributes inherited from [model::DislocationNetworkTraitsBase< dim >](structmodel_1_1_dislocation_network_traits_base)**

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dim](structmodel_1_1_dislocation_network_traits_base#variable-dim)**  |


## Detailed Description

```cpp
template <int dim>
struct model::TypeTraits< DislocationLoopNode< dim > >;
```

-------------------------------

Updated on 2026-07-29 at 15:48:48 +0000
