---

![Diagram](images/classmodel_1_1_periodic_glide_plane__inherit__graph.jpg)
title: model::PeriodicGlidePlane

---

# model::PeriodicGlidePlane



 [More...](#detailed-description)


`#include <PeriodicGlidePlane.h>`

Inherits from [model::PeriodicPatchBoundary< dim >](structmodel_1_1_periodic_patch_boundary), [model::PeriodicPatchBoundary< dim >](structmodel_1_1_periodic_patch_boundary), [model::StaticID< PeriodicPatchBoundary< dim > >](classmodel_1_1_static_i_d), [model::KeyConstructableWeakPtrFactory< PeriodicPatchBoundary< dim >, PeriodicPlaneNode< dim >, PeriodicPlaneNode< dim >::CompareType >](structmodel_1_1_key_constructable_weak_ptr_factory), std::set< const PeriodicPlaneEdge< dim > * >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDim](classmodel_1_1_periodic_glide_plane#typedef-matrixdim)**  |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](classmodel_1_1_periodic_glide_plane#typedef-vectordim)**  |
| typedef Eigen::Matrix< long int, dim, 1 > | **[VectorDimI](classmodel_1_1_periodic_glide_plane#typedef-vectordimi)**  |
| typedef Eigen::Matrix< double, dim-1, 1 > | **[VectorLowerDim](classmodel_1_1_periodic_glide_plane#typedef-vectorlowerdim)**  |
| typedef std::set< const [PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge)< dim > * > | **[UntwinnedEdgeContainerType](classmodel_1_1_periodic_glide_plane#typedef-untwinnededgecontainertype)**  |
| typedef [std::vector](infinite_displacement_8m#function-vector)< const [PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge)< dim > * > | **[BoundaryContainerType](classmodel_1_1_periodic_glide_plane#typedef-boundarycontainertype)**  |
| typedef [std::vector](infinite_displacement_8m#function-vector)< [BoundaryContainerType](structmodel_1_1_periodic_patch_boundary#typedef-boundarycontainertype) > | **[BoundariesContainerType](classmodel_1_1_periodic_glide_plane#typedef-boundariescontainertype)**  |
| typedef [PeriodicGlidePlaneFactory](structmodel_1_1_periodic_glide_plane_factory)< dim > | **[PeriodicGlidePlaneFactoryType](classmodel_1_1_periodic_glide_plane#typedef-periodicglideplanefactorytype)**  |
| typedef [GlidePlane](structmodel_1_1_glide_plane)< dim > | **[GlidePlaneType](classmodel_1_1_periodic_glide_plane#typedef-glideplanetype)**  |
| typedef [GlidePlaneType::KeyType](structmodel_1_1_glide_plane#typedef-keytype) | **[KeyType](classmodel_1_1_periodic_glide_plane#typedef-keytype)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDim](classmodel_1_1_periodic_glide_plane#typedef-matrixdim)**  |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](classmodel_1_1_periodic_glide_plane#typedef-vectordim)**  |
| typedef Eigen::Matrix< long int, dim, 1 > | **[VectorDimI](classmodel_1_1_periodic_glide_plane#typedef-vectordimi)**  |
| typedef Eigen::Matrix< double, dim-1, 1 > | **[VectorLowerDim](classmodel_1_1_periodic_glide_plane#typedef-vectorlowerdim)**  |
| typedef std::set< const [PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge)< dim > * > | **[UntwinnedEdgeContainerType](classmodel_1_1_periodic_glide_plane#typedef-untwinnededgecontainertype)**  |
| typedef [std::vector](infinite_displacement_8m#function-vector)< const [PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge)< dim > * > | **[BoundaryContainerType](classmodel_1_1_periodic_glide_plane#typedef-boundarycontainertype)**  |
| typedef [std::vector](infinite_displacement_8m#function-vector)< [BoundaryContainerType](structmodel_1_1_periodic_patch_boundary#typedef-boundarycontainertype) > | **[BoundariesContainerType](classmodel_1_1_periodic_glide_plane#typedef-boundariescontainertype)**  |
| typedef [PeriodicGlidePlaneFactory](structmodel_1_1_periodic_glide_plane_factory)< dim > | **[PeriodicGlidePlaneFactoryType](classmodel_1_1_periodic_glide_plane#typedef-periodicglideplanefactorytype)**  |
| typedef [GlidePlane](structmodel_1_1_glide_plane)< dim > | **[GlidePlaneType](classmodel_1_1_periodic_glide_plane#typedef-glideplanetype)**  |
| typedef [GlidePlaneType::KeyType](structmodel_1_1_glide_plane#typedef-keytype) | **[KeyType](classmodel_1_1_periodic_glide_plane#typedef-keytype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PeriodicGlidePlane](classmodel_1_1_periodic_glide_plane#function-periodicglideplane)**([PeriodicGlidePlaneFactoryType](classmodel_1_1_periodic_glide_plane#typedef-periodicglideplanefactorytype) *const pgpf, const [KeyType](classmodel_1_1_periodic_glide_plane#typedef-keytype) & key_in) |
| void | **[print](classmodel_1_1_periodic_glide_plane#function-print)**() |
| template <typename T \> <br>[std::vector](infinite_displacement_8m#function-vector)< std::tuple< [VectorLowerDim](structmodel_1_1_periodic_patch_boundary#typedef-vectorlowerdim), [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim), std::pair< short int, short int >, std::map< [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim), std::set< std::pair< short int, short int > >, [CompareVectorsByComponent](structmodel_1_1_compare_vectors_by_component)< double, dim, float > >, size_t,const T *const  > > | **[polygonPatchIntersection](classmodel_1_1_periodic_glide_plane#function-polygonpatchintersection)**(const [std::vector](infinite_displacement_8m#function-vector)< std::pair< [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim), const T *const >> & polyPoints, const bool & intersectInternalNodes =false) |
| template <typename T \> <br>[std::vector](infinite_displacement_8m#function-vector)< std::tuple< [VectorLowerDim](structmodel_1_1_periodic_patch_boundary#typedef-vectorlowerdim), [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim), std::pair< short int, short int >, std::map< [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim), std::set< std::pair< short int, short int > >, [CompareVectorsByComponent](structmodel_1_1_compare_vectors_by_component)< double, dim, float > >, size_t,const T *const  > > | **[polygonPatchIntersection](classmodel_1_1_periodic_glide_plane#function-polygonpatchintersection)**(const [std::vector](infinite_displacement_8m#function-vector)< std::pair< [VectorLowerDim](structmodel_1_1_periodic_patch_boundary#typedef-vectorlowerdim), const T *const >> & polyPoints, const bool & intersectInternalNodes =false) |
| std::pair< [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim), bool > | **[findPatch](classmodel_1_1_periodic_glide_plane#function-findpatch)**(const [VectorLowerDim](structmodel_1_1_periodic_patch_boundary#typedef-vectorlowerdim) & , const [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim) & ) |
| [std::vector](infinite_displacement_8m#function-vector)< std::shared_ptr< [PeriodicPlanePatch](structmodel_1_1_periodic_plane_patch)< dim > > > | **[filledPatches](classmodel_1_1_periodic_glide_plane#function-filledpatches)**(const [std::vector](infinite_displacement_8m#function-vector)< [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim) > & patchShifts) |
| | **[PeriodicGlidePlane](classmodel_1_1_periodic_glide_plane#function-periodicglideplane)**([PeriodicGlidePlaneFactoryType](classmodel_1_1_periodic_glide_plane#typedef-periodicglideplanefactorytype) *const pgpf, const [KeyType](classmodel_1_1_periodic_glide_plane#typedef-keytype) & key_in) |
| void | **[print](classmodel_1_1_periodic_glide_plane#function-print)**() |
| template <typename T \> <br>[std::vector](infinite_displacement_8m#function-vector)< std::tuple< [VectorLowerDim](structmodel_1_1_periodic_patch_boundary#typedef-vectorlowerdim), [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim), std::pair< short int, short int >, std::map< [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim), std::set< std::pair< short int, short int > >, [CompareVectorsByComponent](structmodel_1_1_compare_vectors_by_component)< double, dim, float > >, size_t,const T *const  > > | **[polygonPatchIntersection](classmodel_1_1_periodic_glide_plane#function-polygonpatchintersection)**(const [std::vector](infinite_displacement_8m#function-vector)< std::pair< [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim), const T *const >> & polyPoints, const bool & intersectInternalNodes) |
| template <typename T \> <br>[std::vector](infinite_displacement_8m#function-vector)< std::tuple< [VectorLowerDim](structmodel_1_1_periodic_patch_boundary#typedef-vectorlowerdim), [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim), std::pair< short int, short int >, std::map< [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim), std::set< std::pair< short int, short int > >, [CompareVectorsByComponent](structmodel_1_1_compare_vectors_by_component)< double, dim, float > >, size_t,const T *const  > > | **[polygonPatchIntersection](classmodel_1_1_periodic_glide_plane#function-polygonpatchintersection)**(const [std::vector](infinite_displacement_8m#function-vector)< std::pair< [VectorLowerDim](structmodel_1_1_periodic_patch_boundary#typedef-vectorlowerdim), const T *const >> & polyPoints, const bool & intersectInternalNodes) |
| template <typename T \> <br>[std::vector](infinite_displacement_8m#function-vector)< std::tuple< [VectorLowerDim](structmodel_1_1_periodic_patch_boundary#typedef-vectorlowerdim), [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim), std::pair< short int, short int >, std::map< [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim), std::set< std::pair< short int, short int > >, [CompareVectorsByComponent](structmodel_1_1_compare_vectors_by_component)< double, dim, float > >, size_t,const T *const  > > | **[polygonPatchIntersection](classmodel_1_1_periodic_glide_plane#function-polygonpatchintersection)**(const [std::vector](infinite_displacement_8m#function-vector)< std::pair< [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim), const T *const >> & polyPoints, const bool & intersectInternalNodes, std::set< const [PlanarMeshFace](structmodel_1_1_planar_mesh_face)< dim > * > & usedFaces) |
| template <typename T \> <br>[std::vector](infinite_displacement_8m#function-vector)< std::tuple< [VectorLowerDim](structmodel_1_1_periodic_patch_boundary#typedef-vectorlowerdim), [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim), std::pair< short int, short int >, std::map< [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim), std::set< std::pair< short int, short int > >, [CompareVectorsByComponent](structmodel_1_1_compare_vectors_by_component)< double, dim, float > >, size_t,const T *const  > > | **[polygonPatchIntersection](classmodel_1_1_periodic_glide_plane#function-polygonpatchintersection)**(const [std::vector](infinite_displacement_8m#function-vector)< std::pair< [VectorLowerDim](structmodel_1_1_periodic_patch_boundary#typedef-vectorlowerdim), const T *const >> & polyPoints, const bool & intersectInternalNodes, std::set< const [PlanarMeshFace](structmodel_1_1_planar_mesh_face)< dim > * > & usedFaces) |
| std::pair< [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim), bool > | **[findPatch](classmodel_1_1_periodic_glide_plane#function-findpatch)**(const [VectorLowerDim](structmodel_1_1_periodic_patch_boundary#typedef-vectorlowerdim) & , const [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim) & ) |
| [std::vector](infinite_displacement_8m#function-vector)< std::shared_ptr< [PeriodicPlanePatch](structmodel_1_1_periodic_plane_patch)< dim > > > | **[filledPatches](classmodel_1_1_periodic_glide_plane#function-filledpatches)**(const [std::vector](infinite_displacement_8m#function-vector)< [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim) > & patchShifts) |
| template <typename T \> <br>[std::vector](infinite_displacement_8m#function-vector)< std::tuple< typename [PeriodicGlidePlane](classmodel_1_1_periodic_glide_plane)< dim >::[VectorLowerDim](structmodel_1_1_periodic_patch_boundary#typedef-vectorlowerdim), typename [PeriodicGlidePlane](classmodel_1_1_periodic_glide_plane)< dim >::[VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim), std::pair< short int, short int >, std::map< typename [PeriodicGlidePlane](classmodel_1_1_periodic_glide_plane)< dim >::[VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim), std::set< std::pair< short int, short int > >, [CompareVectorsByComponent](structmodel_1_1_compare_vectors_by_component)< double, dim, float > >, size_t, const T *const  > > | **[polygonPatchIntersection](classmodel_1_1_periodic_glide_plane#function-polygonpatchintersection)**(const [std::vector](infinite_displacement_8m#function-vector)< std::pair< [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim), const T *const >> & polyPoints, const bool & intersectInternalNodes) |
| template <typename T \> <br>[std::vector](infinite_displacement_8m#function-vector)< std::tuple< typename [PeriodicGlidePlane](classmodel_1_1_periodic_glide_plane)< dim >::[VectorLowerDim](structmodel_1_1_periodic_patch_boundary#typedef-vectorlowerdim), typename [PeriodicGlidePlane](classmodel_1_1_periodic_glide_plane)< dim >::[VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim), std::pair< short int, short int >, std::map< typename [PeriodicGlidePlane](classmodel_1_1_periodic_glide_plane)< dim >::[VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim), std::set< std::pair< short int, short int > >, [CompareVectorsByComponent](structmodel_1_1_compare_vectors_by_component)< double, dim, float > >, size_t, const T *const  > > | **[polygonPatchIntersection](classmodel_1_1_periodic_glide_plane#function-polygonpatchintersection)**(const [std::vector](infinite_displacement_8m#function-vector)< std::pair< [VectorLowerDim](structmodel_1_1_periodic_patch_boundary#typedef-vectorlowerdim), const T *const >> & polyPoints, const bool & intersectInternalNodes) |
| template <typename T \> <br>[std::vector](infinite_displacement_8m#function-vector)< std::tuple< typename [PeriodicGlidePlane](classmodel_1_1_periodic_glide_plane)< dim >::[VectorLowerDim](structmodel_1_1_periodic_patch_boundary#typedef-vectorlowerdim), typename [PeriodicGlidePlane](classmodel_1_1_periodic_glide_plane)< dim >::[VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim), std::pair< short int, short int >, std::map< typename [PeriodicGlidePlane](classmodel_1_1_periodic_glide_plane)< dim >::[VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim), std::set< std::pair< short int, short int > >, [CompareVectorsByComponent](structmodel_1_1_compare_vectors_by_component)< double, dim, float > >, size_t, const T *const  > > | **[polygonPatchIntersection](classmodel_1_1_periodic_glide_plane#function-polygonpatchintersection)**(const [std::vector](infinite_displacement_8m#function-vector)< std::pair< [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim), const T *const >> & polyPoints, const bool & intersectInternalNodes, std::set< const [PlanarMeshFace](structmodel_1_1_planar_mesh_face)< dim > * > & usedFaces) |
| template <typename T \> <br>[std::vector](infinite_displacement_8m#function-vector)< std::tuple< typename [PeriodicGlidePlane](classmodel_1_1_periodic_glide_plane)< dim >::[VectorLowerDim](structmodel_1_1_periodic_patch_boundary#typedef-vectorlowerdim), typename [PeriodicGlidePlane](classmodel_1_1_periodic_glide_plane)< dim >::[VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim), std::pair< short int, short int >, std::map< typename [PeriodicGlidePlane](classmodel_1_1_periodic_glide_plane)< dim >::[VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim), std::set< std::pair< short int, short int > >, [CompareVectorsByComponent](structmodel_1_1_compare_vectors_by_component)< double, dim, float > >, size_t, const T *const  > > | **[polygonPatchIntersection](classmodel_1_1_periodic_glide_plane#function-polygonpatchintersection)**(const [std::vector](infinite_displacement_8m#function-vector)< std::pair< [VectorLowerDim](structmodel_1_1_periodic_patch_boundary#typedef-vectorlowerdim), const T *const >> & polyPoints, const bool & intersectInternalNodes, std::set< const [PlanarMeshFace](structmodel_1_1_planar_mesh_face)< dim > * > & usedFaces) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [GlidePlaneFactory](structmodel_1_1_glide_plane_factory)< dim > & | **[glidePlaneFactory](classmodel_1_1_periodic_glide_plane#variable-glideplanefactory)**  |
| [PeriodicGlidePlaneFactoryType](classmodel_1_1_periodic_glide_plane#typedef-periodicglideplanefactorytype) & | **[periodicGlidePlaneFactory](classmodel_1_1_periodic_glide_plane#variable-periodicglideplanefactory)**  |
| const std::shared_ptr< [GlidePlane](structmodel_1_1_glide_plane)< dim > > | **[referencePlane](classmodel_1_1_periodic_glide_plane#variable-referenceplane)**  |

## Additional inherited members

**Public Types inherited from [model::PeriodicPatchBoundary< dim >](structmodel_1_1_periodic_patch_boundary)**

|                | Name           |
| -------------- | -------------- |
| typedef [KeyConstructableWeakPtrFactory](structmodel_1_1_key_constructable_weak_ptr_factory)< [PeriodicPatchBoundary](structmodel_1_1_periodic_patch_boundary)< dim >, [PeriodicPlaneNode](classmodel_1_1_periodic_plane_node)< dim >, typename [PeriodicPlaneNode](classmodel_1_1_periodic_plane_node)< dim >::CompareType > | **[NodeCointainerType](structmodel_1_1_periodic_patch_boundary#typedef-nodecointainertype)**  |
| typedef [KeyConstructableWeakPtrFactory](structmodel_1_1_key_constructable_weak_ptr_factory)< [PeriodicPatchBoundary](structmodel_1_1_periodic_patch_boundary)< dim >, [PeriodicPlanePatch](structmodel_1_1_periodic_plane_patch)< dim >, typename [PeriodicPlanePatch](structmodel_1_1_periodic_plane_patch)< dim >::CompareType > | **[PatchContainerType](structmodel_1_1_periodic_patch_boundary#typedef-patchcontainertype)**  |
| typedef [KeyConstructableWeakPtrFactory](structmodel_1_1_key_constructable_weak_ptr_factory)< [PeriodicPatchBoundary](structmodel_1_1_periodic_patch_boundary)< dim >, [PeriodicPlaneNode](classmodel_1_1_periodic_plane_node)< dim >, typename [PeriodicPlaneNode](classmodel_1_1_periodic_plane_node)< dim >::CompareType > | **[NodeCointainerType](structmodel_1_1_periodic_patch_boundary#typedef-nodecointainertype)**  |
| typedef [KeyConstructableWeakPtrFactory](structmodel_1_1_key_constructable_weak_ptr_factory)< [PeriodicPatchBoundary](structmodel_1_1_periodic_patch_boundary)< dim >, [PeriodicPlanePatch](structmodel_1_1_periodic_plane_patch)< dim >, typename [PeriodicPlanePatch](structmodel_1_1_periodic_plane_patch)< dim >::CompareType > | **[PatchContainerType](structmodel_1_1_periodic_patch_boundary#typedef-patchcontainertype)**  |

**Public Functions inherited from [model::PeriodicPatchBoundary< dim >](structmodel_1_1_periodic_patch_boundary)**

|                | Name           |
| -------------- | -------------- |
| | **[PeriodicPatchBoundary](structmodel_1_1_periodic_patch_boundary#function-periodicpatchboundary)**([GlidePlaneFactory](structmodel_1_1_glide_plane_factory)< dim > & glidePlaneFactory_in, const std::shared_ptr< [GlidePlane](structmodel_1_1_glide_plane)< dim >> & referencePlane_in) |
| void | **[createNewBoundary](structmodel_1_1_periodic_patch_boundary#function-createnewboundary)**(const [PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge)< dim > * currentEdge, [UntwinnedEdgeContainerType](structmodel_1_1_periodic_patch_boundary#typedef-untwinnededgecontainertype) & untwinnedCopy) |
| void | **[updateBoundaries](structmodel_1_1_periodic_patch_boundary#function-updateboundaries)**() |
| [BoundariesContainerType](structmodel_1_1_periodic_patch_boundary#typedef-boundariescontainertype) & | **[outerBoundaries](structmodel_1_1_periodic_patch_boundary#function-outerboundaries)**() |
| const [BoundariesContainerType](structmodel_1_1_periodic_patch_boundary#typedef-boundariescontainertype) & | **[outerBoundaries](structmodel_1_1_periodic_patch_boundary#function-outerboundaries)**() const |
| [BoundariesContainerType](structmodel_1_1_periodic_patch_boundary#typedef-boundariescontainertype) & | **[innerBoundaries](structmodel_1_1_periodic_patch_boundary#function-innerboundaries)**() |
| const [BoundariesContainerType](structmodel_1_1_periodic_patch_boundary#typedef-boundariescontainertype) & | **[innerBoundaries](structmodel_1_1_periodic_patch_boundary#function-innerboundaries)**() const |
| const [UntwinnedEdgeContainerType](structmodel_1_1_periodic_patch_boundary#typedef-untwinnededgecontainertype) & | **[untwinnedEdges](structmodel_1_1_periodic_patch_boundary#function-untwinnededges)**() const |
| [UntwinnedEdgeContainerType](structmodel_1_1_periodic_patch_boundary#typedef-untwinnededgecontainertype) & | **[untwinnedEdges](structmodel_1_1_periodic_patch_boundary#function-untwinnededges)**() |
| void | **[addUntwinnedEdge](structmodel_1_1_periodic_patch_boundary#function-adduntwinnededge)**(const [PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge)< dim > * link) |
| void | **[removeUntwinnedEdge](structmodel_1_1_periodic_patch_boundary#function-removeuntwinnededge)**(const [PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge)< dim > * link) |
| [NodeCointainerType](structmodel_1_1_periodic_patch_boundary#typedef-nodecointainertype) & | **[nodes](structmodel_1_1_periodic_patch_boundary#function-nodes)**() |
| const [NodeCointainerType](structmodel_1_1_periodic_patch_boundary#typedef-nodecointainertype) & | **[nodes](structmodel_1_1_periodic_patch_boundary#function-nodes)**() const |
| int | **[isInsideOuterBoundary](structmodel_1_1_periodic_patch_boundary#function-isinsideouterboundary)**(const [VectorLowerDim](structmodel_1_1_periodic_patch_boundary#typedef-vectorlowerdim) & test) |
| bool | **[isCompact](structmodel_1_1_periodic_patch_boundary#function-iscompact)**() const |
| double | **[rightHandedArea](structmodel_1_1_periodic_patch_boundary#function-righthandedarea)**(const [std::vector](infinite_displacement_8m#function-vector)< const [PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge)< dim > * > & bnd) |
| bool | **[isRightHandedBoundary](structmodel_1_1_periodic_patch_boundary#function-isrighthandedboundary)**(const [std::vector](infinite_displacement_8m#function-vector)< const [PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge)< dim > * > & bnd) |
| [VectorLowerDim](structmodel_1_1_periodic_patch_boundary#typedef-vectorlowerdim) | **[getLocalPosition](structmodel_1_1_periodic_patch_boundary#function-getlocalposition)**(const [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim) & point, const [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim) & shift) const |
| [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim) | **[getGlobalPosition](structmodel_1_1_periodic_patch_boundary#function-getglobalposition)**(const [VectorLowerDim](structmodel_1_1_periodic_patch_boundary#typedef-vectorlowerdim) & point) const |
| std::shared_ptr< [PeriodicPlaneNode](classmodel_1_1_periodic_plane_node)< dim > > | **[getSharedNode](structmodel_1_1_periodic_patch_boundary#function-getsharednode)**(const [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim) & pointDim, const [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim) & shift) |
| std::shared_ptr< [PeriodicPlanePatch](structmodel_1_1_periodic_plane_patch)< dim > > | **[getPatch](structmodel_1_1_periodic_patch_boundary#function-getpatch)**(const [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim) & shift) |
| [GlidePlaneKey](namespacemodel#using-glideplanekey)< dim > | **[getGlidePlaneKey](structmodel_1_1_periodic_patch_boundary#function-getglideplanekey)**(const [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim) & shift) |
| std::shared_ptr< [GlidePlane](structmodel_1_1_glide_plane)< dim > > | **[getGlidePlane](structmodel_1_1_periodic_patch_boundary#function-getglideplane)**(const [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim) & shift) |
| const [PatchContainerType](structmodel_1_1_periodic_patch_boundary#typedef-patchcontainertype) & | **[patches](structmodel_1_1_periodic_patch_boundary#function-patches)**() const |
| [PatchContainerType](structmodel_1_1_periodic_patch_boundary#typedef-patchcontainertype) & | **[patches](structmodel_1_1_periodic_patch_boundary#function-patches)**() |
| | **[PeriodicPatchBoundary](structmodel_1_1_periodic_patch_boundary#function-periodicpatchboundary)**([GlidePlaneFactory](structmodel_1_1_glide_plane_factory)< dim > & glidePlaneFactory_in, const std::shared_ptr< [GlidePlane](structmodel_1_1_glide_plane)< dim >> & referencePlane_in) |
| void | **[createNewBoundary](structmodel_1_1_periodic_patch_boundary#function-createnewboundary)**(const [PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge)< dim > * currentEdge, [UntwinnedEdgeContainerType](structmodel_1_1_periodic_patch_boundary#typedef-untwinnededgecontainertype) & untwinnedCopy) |
| void | **[updateBoundaries](structmodel_1_1_periodic_patch_boundary#function-updateboundaries)**() |
| [BoundariesContainerType](structmodel_1_1_periodic_patch_boundary#typedef-boundariescontainertype) & | **[outerBoundaries](structmodel_1_1_periodic_patch_boundary#function-outerboundaries)**() |
| const [BoundariesContainerType](structmodel_1_1_periodic_patch_boundary#typedef-boundariescontainertype) & | **[outerBoundaries](structmodel_1_1_periodic_patch_boundary#function-outerboundaries)**() const |
| [BoundariesContainerType](structmodel_1_1_periodic_patch_boundary#typedef-boundariescontainertype) & | **[innerBoundaries](structmodel_1_1_periodic_patch_boundary#function-innerboundaries)**() |
| const [BoundariesContainerType](structmodel_1_1_periodic_patch_boundary#typedef-boundariescontainertype) & | **[innerBoundaries](structmodel_1_1_periodic_patch_boundary#function-innerboundaries)**() const |
| const [UntwinnedEdgeContainerType](structmodel_1_1_periodic_patch_boundary#typedef-untwinnededgecontainertype) & | **[untwinnedEdges](structmodel_1_1_periodic_patch_boundary#function-untwinnededges)**() const |
| [UntwinnedEdgeContainerType](structmodel_1_1_periodic_patch_boundary#typedef-untwinnededgecontainertype) & | **[untwinnedEdges](structmodel_1_1_periodic_patch_boundary#function-untwinnededges)**() |
| void | **[addUntwinnedEdge](structmodel_1_1_periodic_patch_boundary#function-adduntwinnededge)**(const [PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge)< dim > * link) |
| void | **[removeUntwinnedEdge](structmodel_1_1_periodic_patch_boundary#function-removeuntwinnededge)**(const [PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge)< dim > * link) |
| [NodeCointainerType](structmodel_1_1_periodic_patch_boundary#typedef-nodecointainertype) & | **[nodes](structmodel_1_1_periodic_patch_boundary#function-nodes)**() |
| const [NodeCointainerType](structmodel_1_1_periodic_patch_boundary#typedef-nodecointainertype) & | **[nodes](structmodel_1_1_periodic_patch_boundary#function-nodes)**() const |
| int | **[isInsideOuterBoundary](structmodel_1_1_periodic_patch_boundary#function-isinsideouterboundary)**(const [VectorLowerDim](structmodel_1_1_periodic_patch_boundary#typedef-vectorlowerdim) & test) |
| bool | **[isCompact](structmodel_1_1_periodic_patch_boundary#function-iscompact)**() const |
| double | **[rightHandedArea](structmodel_1_1_periodic_patch_boundary#function-righthandedarea)**(const [std::vector](infinite_displacement_8m#function-vector)< const [PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge)< dim > * > & bnd) |
| bool | **[isRightHandedBoundary](structmodel_1_1_periodic_patch_boundary#function-isrighthandedboundary)**(const [std::vector](infinite_displacement_8m#function-vector)< const [PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge)< dim > * > & bnd) |
| [VectorLowerDim](structmodel_1_1_periodic_patch_boundary#typedef-vectorlowerdim) | **[getLocalPosition](structmodel_1_1_periodic_patch_boundary#function-getlocalposition)**(const [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim) & point, const [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim) & shift) const |
| [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim) | **[getGlobalPosition](structmodel_1_1_periodic_patch_boundary#function-getglobalposition)**(const [VectorLowerDim](structmodel_1_1_periodic_patch_boundary#typedef-vectorlowerdim) & point) const |
| std::shared_ptr< [PeriodicPlaneNode](classmodel_1_1_periodic_plane_node)< dim > > | **[getSharedNode](structmodel_1_1_periodic_patch_boundary#function-getsharednode)**(const [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim) & pointDim, const [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim) & shift) |
| std::shared_ptr< [PeriodicPlanePatch](structmodel_1_1_periodic_plane_patch)< dim > > | **[getPatch](structmodel_1_1_periodic_patch_boundary#function-getpatch)**(const [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim) & shift) |
| [GlidePlaneKey](namespacemodel#using-glideplanekey)< dim > | **[getGlidePlaneKey](structmodel_1_1_periodic_patch_boundary#function-getglideplanekey)**(const [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim) & shift) |
| std::shared_ptr< [GlidePlane](structmodel_1_1_glide_plane)< dim > > | **[getGlidePlane](structmodel_1_1_periodic_patch_boundary#function-getglideplane)**(const [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim) & shift) |
| const [PatchContainerType](structmodel_1_1_periodic_patch_boundary#typedef-patchcontainertype) & | **[patches](structmodel_1_1_periodic_patch_boundary#function-patches)**() const |
| [PatchContainerType](structmodel_1_1_periodic_patch_boundary#typedef-patchcontainertype) & | **[patches](structmodel_1_1_periodic_patch_boundary#function-patches)**() |
| [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim) | **[rightHandedNormal](structmodel_1_1_periodic_patch_boundary#function-righthandednormal)**(const [std::vector](infinite_displacement_8m#function-vector)< const [PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge)< dim > * > & bnd) |
| [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim) | **[rightHandedNormal](structmodel_1_1_periodic_patch_boundary#function-righthandednormal)**(const [std::vector](infinite_displacement_8m#function-vector)< const [PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge)< dim > * > & bnd) |

**Public Attributes inherited from [model::PeriodicPatchBoundary< dim >](structmodel_1_1_periodic_patch_boundary)**

|                | Name           |
| -------------- | -------------- |
| [BoundariesContainerType](structmodel_1_1_periodic_patch_boundary#typedef-boundariescontainertype) | **[_outerBoundaries](structmodel_1_1_periodic_patch_boundary#variable--outerboundaries)**  |
| [BoundariesContainerType](structmodel_1_1_periodic_patch_boundary#typedef-boundariescontainertype) | **[_innerBoundaries](structmodel_1_1_periodic_patch_boundary#variable--innerboundaries)**  |

**Public Types inherited from [model::PeriodicPatchBoundary< dim >](structmodel_1_1_periodic_patch_boundary)**

|                | Name           |
| -------------- | -------------- |
| typedef [KeyConstructableWeakPtrFactory](structmodel_1_1_key_constructable_weak_ptr_factory)< [PeriodicPatchBoundary](structmodel_1_1_periodic_patch_boundary)< dim >, [PeriodicPlaneNode](classmodel_1_1_periodic_plane_node)< dim >, typename [PeriodicPlaneNode](classmodel_1_1_periodic_plane_node)< dim >::CompareType > | **[NodeCointainerType](structmodel_1_1_periodic_patch_boundary#typedef-nodecointainertype)**  |
| typedef [KeyConstructableWeakPtrFactory](structmodel_1_1_key_constructable_weak_ptr_factory)< [PeriodicPatchBoundary](structmodel_1_1_periodic_patch_boundary)< dim >, [PeriodicPlanePatch](structmodel_1_1_periodic_plane_patch)< dim >, typename [PeriodicPlanePatch](structmodel_1_1_periodic_plane_patch)< dim >::CompareType > | **[PatchContainerType](structmodel_1_1_periodic_patch_boundary#typedef-patchcontainertype)**  |
| typedef [KeyConstructableWeakPtrFactory](structmodel_1_1_key_constructable_weak_ptr_factory)< [PeriodicPatchBoundary](structmodel_1_1_periodic_patch_boundary)< dim >, [PeriodicPlaneNode](classmodel_1_1_periodic_plane_node)< dim >, typename [PeriodicPlaneNode](classmodel_1_1_periodic_plane_node)< dim >::CompareType > | **[NodeCointainerType](structmodel_1_1_periodic_patch_boundary#typedef-nodecointainertype)**  |
| typedef [KeyConstructableWeakPtrFactory](structmodel_1_1_key_constructable_weak_ptr_factory)< [PeriodicPatchBoundary](structmodel_1_1_periodic_patch_boundary)< dim >, [PeriodicPlanePatch](structmodel_1_1_periodic_plane_patch)< dim >, typename [PeriodicPlanePatch](structmodel_1_1_periodic_plane_patch)< dim >::CompareType > | **[PatchContainerType](structmodel_1_1_periodic_patch_boundary#typedef-patchcontainertype)**  |

**Public Functions inherited from [model::PeriodicPatchBoundary< dim >](structmodel_1_1_periodic_patch_boundary)**

|                | Name           |
| -------------- | -------------- |
| | **[PeriodicPatchBoundary](structmodel_1_1_periodic_patch_boundary#function-periodicpatchboundary)**([GlidePlaneFactory](structmodel_1_1_glide_plane_factory)< dim > & glidePlaneFactory_in, const std::shared_ptr< [GlidePlane](structmodel_1_1_glide_plane)< dim >> & referencePlane_in) |
| void | **[createNewBoundary](structmodel_1_1_periodic_patch_boundary#function-createnewboundary)**(const [PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge)< dim > * currentEdge, [UntwinnedEdgeContainerType](structmodel_1_1_periodic_patch_boundary#typedef-untwinnededgecontainertype) & untwinnedCopy) |
| void | **[updateBoundaries](structmodel_1_1_periodic_patch_boundary#function-updateboundaries)**() |
| [BoundariesContainerType](structmodel_1_1_periodic_patch_boundary#typedef-boundariescontainertype) & | **[outerBoundaries](structmodel_1_1_periodic_patch_boundary#function-outerboundaries)**() |
| const [BoundariesContainerType](structmodel_1_1_periodic_patch_boundary#typedef-boundariescontainertype) & | **[outerBoundaries](structmodel_1_1_periodic_patch_boundary#function-outerboundaries)**() const |
| [BoundariesContainerType](structmodel_1_1_periodic_patch_boundary#typedef-boundariescontainertype) & | **[innerBoundaries](structmodel_1_1_periodic_patch_boundary#function-innerboundaries)**() |
| const [BoundariesContainerType](structmodel_1_1_periodic_patch_boundary#typedef-boundariescontainertype) & | **[innerBoundaries](structmodel_1_1_periodic_patch_boundary#function-innerboundaries)**() const |
| const [UntwinnedEdgeContainerType](structmodel_1_1_periodic_patch_boundary#typedef-untwinnededgecontainertype) & | **[untwinnedEdges](structmodel_1_1_periodic_patch_boundary#function-untwinnededges)**() const |
| [UntwinnedEdgeContainerType](structmodel_1_1_periodic_patch_boundary#typedef-untwinnededgecontainertype) & | **[untwinnedEdges](structmodel_1_1_periodic_patch_boundary#function-untwinnededges)**() |
| void | **[addUntwinnedEdge](structmodel_1_1_periodic_patch_boundary#function-adduntwinnededge)**(const [PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge)< dim > * link) |
| void | **[removeUntwinnedEdge](structmodel_1_1_periodic_patch_boundary#function-removeuntwinnededge)**(const [PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge)< dim > * link) |
| [NodeCointainerType](structmodel_1_1_periodic_patch_boundary#typedef-nodecointainertype) & | **[nodes](structmodel_1_1_periodic_patch_boundary#function-nodes)**() |
| const [NodeCointainerType](structmodel_1_1_periodic_patch_boundary#typedef-nodecointainertype) & | **[nodes](structmodel_1_1_periodic_patch_boundary#function-nodes)**() const |
| int | **[isInsideOuterBoundary](structmodel_1_1_periodic_patch_boundary#function-isinsideouterboundary)**(const [VectorLowerDim](structmodel_1_1_periodic_patch_boundary#typedef-vectorlowerdim) & test) |
| bool | **[isCompact](structmodel_1_1_periodic_patch_boundary#function-iscompact)**() const |
| double | **[rightHandedArea](structmodel_1_1_periodic_patch_boundary#function-righthandedarea)**(const [std::vector](infinite_displacement_8m#function-vector)< const [PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge)< dim > * > & bnd) |
| bool | **[isRightHandedBoundary](structmodel_1_1_periodic_patch_boundary#function-isrighthandedboundary)**(const [std::vector](infinite_displacement_8m#function-vector)< const [PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge)< dim > * > & bnd) |
| [VectorLowerDim](structmodel_1_1_periodic_patch_boundary#typedef-vectorlowerdim) | **[getLocalPosition](structmodel_1_1_periodic_patch_boundary#function-getlocalposition)**(const [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim) & point, const [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim) & shift) const |
| [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim) | **[getGlobalPosition](structmodel_1_1_periodic_patch_boundary#function-getglobalposition)**(const [VectorLowerDim](structmodel_1_1_periodic_patch_boundary#typedef-vectorlowerdim) & point) const |
| std::shared_ptr< [PeriodicPlaneNode](classmodel_1_1_periodic_plane_node)< dim > > | **[getSharedNode](structmodel_1_1_periodic_patch_boundary#function-getsharednode)**(const [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim) & pointDim, const [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim) & shift) |
| std::shared_ptr< [PeriodicPlanePatch](structmodel_1_1_periodic_plane_patch)< dim > > | **[getPatch](structmodel_1_1_periodic_patch_boundary#function-getpatch)**(const [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim) & shift) |
| [GlidePlaneKey](namespacemodel#using-glideplanekey)< dim > | **[getGlidePlaneKey](structmodel_1_1_periodic_patch_boundary#function-getglideplanekey)**(const [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim) & shift) |
| std::shared_ptr< [GlidePlane](structmodel_1_1_glide_plane)< dim > > | **[getGlidePlane](structmodel_1_1_periodic_patch_boundary#function-getglideplane)**(const [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim) & shift) |
| const [PatchContainerType](structmodel_1_1_periodic_patch_boundary#typedef-patchcontainertype) & | **[patches](structmodel_1_1_periodic_patch_boundary#function-patches)**() const |
| [PatchContainerType](structmodel_1_1_periodic_patch_boundary#typedef-patchcontainertype) & | **[patches](structmodel_1_1_periodic_patch_boundary#function-patches)**() |
| | **[PeriodicPatchBoundary](structmodel_1_1_periodic_patch_boundary#function-periodicpatchboundary)**([GlidePlaneFactory](structmodel_1_1_glide_plane_factory)< dim > & glidePlaneFactory_in, const std::shared_ptr< [GlidePlane](structmodel_1_1_glide_plane)< dim >> & referencePlane_in) |
| void | **[createNewBoundary](structmodel_1_1_periodic_patch_boundary#function-createnewboundary)**(const [PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge)< dim > * currentEdge, [UntwinnedEdgeContainerType](structmodel_1_1_periodic_patch_boundary#typedef-untwinnededgecontainertype) & untwinnedCopy) |
| void | **[updateBoundaries](structmodel_1_1_periodic_patch_boundary#function-updateboundaries)**() |
| [BoundariesContainerType](structmodel_1_1_periodic_patch_boundary#typedef-boundariescontainertype) & | **[outerBoundaries](structmodel_1_1_periodic_patch_boundary#function-outerboundaries)**() |
| const [BoundariesContainerType](structmodel_1_1_periodic_patch_boundary#typedef-boundariescontainertype) & | **[outerBoundaries](structmodel_1_1_periodic_patch_boundary#function-outerboundaries)**() const |
| [BoundariesContainerType](structmodel_1_1_periodic_patch_boundary#typedef-boundariescontainertype) & | **[innerBoundaries](structmodel_1_1_periodic_patch_boundary#function-innerboundaries)**() |
| const [BoundariesContainerType](structmodel_1_1_periodic_patch_boundary#typedef-boundariescontainertype) & | **[innerBoundaries](structmodel_1_1_periodic_patch_boundary#function-innerboundaries)**() const |
| const [UntwinnedEdgeContainerType](structmodel_1_1_periodic_patch_boundary#typedef-untwinnededgecontainertype) & | **[untwinnedEdges](structmodel_1_1_periodic_patch_boundary#function-untwinnededges)**() const |
| [UntwinnedEdgeContainerType](structmodel_1_1_periodic_patch_boundary#typedef-untwinnededgecontainertype) & | **[untwinnedEdges](structmodel_1_1_periodic_patch_boundary#function-untwinnededges)**() |
| void | **[addUntwinnedEdge](structmodel_1_1_periodic_patch_boundary#function-adduntwinnededge)**(const [PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge)< dim > * link) |
| void | **[removeUntwinnedEdge](structmodel_1_1_periodic_patch_boundary#function-removeuntwinnededge)**(const [PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge)< dim > * link) |
| [NodeCointainerType](structmodel_1_1_periodic_patch_boundary#typedef-nodecointainertype) & | **[nodes](structmodel_1_1_periodic_patch_boundary#function-nodes)**() |
| const [NodeCointainerType](structmodel_1_1_periodic_patch_boundary#typedef-nodecointainertype) & | **[nodes](structmodel_1_1_periodic_patch_boundary#function-nodes)**() const |
| int | **[isInsideOuterBoundary](structmodel_1_1_periodic_patch_boundary#function-isinsideouterboundary)**(const [VectorLowerDim](structmodel_1_1_periodic_patch_boundary#typedef-vectorlowerdim) & test) |
| bool | **[isCompact](structmodel_1_1_periodic_patch_boundary#function-iscompact)**() const |
| double | **[rightHandedArea](structmodel_1_1_periodic_patch_boundary#function-righthandedarea)**(const [std::vector](infinite_displacement_8m#function-vector)< const [PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge)< dim > * > & bnd) |
| bool | **[isRightHandedBoundary](structmodel_1_1_periodic_patch_boundary#function-isrighthandedboundary)**(const [std::vector](infinite_displacement_8m#function-vector)< const [PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge)< dim > * > & bnd) |
| [VectorLowerDim](structmodel_1_1_periodic_patch_boundary#typedef-vectorlowerdim) | **[getLocalPosition](structmodel_1_1_periodic_patch_boundary#function-getlocalposition)**(const [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim) & point, const [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim) & shift) const |
| [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim) | **[getGlobalPosition](structmodel_1_1_periodic_patch_boundary#function-getglobalposition)**(const [VectorLowerDim](structmodel_1_1_periodic_patch_boundary#typedef-vectorlowerdim) & point) const |
| std::shared_ptr< [PeriodicPlaneNode](classmodel_1_1_periodic_plane_node)< dim > > | **[getSharedNode](structmodel_1_1_periodic_patch_boundary#function-getsharednode)**(const [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim) & pointDim, const [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim) & shift) |
| std::shared_ptr< [PeriodicPlanePatch](structmodel_1_1_periodic_plane_patch)< dim > > | **[getPatch](structmodel_1_1_periodic_patch_boundary#function-getpatch)**(const [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim) & shift) |
| [GlidePlaneKey](namespacemodel#using-glideplanekey)< dim > | **[getGlidePlaneKey](structmodel_1_1_periodic_patch_boundary#function-getglideplanekey)**(const [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim) & shift) |
| std::shared_ptr< [GlidePlane](structmodel_1_1_glide_plane)< dim > > | **[getGlidePlane](structmodel_1_1_periodic_patch_boundary#function-getglideplane)**(const [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim) & shift) |
| const [PatchContainerType](structmodel_1_1_periodic_patch_boundary#typedef-patchcontainertype) & | **[patches](structmodel_1_1_periodic_patch_boundary#function-patches)**() const |
| [PatchContainerType](structmodel_1_1_periodic_patch_boundary#typedef-patchcontainertype) & | **[patches](structmodel_1_1_periodic_patch_boundary#function-patches)**() |
| [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim) | **[rightHandedNormal](structmodel_1_1_periodic_patch_boundary#function-righthandednormal)**(const [std::vector](infinite_displacement_8m#function-vector)< const [PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge)< dim > * > & bnd) |
| [VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim) | **[rightHandedNormal](structmodel_1_1_periodic_patch_boundary#function-righthandednormal)**(const [std::vector](infinite_displacement_8m#function-vector)< const [PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge)< dim > * > & bnd) |

**Public Attributes inherited from [model::PeriodicPatchBoundary< dim >](structmodel_1_1_periodic_patch_boundary)**

|                | Name           |
| -------------- | -------------- |
| [BoundariesContainerType](structmodel_1_1_periodic_patch_boundary#typedef-boundariescontainertype) | **[_outerBoundaries](structmodel_1_1_periodic_patch_boundary#variable--outerboundaries)**  |
| [BoundariesContainerType](structmodel_1_1_periodic_patch_boundary#typedef-boundariescontainertype) | **[_innerBoundaries](structmodel_1_1_periodic_patch_boundary#variable--innerboundaries)**  |

**Public Functions inherited from [model::StaticID< PeriodicPatchBoundary< dim > >](classmodel_1_1_static_i_d)**

|                | Name           |
| -------------- | -------------- |
| | **[StaticID](classmodel_1_1_static_i_d#function-staticid)**() |
| | **[StaticID](classmodel_1_1_static_i_d#function-staticid)**(const [StaticID](classmodel_1_1_static_i_d) & ) |
| size_t | **[nextID](classmodel_1_1_static_i_d#function-nextid)**() |
| size_t & | **[get_count](classmodel_1_1_static_i_d#function-get-count)**() |
| void | **[set_count](classmodel_1_1_static_i_d#function-set-count)**(const size_t & newCount) |
| void | **[force_count](classmodel_1_1_static_i_d#function-force-count)**(const size_t & newCount) |
| void | **[set_increment](classmodel_1_1_static_i_d#function-set-increment)**(const size_t & newIncrement) |

**Public Attributes inherited from [model::StaticID< PeriodicPatchBoundary< dim > >](classmodel_1_1_static_i_d)**

|                | Name           |
| -------------- | -------------- |
| const size_t | **[sID](classmodel_1_1_static_i_d#variable-sid)** <br>The static ID of this.  |

**Public Types inherited from [model::KeyConstructableWeakPtrFactory< PeriodicPatchBoundary< dim >, PeriodicPlaneNode< dim >, PeriodicPlaneNode< dim >::CompareType >](structmodel_1_1_key_constructable_weak_ptr_factory)**

|                | Name           |
| -------------- | -------------- |
| typedef std::weak_ptr< ValueType > | **[WeakPtrType](structmodel_1_1_key_constructable_weak_ptr_factory#typedef-weakptrtype)**  |
| typedef std::shared_ptr< ValueType > | **[SharedPtrType](structmodel_1_1_key_constructable_weak_ptr_factory#typedef-sharedptrtype)**  |

**Public Functions inherited from [model::KeyConstructableWeakPtrFactory< PeriodicPatchBoundary< dim >, PeriodicPlaneNode< dim >, PeriodicPlaneNode< dim >::CompareType >](structmodel_1_1_key_constructable_weak_ptr_factory)**

|                | Name           |
| -------------- | -------------- |
| [SharedPtrType](structmodel_1_1_key_constructable_weak_ptr_factory#typedef-sharedptrtype) | **[getFromKey](structmodel_1_1_key_constructable_weak_ptr_factory#function-getfromkey)**(const [KeyType](structmodel_1_1_key_constructable_weak_ptr_factory#typedef-keytype) & key) |


## Detailed Description

```cpp
template <int dim>
class model::PeriodicGlidePlane;
```

## Public Types Documentation

### typedef MatrixDim

```cpp
typedef Eigen::Matrix<double,dim,dim> model::PeriodicGlidePlane< dim >::MatrixDim;
```


### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,dim,1> model::PeriodicGlidePlane< dim >::VectorDim;
```


### typedef VectorDimI

```cpp
typedef Eigen::Matrix<long int, dim, 1> model::PeriodicGlidePlane< dim >::VectorDimI;
```


### typedef VectorLowerDim

```cpp
typedef Eigen::Matrix<double,dim-1,1> model::PeriodicGlidePlane< dim >::VectorLowerDim;
```


### typedef UntwinnedEdgeContainerType

```cpp
typedef std::set<const PeriodicPlaneEdge<dim>*> model::PeriodicGlidePlane< dim >::UntwinnedEdgeContainerType;
```


### typedef BoundaryContainerType

```cpp
typedef std::vector<const PeriodicPlaneEdge<dim>*> model::PeriodicGlidePlane< dim >::BoundaryContainerType;
```


### typedef BoundariesContainerType

```cpp
typedef std::vector<BoundaryContainerType> model::PeriodicGlidePlane< dim >::BoundariesContainerType;
```


### typedef PeriodicGlidePlaneFactoryType

```cpp
typedef PeriodicGlidePlaneFactory<dim> model::PeriodicGlidePlane< dim >::PeriodicGlidePlaneFactoryType;
```


### typedef GlidePlaneType

```cpp
typedef GlidePlane<dim> model::PeriodicGlidePlane< dim >::GlidePlaneType;
```


### typedef KeyType

```cpp
typedef GlidePlaneType::KeyType model::PeriodicGlidePlane< dim >::KeyType;
```


### typedef MatrixDim

```cpp
typedef Eigen::Matrix<double,dim,dim> model::PeriodicGlidePlane< dim >::MatrixDim;
```


### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,dim,1> model::PeriodicGlidePlane< dim >::VectorDim;
```


### typedef VectorDimI

```cpp
typedef Eigen::Matrix<long int, dim, 1> model::PeriodicGlidePlane< dim >::VectorDimI;
```


### typedef VectorLowerDim

```cpp
typedef Eigen::Matrix<double,dim-1,1> model::PeriodicGlidePlane< dim >::VectorLowerDim;
```


### typedef UntwinnedEdgeContainerType

```cpp
typedef std::set<const PeriodicPlaneEdge<dim>*> model::PeriodicGlidePlane< dim >::UntwinnedEdgeContainerType;
```


### typedef BoundaryContainerType

```cpp
typedef std::vector<const PeriodicPlaneEdge<dim>*> model::PeriodicGlidePlane< dim >::BoundaryContainerType;
```


### typedef BoundariesContainerType

```cpp
typedef std::vector<BoundaryContainerType> model::PeriodicGlidePlane< dim >::BoundariesContainerType;
```


### typedef PeriodicGlidePlaneFactoryType

```cpp
typedef PeriodicGlidePlaneFactory<dim> model::PeriodicGlidePlane< dim >::PeriodicGlidePlaneFactoryType;
```


### typedef GlidePlaneType

```cpp
typedef GlidePlane<dim> model::PeriodicGlidePlane< dim >::GlidePlaneType;
```


### typedef KeyType

```cpp
typedef GlidePlaneType::KeyType model::PeriodicGlidePlane< dim >::KeyType;
```


## Public Functions Documentation

### function PeriodicGlidePlane

```cpp
PeriodicGlidePlane(
    PeriodicGlidePlaneFactoryType *const pgpf,
    const KeyType & key_in
)
```


### function print

```cpp
void print()
```


### function polygonPatchIntersection

```cpp
template <typename T >
std::vector< std::tuple< VectorLowerDim, VectorDim, std::pair< short int, short int >, std::map< VectorDim, std::set< std::pair< short int, short int > >, CompareVectorsByComponent< double, dim, float > >, size_t,const T *const  > > polygonPatchIntersection(
    const std::vector< std::pair< VectorDim, const T *const >> & polyPoints,
    const bool & intersectInternalNodes =false
)
```


### function polygonPatchIntersection

```cpp
template <typename T >
std::vector< std::tuple< VectorLowerDim, VectorDim, std::pair< short int, short int >, std::map< VectorDim, std::set< std::pair< short int, short int > >, CompareVectorsByComponent< double, dim, float > >, size_t,const T *const  > > polygonPatchIntersection(
    const std::vector< std::pair< VectorLowerDim, const T *const >> & polyPoints,
    const bool & intersectInternalNodes =false
)
```


### function findPatch

```cpp
std::pair< VectorDim, bool > findPatch(
    const VectorLowerDim & ,
    const VectorDim & 
)
```


### function filledPatches

```cpp
std::vector< std::shared_ptr< PeriodicPlanePatch< dim > > > filledPatches(
    const std::vector< VectorDim > & patchShifts
)
```


### function PeriodicGlidePlane

```cpp
PeriodicGlidePlane(
    PeriodicGlidePlaneFactoryType *const pgpf,
    const KeyType & key_in
)
```


### function print

```cpp
void print()
```


### function polygonPatchIntersection

```cpp
template <typename T >
std::vector< std::tuple< VectorLowerDim, VectorDim, std::pair< short int, short int >, std::map< VectorDim, std::set< std::pair< short int, short int > >, CompareVectorsByComponent< double, dim, float > >, size_t,const T *const  > > polygonPatchIntersection(
    const std::vector< std::pair< VectorDim, const T *const >> & polyPoints,
    const bool & intersectInternalNodes
)
```


### function polygonPatchIntersection

```cpp
template <typename T >
std::vector< std::tuple< VectorLowerDim, VectorDim, std::pair< short int, short int >, std::map< VectorDim, std::set< std::pair< short int, short int > >, CompareVectorsByComponent< double, dim, float > >, size_t,const T *const  > > polygonPatchIntersection(
    const std::vector< std::pair< VectorLowerDim, const T *const >> & polyPoints,
    const bool & intersectInternalNodes
)
```


### function polygonPatchIntersection

```cpp
template <typename T >
std::vector< std::tuple< VectorLowerDim, VectorDim, std::pair< short int, short int >, std::map< VectorDim, std::set< std::pair< short int, short int > >, CompareVectorsByComponent< double, dim, float > >, size_t,const T *const  > > polygonPatchIntersection(
    const std::vector< std::pair< VectorDim, const T *const >> & polyPoints,
    const bool & intersectInternalNodes,
    std::set< const PlanarMeshFace< dim > * > & usedFaces
)
```


### function polygonPatchIntersection

```cpp
template <typename T >
std::vector< std::tuple< VectorLowerDim, VectorDim, std::pair< short int, short int >, std::map< VectorDim, std::set< std::pair< short int, short int > >, CompareVectorsByComponent< double, dim, float > >, size_t,const T *const  > > polygonPatchIntersection(
    const std::vector< std::pair< VectorLowerDim, const T *const >> & polyPoints,
    const bool & intersectInternalNodes,
    std::set< const PlanarMeshFace< dim > * > & usedFaces
)
```


### function findPatch

```cpp
std::pair< VectorDim, bool > findPatch(
    const VectorLowerDim & ,
    const VectorDim & 
)
```


### function filledPatches

```cpp
std::vector< std::shared_ptr< PeriodicPlanePatch< dim > > > filledPatches(
    const std::vector< VectorDim > & patchShifts
)
```


### function polygonPatchIntersection

```cpp
template <typename T >
std::vector< std::tuple< typename PeriodicGlidePlane< dim >::VectorLowerDim, typename PeriodicGlidePlane< dim >::VectorDim, std::pair< short int, short int >, std::map< typename PeriodicGlidePlane< dim >::VectorDim, std::set< std::pair< short int, short int > >, CompareVectorsByComponent< double, dim, float > >, size_t, const T *const  > > polygonPatchIntersection(
    const std::vector< std::pair< VectorDim, const T *const >> & polyPoints,
    const bool & intersectInternalNodes
)
```


### function polygonPatchIntersection

```cpp
template <typename T >
std::vector< std::tuple< typename PeriodicGlidePlane< dim >::VectorLowerDim, typename PeriodicGlidePlane< dim >::VectorDim, std::pair< short int, short int >, std::map< typename PeriodicGlidePlane< dim >::VectorDim, std::set< std::pair< short int, short int > >, CompareVectorsByComponent< double, dim, float > >, size_t, const T *const  > > polygonPatchIntersection(
    const std::vector< std::pair< VectorLowerDim, const T *const >> & polyPoints,
    const bool & intersectInternalNodes
)
```


### function polygonPatchIntersection

```cpp
template <typename T >
std::vector< std::tuple< typename PeriodicGlidePlane< dim >::VectorLowerDim, typename PeriodicGlidePlane< dim >::VectorDim, std::pair< short int, short int >, std::map< typename PeriodicGlidePlane< dim >::VectorDim, std::set< std::pair< short int, short int > >, CompareVectorsByComponent< double, dim, float > >, size_t, const T *const  > > polygonPatchIntersection(
    const std::vector< std::pair< VectorDim, const T *const >> & polyPoints,
    const bool & intersectInternalNodes,
    std::set< const PlanarMeshFace< dim > * > & usedFaces
)
```


### function polygonPatchIntersection

```cpp
template <typename T >
std::vector< std::tuple< typename PeriodicGlidePlane< dim >::VectorLowerDim, typename PeriodicGlidePlane< dim >::VectorDim, std::pair< short int, short int >, std::map< typename PeriodicGlidePlane< dim >::VectorDim, std::set< std::pair< short int, short int > >, CompareVectorsByComponent< double, dim, float > >, size_t, const T *const  > > polygonPatchIntersection(
    const std::vector< std::pair< VectorLowerDim, const T *const >> & polyPoints,
    const bool & intersectInternalNodes,
    std::set< const PlanarMeshFace< dim > * > & usedFaces
)
```


## Public Attributes Documentation

### variable glidePlaneFactory

```cpp
GlidePlaneFactory< dim > & glidePlaneFactory;
```


### variable periodicGlidePlaneFactory

```cpp
PeriodicGlidePlaneFactoryType & periodicGlidePlaneFactory;
```


### variable referencePlane

```cpp
const std::shared_ptr< GlidePlane< dim > > referencePlane;
```


-------------------------------

Updated on 2026-08-12 at 15:59:17 +0000
