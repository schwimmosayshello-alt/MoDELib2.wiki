---
title: model::PeriodicGlidePlane

---

# model::PeriodicGlidePlane



 [More...](#detailed-description)


`#include <PeriodicGlidePlane.h>`

Inherits from [model::PeriodicPatchBoundary< dim >](Classes/structmodel_1_1_periodic_patch_boundary.md), [model::PeriodicPatchBoundary< dim >](Classes/structmodel_1_1_periodic_patch_boundary.md), [model::StaticID< PeriodicPatchBoundary< dim > >](Classes/classmodel_1_1_static_i_d.md), [model::KeyConstructableWeakPtrFactory< PeriodicPatchBoundary< dim >, PeriodicPlaneNode< dim >, PeriodicPlaneNode< dim >::CompareType >](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md), std::set< const PeriodicPlaneEdge< dim > * >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDim](Classes/classmodel_1_1_periodic_glide_plane.md#typedef-matrixdim)**  |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](Classes/classmodel_1_1_periodic_glide_plane.md#typedef-vectordim)**  |
| typedef Eigen::Matrix< long int, dim, 1 > | **[VectorDimI](Classes/classmodel_1_1_periodic_glide_plane.md#typedef-vectordimi)**  |
| typedef Eigen::Matrix< double, dim-1, 1 > | **[VectorLowerDim](Classes/classmodel_1_1_periodic_glide_plane.md#typedef-vectorlowerdim)**  |
| typedef std::set< const [PeriodicPlaneEdge](Classes/structmodel_1_1_periodic_plane_edge.md)< dim > * > | **[UntwinnedEdgeContainerType](Classes/classmodel_1_1_periodic_glide_plane.md#typedef-untwinnededgecontainertype)**  |
| typedef [std::vector](Files/infinite_displacement_8m.md#function-vector)< const [PeriodicPlaneEdge](Classes/structmodel_1_1_periodic_plane_edge.md)< dim > * > | **[BoundaryContainerType](Classes/classmodel_1_1_periodic_glide_plane.md#typedef-boundarycontainertype)**  |
| typedef [std::vector](Files/infinite_displacement_8m.md#function-vector)< [BoundaryContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-boundarycontainertype) > | **[BoundariesContainerType](Classes/classmodel_1_1_periodic_glide_plane.md#typedef-boundariescontainertype)**  |
| typedef [PeriodicGlidePlaneFactory](Classes/structmodel_1_1_periodic_glide_plane_factory.md)< dim > | **[PeriodicGlidePlaneFactoryType](Classes/classmodel_1_1_periodic_glide_plane.md#typedef-periodicglideplanefactorytype)**  |
| typedef [GlidePlane](Classes/structmodel_1_1_glide_plane.md)< dim > | **[GlidePlaneType](Classes/classmodel_1_1_periodic_glide_plane.md#typedef-glideplanetype)**  |
| typedef [GlidePlaneType::KeyType](Classes/structmodel_1_1_glide_plane.md#typedef-keytype) | **[KeyType](Classes/classmodel_1_1_periodic_glide_plane.md#typedef-keytype)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDim](Classes/classmodel_1_1_periodic_glide_plane.md#typedef-matrixdim)**  |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](Classes/classmodel_1_1_periodic_glide_plane.md#typedef-vectordim)**  |
| typedef Eigen::Matrix< long int, dim, 1 > | **[VectorDimI](Classes/classmodel_1_1_periodic_glide_plane.md#typedef-vectordimi)**  |
| typedef Eigen::Matrix< double, dim-1, 1 > | **[VectorLowerDim](Classes/classmodel_1_1_periodic_glide_plane.md#typedef-vectorlowerdim)**  |
| typedef std::set< const [PeriodicPlaneEdge](Classes/structmodel_1_1_periodic_plane_edge.md)< dim > * > | **[UntwinnedEdgeContainerType](Classes/classmodel_1_1_periodic_glide_plane.md#typedef-untwinnededgecontainertype)**  |
| typedef [std::vector](Files/infinite_displacement_8m.md#function-vector)< const [PeriodicPlaneEdge](Classes/structmodel_1_1_periodic_plane_edge.md)< dim > * > | **[BoundaryContainerType](Classes/classmodel_1_1_periodic_glide_plane.md#typedef-boundarycontainertype)**  |
| typedef [std::vector](Files/infinite_displacement_8m.md#function-vector)< [BoundaryContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-boundarycontainertype) > | **[BoundariesContainerType](Classes/classmodel_1_1_periodic_glide_plane.md#typedef-boundariescontainertype)**  |
| typedef [PeriodicGlidePlaneFactory](Classes/structmodel_1_1_periodic_glide_plane_factory.md)< dim > | **[PeriodicGlidePlaneFactoryType](Classes/classmodel_1_1_periodic_glide_plane.md#typedef-periodicglideplanefactorytype)**  |
| typedef [GlidePlane](Classes/structmodel_1_1_glide_plane.md)< dim > | **[GlidePlaneType](Classes/classmodel_1_1_periodic_glide_plane.md#typedef-glideplanetype)**  |
| typedef [GlidePlaneType::KeyType](Classes/structmodel_1_1_glide_plane.md#typedef-keytype) | **[KeyType](Classes/classmodel_1_1_periodic_glide_plane.md#typedef-keytype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PeriodicGlidePlane](Classes/classmodel_1_1_periodic_glide_plane.md#function-periodicglideplane)**([PeriodicGlidePlaneFactoryType](Classes/classmodel_1_1_periodic_glide_plane.md#typedef-periodicglideplanefactorytype) *const pgpf, const [KeyType](Classes/classmodel_1_1_periodic_glide_plane.md#typedef-keytype) & key_in) |
| void | **[print](Classes/classmodel_1_1_periodic_glide_plane.md#function-print)**() |
| template <typename T \> <br>[std::vector](Files/infinite_displacement_8m.md#function-vector)< std::tuple< [VectorLowerDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectorlowerdim), [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim), std::pair< short int, short int >, std::map< [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim), std::set< std::pair< short int, short int > >, [CompareVectorsByComponent](Classes/structmodel_1_1_compare_vectors_by_component.md)< double, dim, float > >, size_t,const T *const  > > | **[polygonPatchIntersection](Classes/classmodel_1_1_periodic_glide_plane.md#function-polygonpatchintersection)**(const [std::vector](Files/infinite_displacement_8m.md#function-vector)< std::pair< [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim), const T *const >> & polyPoints, const bool & intersectInternalNodes =false) |
| template <typename T \> <br>[std::vector](Files/infinite_displacement_8m.md#function-vector)< std::tuple< [VectorLowerDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectorlowerdim), [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim), std::pair< short int, short int >, std::map< [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim), std::set< std::pair< short int, short int > >, [CompareVectorsByComponent](Classes/structmodel_1_1_compare_vectors_by_component.md)< double, dim, float > >, size_t,const T *const  > > | **[polygonPatchIntersection](Classes/classmodel_1_1_periodic_glide_plane.md#function-polygonpatchintersection)**(const [std::vector](Files/infinite_displacement_8m.md#function-vector)< std::pair< [VectorLowerDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectorlowerdim), const T *const >> & polyPoints, const bool & intersectInternalNodes =false) |
| std::pair< [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim), bool > | **[findPatch](Classes/classmodel_1_1_periodic_glide_plane.md#function-findpatch)**(const [VectorLowerDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectorlowerdim) & , const [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim) & ) |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< std::shared_ptr< [PeriodicPlanePatch](Classes/structmodel_1_1_periodic_plane_patch.md)< dim > > > | **[filledPatches](Classes/classmodel_1_1_periodic_glide_plane.md#function-filledpatches)**(const [std::vector](Files/infinite_displacement_8m.md#function-vector)< [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim) > & patchShifts) |
| | **[PeriodicGlidePlane](Classes/classmodel_1_1_periodic_glide_plane.md#function-periodicglideplane)**([PeriodicGlidePlaneFactoryType](Classes/classmodel_1_1_periodic_glide_plane.md#typedef-periodicglideplanefactorytype) *const pgpf, const [KeyType](Classes/classmodel_1_1_periodic_glide_plane.md#typedef-keytype) & key_in) |
| void | **[print](Classes/classmodel_1_1_periodic_glide_plane.md#function-print)**() |
| template <typename T \> <br>[std::vector](Files/infinite_displacement_8m.md#function-vector)< std::tuple< [VectorLowerDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectorlowerdim), [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim), std::pair< short int, short int >, std::map< [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim), std::set< std::pair< short int, short int > >, [CompareVectorsByComponent](Classes/structmodel_1_1_compare_vectors_by_component.md)< double, dim, float > >, size_t,const T *const  > > | **[polygonPatchIntersection](Classes/classmodel_1_1_periodic_glide_plane.md#function-polygonpatchintersection)**(const [std::vector](Files/infinite_displacement_8m.md#function-vector)< std::pair< [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim), const T *const >> & polyPoints, const bool & intersectInternalNodes) |
| template <typename T \> <br>[std::vector](Files/infinite_displacement_8m.md#function-vector)< std::tuple< [VectorLowerDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectorlowerdim), [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim), std::pair< short int, short int >, std::map< [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim), std::set< std::pair< short int, short int > >, [CompareVectorsByComponent](Classes/structmodel_1_1_compare_vectors_by_component.md)< double, dim, float > >, size_t,const T *const  > > | **[polygonPatchIntersection](Classes/classmodel_1_1_periodic_glide_plane.md#function-polygonpatchintersection)**(const [std::vector](Files/infinite_displacement_8m.md#function-vector)< std::pair< [VectorLowerDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectorlowerdim), const T *const >> & polyPoints, const bool & intersectInternalNodes) |
| template <typename T \> <br>[std::vector](Files/infinite_displacement_8m.md#function-vector)< std::tuple< [VectorLowerDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectorlowerdim), [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim), std::pair< short int, short int >, std::map< [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim), std::set< std::pair< short int, short int > >, [CompareVectorsByComponent](Classes/structmodel_1_1_compare_vectors_by_component.md)< double, dim, float > >, size_t,const T *const  > > | **[polygonPatchIntersection](Classes/classmodel_1_1_periodic_glide_plane.md#function-polygonpatchintersection)**(const [std::vector](Files/infinite_displacement_8m.md#function-vector)< std::pair< [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim), const T *const >> & polyPoints, const bool & intersectInternalNodes, std::set< const [PlanarMeshFace](Classes/structmodel_1_1_planar_mesh_face.md)< dim > * > & usedFaces) |
| template <typename T \> <br>[std::vector](Files/infinite_displacement_8m.md#function-vector)< std::tuple< [VectorLowerDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectorlowerdim), [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim), std::pair< short int, short int >, std::map< [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim), std::set< std::pair< short int, short int > >, [CompareVectorsByComponent](Classes/structmodel_1_1_compare_vectors_by_component.md)< double, dim, float > >, size_t,const T *const  > > | **[polygonPatchIntersection](Classes/classmodel_1_1_periodic_glide_plane.md#function-polygonpatchintersection)**(const [std::vector](Files/infinite_displacement_8m.md#function-vector)< std::pair< [VectorLowerDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectorlowerdim), const T *const >> & polyPoints, const bool & intersectInternalNodes, std::set< const [PlanarMeshFace](Classes/structmodel_1_1_planar_mesh_face.md)< dim > * > & usedFaces) |
| std::pair< [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim), bool > | **[findPatch](Classes/classmodel_1_1_periodic_glide_plane.md#function-findpatch)**(const [VectorLowerDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectorlowerdim) & , const [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim) & ) |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< std::shared_ptr< [PeriodicPlanePatch](Classes/structmodel_1_1_periodic_plane_patch.md)< dim > > > | **[filledPatches](Classes/classmodel_1_1_periodic_glide_plane.md#function-filledpatches)**(const [std::vector](Files/infinite_displacement_8m.md#function-vector)< [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim) > & patchShifts) |
| template <typename T \> <br>[std::vector](Files/infinite_displacement_8m.md#function-vector)< std::tuple< typename [PeriodicGlidePlane](Classes/classmodel_1_1_periodic_glide_plane.md)< dim >::[VectorLowerDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectorlowerdim), typename [PeriodicGlidePlane](Classes/classmodel_1_1_periodic_glide_plane.md)< dim >::[VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim), std::pair< short int, short int >, std::map< typename [PeriodicGlidePlane](Classes/classmodel_1_1_periodic_glide_plane.md)< dim >::[VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim), std::set< std::pair< short int, short int > >, [CompareVectorsByComponent](Classes/structmodel_1_1_compare_vectors_by_component.md)< double, dim, float > >, size_t, const T *const  > > | **[polygonPatchIntersection](Classes/classmodel_1_1_periodic_glide_plane.md#function-polygonpatchintersection)**(const [std::vector](Files/infinite_displacement_8m.md#function-vector)< std::pair< [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim), const T *const >> & polyPoints, const bool & intersectInternalNodes) |
| template <typename T \> <br>[std::vector](Files/infinite_displacement_8m.md#function-vector)< std::tuple< typename [PeriodicGlidePlane](Classes/classmodel_1_1_periodic_glide_plane.md)< dim >::[VectorLowerDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectorlowerdim), typename [PeriodicGlidePlane](Classes/classmodel_1_1_periodic_glide_plane.md)< dim >::[VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim), std::pair< short int, short int >, std::map< typename [PeriodicGlidePlane](Classes/classmodel_1_1_periodic_glide_plane.md)< dim >::[VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim), std::set< std::pair< short int, short int > >, [CompareVectorsByComponent](Classes/structmodel_1_1_compare_vectors_by_component.md)< double, dim, float > >, size_t, const T *const  > > | **[polygonPatchIntersection](Classes/classmodel_1_1_periodic_glide_plane.md#function-polygonpatchintersection)**(const [std::vector](Files/infinite_displacement_8m.md#function-vector)< std::pair< [VectorLowerDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectorlowerdim), const T *const >> & polyPoints, const bool & intersectInternalNodes) |
| template <typename T \> <br>[std::vector](Files/infinite_displacement_8m.md#function-vector)< std::tuple< typename [PeriodicGlidePlane](Classes/classmodel_1_1_periodic_glide_plane.md)< dim >::[VectorLowerDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectorlowerdim), typename [PeriodicGlidePlane](Classes/classmodel_1_1_periodic_glide_plane.md)< dim >::[VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim), std::pair< short int, short int >, std::map< typename [PeriodicGlidePlane](Classes/classmodel_1_1_periodic_glide_plane.md)< dim >::[VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim), std::set< std::pair< short int, short int > >, [CompareVectorsByComponent](Classes/structmodel_1_1_compare_vectors_by_component.md)< double, dim, float > >, size_t, const T *const  > > | **[polygonPatchIntersection](Classes/classmodel_1_1_periodic_glide_plane.md#function-polygonpatchintersection)**(const [std::vector](Files/infinite_displacement_8m.md#function-vector)< std::pair< [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim), const T *const >> & polyPoints, const bool & intersectInternalNodes, std::set< const [PlanarMeshFace](Classes/structmodel_1_1_planar_mesh_face.md)< dim > * > & usedFaces) |
| template <typename T \> <br>[std::vector](Files/infinite_displacement_8m.md#function-vector)< std::tuple< typename [PeriodicGlidePlane](Classes/classmodel_1_1_periodic_glide_plane.md)< dim >::[VectorLowerDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectorlowerdim), typename [PeriodicGlidePlane](Classes/classmodel_1_1_periodic_glide_plane.md)< dim >::[VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim), std::pair< short int, short int >, std::map< typename [PeriodicGlidePlane](Classes/classmodel_1_1_periodic_glide_plane.md)< dim >::[VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim), std::set< std::pair< short int, short int > >, [CompareVectorsByComponent](Classes/structmodel_1_1_compare_vectors_by_component.md)< double, dim, float > >, size_t, const T *const  > > | **[polygonPatchIntersection](Classes/classmodel_1_1_periodic_glide_plane.md#function-polygonpatchintersection)**(const [std::vector](Files/infinite_displacement_8m.md#function-vector)< std::pair< [VectorLowerDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectorlowerdim), const T *const >> & polyPoints, const bool & intersectInternalNodes, std::set< const [PlanarMeshFace](Classes/structmodel_1_1_planar_mesh_face.md)< dim > * > & usedFaces) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [GlidePlaneFactory](Classes/structmodel_1_1_glide_plane_factory.md)< dim > & | **[glidePlaneFactory](Classes/classmodel_1_1_periodic_glide_plane.md#variable-glideplanefactory)**  |
| [PeriodicGlidePlaneFactoryType](Classes/classmodel_1_1_periodic_glide_plane.md#typedef-periodicglideplanefactorytype) & | **[periodicGlidePlaneFactory](Classes/classmodel_1_1_periodic_glide_plane.md#variable-periodicglideplanefactory)**  |
| const std::shared_ptr< [GlidePlane](Classes/structmodel_1_1_glide_plane.md)< dim > > | **[referencePlane](Classes/classmodel_1_1_periodic_glide_plane.md#variable-referenceplane)**  |

## Additional inherited members

**Public Types inherited from [model::PeriodicPatchBoundary< dim >](Classes/structmodel_1_1_periodic_patch_boundary.md)**

|                | Name           |
| -------------- | -------------- |
| typedef [KeyConstructableWeakPtrFactory](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md)< [PeriodicPatchBoundary](Classes/structmodel_1_1_periodic_patch_boundary.md)< dim >, [PeriodicPlaneNode](Classes/classmodel_1_1_periodic_plane_node.md)< dim >, typename [PeriodicPlaneNode](Classes/classmodel_1_1_periodic_plane_node.md)< dim >::CompareType > | **[NodeCointainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-nodecointainertype)**  |
| typedef [KeyConstructableWeakPtrFactory](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md)< [PeriodicPatchBoundary](Classes/structmodel_1_1_periodic_patch_boundary.md)< dim >, [PeriodicPlanePatch](Classes/structmodel_1_1_periodic_plane_patch.md)< dim >, typename [PeriodicPlanePatch](Classes/structmodel_1_1_periodic_plane_patch.md)< dim >::CompareType > | **[PatchContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-patchcontainertype)**  |
| typedef [KeyConstructableWeakPtrFactory](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md)< [PeriodicPatchBoundary](Classes/structmodel_1_1_periodic_patch_boundary.md)< dim >, [PeriodicPlaneNode](Classes/classmodel_1_1_periodic_plane_node.md)< dim >, typename [PeriodicPlaneNode](Classes/classmodel_1_1_periodic_plane_node.md)< dim >::CompareType > | **[NodeCointainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-nodecointainertype)**  |
| typedef [KeyConstructableWeakPtrFactory](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md)< [PeriodicPatchBoundary](Classes/structmodel_1_1_periodic_patch_boundary.md)< dim >, [PeriodicPlanePatch](Classes/structmodel_1_1_periodic_plane_patch.md)< dim >, typename [PeriodicPlanePatch](Classes/structmodel_1_1_periodic_plane_patch.md)< dim >::CompareType > | **[PatchContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-patchcontainertype)**  |

**Public Functions inherited from [model::PeriodicPatchBoundary< dim >](Classes/structmodel_1_1_periodic_patch_boundary.md)**

|                | Name           |
| -------------- | -------------- |
| | **[PeriodicPatchBoundary](Classes/structmodel_1_1_periodic_patch_boundary.md#function-periodicpatchboundary)**([GlidePlaneFactory](Classes/structmodel_1_1_glide_plane_factory.md)< dim > & glidePlaneFactory_in, const std::shared_ptr< [GlidePlane](Classes/structmodel_1_1_glide_plane.md)< dim >> & referencePlane_in) |
| void | **[createNewBoundary](Classes/structmodel_1_1_periodic_patch_boundary.md#function-createnewboundary)**(const [PeriodicPlaneEdge](Classes/structmodel_1_1_periodic_plane_edge.md)< dim > * currentEdge, [UntwinnedEdgeContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-untwinnededgecontainertype) & untwinnedCopy) |
| void | **[updateBoundaries](Classes/structmodel_1_1_periodic_patch_boundary.md#function-updateboundaries)**() |
| [BoundariesContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-boundariescontainertype) & | **[outerBoundaries](Classes/structmodel_1_1_periodic_patch_boundary.md#function-outerboundaries)**() |
| const [BoundariesContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-boundariescontainertype) & | **[outerBoundaries](Classes/structmodel_1_1_periodic_patch_boundary.md#function-outerboundaries)**() const |
| [BoundariesContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-boundariescontainertype) & | **[innerBoundaries](Classes/structmodel_1_1_periodic_patch_boundary.md#function-innerboundaries)**() |
| const [BoundariesContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-boundariescontainertype) & | **[innerBoundaries](Classes/structmodel_1_1_periodic_patch_boundary.md#function-innerboundaries)**() const |
| const [UntwinnedEdgeContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-untwinnededgecontainertype) & | **[untwinnedEdges](Classes/structmodel_1_1_periodic_patch_boundary.md#function-untwinnededges)**() const |
| [UntwinnedEdgeContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-untwinnededgecontainertype) & | **[untwinnedEdges](Classes/structmodel_1_1_periodic_patch_boundary.md#function-untwinnededges)**() |
| void | **[addUntwinnedEdge](Classes/structmodel_1_1_periodic_patch_boundary.md#function-adduntwinnededge)**(const [PeriodicPlaneEdge](Classes/structmodel_1_1_periodic_plane_edge.md)< dim > * link) |
| void | **[removeUntwinnedEdge](Classes/structmodel_1_1_periodic_patch_boundary.md#function-removeuntwinnededge)**(const [PeriodicPlaneEdge](Classes/structmodel_1_1_periodic_plane_edge.md)< dim > * link) |
| [NodeCointainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-nodecointainertype) & | **[nodes](Classes/structmodel_1_1_periodic_patch_boundary.md#function-nodes)**() |
| const [NodeCointainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-nodecointainertype) & | **[nodes](Classes/structmodel_1_1_periodic_patch_boundary.md#function-nodes)**() const |
| int | **[isInsideOuterBoundary](Classes/structmodel_1_1_periodic_patch_boundary.md#function-isinsideouterboundary)**(const [VectorLowerDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectorlowerdim) & test) |
| bool | **[isCompact](Classes/structmodel_1_1_periodic_patch_boundary.md#function-iscompact)**() const |
| double | **[rightHandedArea](Classes/structmodel_1_1_periodic_patch_boundary.md#function-righthandedarea)**(const [std::vector](Files/infinite_displacement_8m.md#function-vector)< const [PeriodicPlaneEdge](Classes/structmodel_1_1_periodic_plane_edge.md)< dim > * > & bnd) |
| bool | **[isRightHandedBoundary](Classes/structmodel_1_1_periodic_patch_boundary.md#function-isrighthandedboundary)**(const [std::vector](Files/infinite_displacement_8m.md#function-vector)< const [PeriodicPlaneEdge](Classes/structmodel_1_1_periodic_plane_edge.md)< dim > * > & bnd) |
| [VectorLowerDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectorlowerdim) | **[getLocalPosition](Classes/structmodel_1_1_periodic_patch_boundary.md#function-getlocalposition)**(const [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim) & point, const [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim) & shift) const |
| [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim) | **[getGlobalPosition](Classes/structmodel_1_1_periodic_patch_boundary.md#function-getglobalposition)**(const [VectorLowerDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectorlowerdim) & point) const |
| std::shared_ptr< [PeriodicPlaneNode](Classes/classmodel_1_1_periodic_plane_node.md)< dim > > | **[getSharedNode](Classes/structmodel_1_1_periodic_patch_boundary.md#function-getsharednode)**(const [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim) & pointDim, const [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim) & shift) |
| std::shared_ptr< [PeriodicPlanePatch](Classes/structmodel_1_1_periodic_plane_patch.md)< dim > > | **[getPatch](Classes/structmodel_1_1_periodic_patch_boundary.md#function-getpatch)**(const [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim) & shift) |
| [GlidePlaneKey](Namespaces/namespacemodel.md#using-glideplanekey)< dim > | **[getGlidePlaneKey](Classes/structmodel_1_1_periodic_patch_boundary.md#function-getglideplanekey)**(const [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim) & shift) |
| std::shared_ptr< [GlidePlane](Classes/structmodel_1_1_glide_plane.md)< dim > > | **[getGlidePlane](Classes/structmodel_1_1_periodic_patch_boundary.md#function-getglideplane)**(const [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim) & shift) |
| const [PatchContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-patchcontainertype) & | **[patches](Classes/structmodel_1_1_periodic_patch_boundary.md#function-patches)**() const |
| [PatchContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-patchcontainertype) & | **[patches](Classes/structmodel_1_1_periodic_patch_boundary.md#function-patches)**() |
| | **[PeriodicPatchBoundary](Classes/structmodel_1_1_periodic_patch_boundary.md#function-periodicpatchboundary)**([GlidePlaneFactory](Classes/structmodel_1_1_glide_plane_factory.md)< dim > & glidePlaneFactory_in, const std::shared_ptr< [GlidePlane](Classes/structmodel_1_1_glide_plane.md)< dim >> & referencePlane_in) |
| void | **[createNewBoundary](Classes/structmodel_1_1_periodic_patch_boundary.md#function-createnewboundary)**(const [PeriodicPlaneEdge](Classes/structmodel_1_1_periodic_plane_edge.md)< dim > * currentEdge, [UntwinnedEdgeContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-untwinnededgecontainertype) & untwinnedCopy) |
| void | **[updateBoundaries](Classes/structmodel_1_1_periodic_patch_boundary.md#function-updateboundaries)**() |
| [BoundariesContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-boundariescontainertype) & | **[outerBoundaries](Classes/structmodel_1_1_periodic_patch_boundary.md#function-outerboundaries)**() |
| const [BoundariesContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-boundariescontainertype) & | **[outerBoundaries](Classes/structmodel_1_1_periodic_patch_boundary.md#function-outerboundaries)**() const |
| [BoundariesContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-boundariescontainertype) & | **[innerBoundaries](Classes/structmodel_1_1_periodic_patch_boundary.md#function-innerboundaries)**() |
| const [BoundariesContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-boundariescontainertype) & | **[innerBoundaries](Classes/structmodel_1_1_periodic_patch_boundary.md#function-innerboundaries)**() const |
| const [UntwinnedEdgeContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-untwinnededgecontainertype) & | **[untwinnedEdges](Classes/structmodel_1_1_periodic_patch_boundary.md#function-untwinnededges)**() const |
| [UntwinnedEdgeContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-untwinnededgecontainertype) & | **[untwinnedEdges](Classes/structmodel_1_1_periodic_patch_boundary.md#function-untwinnededges)**() |
| void | **[addUntwinnedEdge](Classes/structmodel_1_1_periodic_patch_boundary.md#function-adduntwinnededge)**(const [PeriodicPlaneEdge](Classes/structmodel_1_1_periodic_plane_edge.md)< dim > * link) |
| void | **[removeUntwinnedEdge](Classes/structmodel_1_1_periodic_patch_boundary.md#function-removeuntwinnededge)**(const [PeriodicPlaneEdge](Classes/structmodel_1_1_periodic_plane_edge.md)< dim > * link) |
| [NodeCointainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-nodecointainertype) & | **[nodes](Classes/structmodel_1_1_periodic_patch_boundary.md#function-nodes)**() |
| const [NodeCointainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-nodecointainertype) & | **[nodes](Classes/structmodel_1_1_periodic_patch_boundary.md#function-nodes)**() const |
| int | **[isInsideOuterBoundary](Classes/structmodel_1_1_periodic_patch_boundary.md#function-isinsideouterboundary)**(const [VectorLowerDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectorlowerdim) & test) |
| bool | **[isCompact](Classes/structmodel_1_1_periodic_patch_boundary.md#function-iscompact)**() const |
| double | **[rightHandedArea](Classes/structmodel_1_1_periodic_patch_boundary.md#function-righthandedarea)**(const [std::vector](Files/infinite_displacement_8m.md#function-vector)< const [PeriodicPlaneEdge](Classes/structmodel_1_1_periodic_plane_edge.md)< dim > * > & bnd) |
| bool | **[isRightHandedBoundary](Classes/structmodel_1_1_periodic_patch_boundary.md#function-isrighthandedboundary)**(const [std::vector](Files/infinite_displacement_8m.md#function-vector)< const [PeriodicPlaneEdge](Classes/structmodel_1_1_periodic_plane_edge.md)< dim > * > & bnd) |
| [VectorLowerDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectorlowerdim) | **[getLocalPosition](Classes/structmodel_1_1_periodic_patch_boundary.md#function-getlocalposition)**(const [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim) & point, const [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim) & shift) const |
| [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim) | **[getGlobalPosition](Classes/structmodel_1_1_periodic_patch_boundary.md#function-getglobalposition)**(const [VectorLowerDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectorlowerdim) & point) const |
| std::shared_ptr< [PeriodicPlaneNode](Classes/classmodel_1_1_periodic_plane_node.md)< dim > > | **[getSharedNode](Classes/structmodel_1_1_periodic_patch_boundary.md#function-getsharednode)**(const [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim) & pointDim, const [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim) & shift) |
| std::shared_ptr< [PeriodicPlanePatch](Classes/structmodel_1_1_periodic_plane_patch.md)< dim > > | **[getPatch](Classes/structmodel_1_1_periodic_patch_boundary.md#function-getpatch)**(const [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim) & shift) |
| [GlidePlaneKey](Namespaces/namespacemodel.md#using-glideplanekey)< dim > | **[getGlidePlaneKey](Classes/structmodel_1_1_periodic_patch_boundary.md#function-getglideplanekey)**(const [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim) & shift) |
| std::shared_ptr< [GlidePlane](Classes/structmodel_1_1_glide_plane.md)< dim > > | **[getGlidePlane](Classes/structmodel_1_1_periodic_patch_boundary.md#function-getglideplane)**(const [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim) & shift) |
| const [PatchContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-patchcontainertype) & | **[patches](Classes/structmodel_1_1_periodic_patch_boundary.md#function-patches)**() const |
| [PatchContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-patchcontainertype) & | **[patches](Classes/structmodel_1_1_periodic_patch_boundary.md#function-patches)**() |
| [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim) | **[rightHandedNormal](Classes/structmodel_1_1_periodic_patch_boundary.md#function-righthandednormal)**(const [std::vector](Files/infinite_displacement_8m.md#function-vector)< const [PeriodicPlaneEdge](Classes/structmodel_1_1_periodic_plane_edge.md)< dim > * > & bnd) |
| [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim) | **[rightHandedNormal](Classes/structmodel_1_1_periodic_patch_boundary.md#function-righthandednormal)**(const [std::vector](Files/infinite_displacement_8m.md#function-vector)< const [PeriodicPlaneEdge](Classes/structmodel_1_1_periodic_plane_edge.md)< dim > * > & bnd) |

**Public Attributes inherited from [model::PeriodicPatchBoundary< dim >](Classes/structmodel_1_1_periodic_patch_boundary.md)**

|                | Name           |
| -------------- | -------------- |
| [BoundariesContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-boundariescontainertype) | **[_outerBoundaries](Classes/structmodel_1_1_periodic_patch_boundary.md#variable--outerboundaries)**  |
| [BoundariesContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-boundariescontainertype) | **[_innerBoundaries](Classes/structmodel_1_1_periodic_patch_boundary.md#variable--innerboundaries)**  |

**Public Types inherited from [model::PeriodicPatchBoundary< dim >](Classes/structmodel_1_1_periodic_patch_boundary.md)**

|                | Name           |
| -------------- | -------------- |
| typedef [KeyConstructableWeakPtrFactory](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md)< [PeriodicPatchBoundary](Classes/structmodel_1_1_periodic_patch_boundary.md)< dim >, [PeriodicPlaneNode](Classes/classmodel_1_1_periodic_plane_node.md)< dim >, typename [PeriodicPlaneNode](Classes/classmodel_1_1_periodic_plane_node.md)< dim >::CompareType > | **[NodeCointainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-nodecointainertype)**  |
| typedef [KeyConstructableWeakPtrFactory](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md)< [PeriodicPatchBoundary](Classes/structmodel_1_1_periodic_patch_boundary.md)< dim >, [PeriodicPlanePatch](Classes/structmodel_1_1_periodic_plane_patch.md)< dim >, typename [PeriodicPlanePatch](Classes/structmodel_1_1_periodic_plane_patch.md)< dim >::CompareType > | **[PatchContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-patchcontainertype)**  |
| typedef [KeyConstructableWeakPtrFactory](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md)< [PeriodicPatchBoundary](Classes/structmodel_1_1_periodic_patch_boundary.md)< dim >, [PeriodicPlaneNode](Classes/classmodel_1_1_periodic_plane_node.md)< dim >, typename [PeriodicPlaneNode](Classes/classmodel_1_1_periodic_plane_node.md)< dim >::CompareType > | **[NodeCointainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-nodecointainertype)**  |
| typedef [KeyConstructableWeakPtrFactory](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md)< [PeriodicPatchBoundary](Classes/structmodel_1_1_periodic_patch_boundary.md)< dim >, [PeriodicPlanePatch](Classes/structmodel_1_1_periodic_plane_patch.md)< dim >, typename [PeriodicPlanePatch](Classes/structmodel_1_1_periodic_plane_patch.md)< dim >::CompareType > | **[PatchContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-patchcontainertype)**  |

**Public Functions inherited from [model::PeriodicPatchBoundary< dim >](Classes/structmodel_1_1_periodic_patch_boundary.md)**

|                | Name           |
| -------------- | -------------- |
| | **[PeriodicPatchBoundary](Classes/structmodel_1_1_periodic_patch_boundary.md#function-periodicpatchboundary)**([GlidePlaneFactory](Classes/structmodel_1_1_glide_plane_factory.md)< dim > & glidePlaneFactory_in, const std::shared_ptr< [GlidePlane](Classes/structmodel_1_1_glide_plane.md)< dim >> & referencePlane_in) |
| void | **[createNewBoundary](Classes/structmodel_1_1_periodic_patch_boundary.md#function-createnewboundary)**(const [PeriodicPlaneEdge](Classes/structmodel_1_1_periodic_plane_edge.md)< dim > * currentEdge, [UntwinnedEdgeContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-untwinnededgecontainertype) & untwinnedCopy) |
| void | **[updateBoundaries](Classes/structmodel_1_1_periodic_patch_boundary.md#function-updateboundaries)**() |
| [BoundariesContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-boundariescontainertype) & | **[outerBoundaries](Classes/structmodel_1_1_periodic_patch_boundary.md#function-outerboundaries)**() |
| const [BoundariesContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-boundariescontainertype) & | **[outerBoundaries](Classes/structmodel_1_1_periodic_patch_boundary.md#function-outerboundaries)**() const |
| [BoundariesContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-boundariescontainertype) & | **[innerBoundaries](Classes/structmodel_1_1_periodic_patch_boundary.md#function-innerboundaries)**() |
| const [BoundariesContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-boundariescontainertype) & | **[innerBoundaries](Classes/structmodel_1_1_periodic_patch_boundary.md#function-innerboundaries)**() const |
| const [UntwinnedEdgeContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-untwinnededgecontainertype) & | **[untwinnedEdges](Classes/structmodel_1_1_periodic_patch_boundary.md#function-untwinnededges)**() const |
| [UntwinnedEdgeContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-untwinnededgecontainertype) & | **[untwinnedEdges](Classes/structmodel_1_1_periodic_patch_boundary.md#function-untwinnededges)**() |
| void | **[addUntwinnedEdge](Classes/structmodel_1_1_periodic_patch_boundary.md#function-adduntwinnededge)**(const [PeriodicPlaneEdge](Classes/structmodel_1_1_periodic_plane_edge.md)< dim > * link) |
| void | **[removeUntwinnedEdge](Classes/structmodel_1_1_periodic_patch_boundary.md#function-removeuntwinnededge)**(const [PeriodicPlaneEdge](Classes/structmodel_1_1_periodic_plane_edge.md)< dim > * link) |
| [NodeCointainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-nodecointainertype) & | **[nodes](Classes/structmodel_1_1_periodic_patch_boundary.md#function-nodes)**() |
| const [NodeCointainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-nodecointainertype) & | **[nodes](Classes/structmodel_1_1_periodic_patch_boundary.md#function-nodes)**() const |
| int | **[isInsideOuterBoundary](Classes/structmodel_1_1_periodic_patch_boundary.md#function-isinsideouterboundary)**(const [VectorLowerDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectorlowerdim) & test) |
| bool | **[isCompact](Classes/structmodel_1_1_periodic_patch_boundary.md#function-iscompact)**() const |
| double | **[rightHandedArea](Classes/structmodel_1_1_periodic_patch_boundary.md#function-righthandedarea)**(const [std::vector](Files/infinite_displacement_8m.md#function-vector)< const [PeriodicPlaneEdge](Classes/structmodel_1_1_periodic_plane_edge.md)< dim > * > & bnd) |
| bool | **[isRightHandedBoundary](Classes/structmodel_1_1_periodic_patch_boundary.md#function-isrighthandedboundary)**(const [std::vector](Files/infinite_displacement_8m.md#function-vector)< const [PeriodicPlaneEdge](Classes/structmodel_1_1_periodic_plane_edge.md)< dim > * > & bnd) |
| [VectorLowerDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectorlowerdim) | **[getLocalPosition](Classes/structmodel_1_1_periodic_patch_boundary.md#function-getlocalposition)**(const [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim) & point, const [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim) & shift) const |
| [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim) | **[getGlobalPosition](Classes/structmodel_1_1_periodic_patch_boundary.md#function-getglobalposition)**(const [VectorLowerDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectorlowerdim) & point) const |
| std::shared_ptr< [PeriodicPlaneNode](Classes/classmodel_1_1_periodic_plane_node.md)< dim > > | **[getSharedNode](Classes/structmodel_1_1_periodic_patch_boundary.md#function-getsharednode)**(const [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim) & pointDim, const [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim) & shift) |
| std::shared_ptr< [PeriodicPlanePatch](Classes/structmodel_1_1_periodic_plane_patch.md)< dim > > | **[getPatch](Classes/structmodel_1_1_periodic_patch_boundary.md#function-getpatch)**(const [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim) & shift) |
| [GlidePlaneKey](Namespaces/namespacemodel.md#using-glideplanekey)< dim > | **[getGlidePlaneKey](Classes/structmodel_1_1_periodic_patch_boundary.md#function-getglideplanekey)**(const [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim) & shift) |
| std::shared_ptr< [GlidePlane](Classes/structmodel_1_1_glide_plane.md)< dim > > | **[getGlidePlane](Classes/structmodel_1_1_periodic_patch_boundary.md#function-getglideplane)**(const [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim) & shift) |
| const [PatchContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-patchcontainertype) & | **[patches](Classes/structmodel_1_1_periodic_patch_boundary.md#function-patches)**() const |
| [PatchContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-patchcontainertype) & | **[patches](Classes/structmodel_1_1_periodic_patch_boundary.md#function-patches)**() |
| | **[PeriodicPatchBoundary](Classes/structmodel_1_1_periodic_patch_boundary.md#function-periodicpatchboundary)**([GlidePlaneFactory](Classes/structmodel_1_1_glide_plane_factory.md)< dim > & glidePlaneFactory_in, const std::shared_ptr< [GlidePlane](Classes/structmodel_1_1_glide_plane.md)< dim >> & referencePlane_in) |
| void | **[createNewBoundary](Classes/structmodel_1_1_periodic_patch_boundary.md#function-createnewboundary)**(const [PeriodicPlaneEdge](Classes/structmodel_1_1_periodic_plane_edge.md)< dim > * currentEdge, [UntwinnedEdgeContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-untwinnededgecontainertype) & untwinnedCopy) |
| void | **[updateBoundaries](Classes/structmodel_1_1_periodic_patch_boundary.md#function-updateboundaries)**() |
| [BoundariesContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-boundariescontainertype) & | **[outerBoundaries](Classes/structmodel_1_1_periodic_patch_boundary.md#function-outerboundaries)**() |
| const [BoundariesContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-boundariescontainertype) & | **[outerBoundaries](Classes/structmodel_1_1_periodic_patch_boundary.md#function-outerboundaries)**() const |
| [BoundariesContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-boundariescontainertype) & | **[innerBoundaries](Classes/structmodel_1_1_periodic_patch_boundary.md#function-innerboundaries)**() |
| const [BoundariesContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-boundariescontainertype) & | **[innerBoundaries](Classes/structmodel_1_1_periodic_patch_boundary.md#function-innerboundaries)**() const |
| const [UntwinnedEdgeContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-untwinnededgecontainertype) & | **[untwinnedEdges](Classes/structmodel_1_1_periodic_patch_boundary.md#function-untwinnededges)**() const |
| [UntwinnedEdgeContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-untwinnededgecontainertype) & | **[untwinnedEdges](Classes/structmodel_1_1_periodic_patch_boundary.md#function-untwinnededges)**() |
| void | **[addUntwinnedEdge](Classes/structmodel_1_1_periodic_patch_boundary.md#function-adduntwinnededge)**(const [PeriodicPlaneEdge](Classes/structmodel_1_1_periodic_plane_edge.md)< dim > * link) |
| void | **[removeUntwinnedEdge](Classes/structmodel_1_1_periodic_patch_boundary.md#function-removeuntwinnededge)**(const [PeriodicPlaneEdge](Classes/structmodel_1_1_periodic_plane_edge.md)< dim > * link) |
| [NodeCointainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-nodecointainertype) & | **[nodes](Classes/structmodel_1_1_periodic_patch_boundary.md#function-nodes)**() |
| const [NodeCointainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-nodecointainertype) & | **[nodes](Classes/structmodel_1_1_periodic_patch_boundary.md#function-nodes)**() const |
| int | **[isInsideOuterBoundary](Classes/structmodel_1_1_periodic_patch_boundary.md#function-isinsideouterboundary)**(const [VectorLowerDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectorlowerdim) & test) |
| bool | **[isCompact](Classes/structmodel_1_1_periodic_patch_boundary.md#function-iscompact)**() const |
| double | **[rightHandedArea](Classes/structmodel_1_1_periodic_patch_boundary.md#function-righthandedarea)**(const [std::vector](Files/infinite_displacement_8m.md#function-vector)< const [PeriodicPlaneEdge](Classes/structmodel_1_1_periodic_plane_edge.md)< dim > * > & bnd) |
| bool | **[isRightHandedBoundary](Classes/structmodel_1_1_periodic_patch_boundary.md#function-isrighthandedboundary)**(const [std::vector](Files/infinite_displacement_8m.md#function-vector)< const [PeriodicPlaneEdge](Classes/structmodel_1_1_periodic_plane_edge.md)< dim > * > & bnd) |
| [VectorLowerDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectorlowerdim) | **[getLocalPosition](Classes/structmodel_1_1_periodic_patch_boundary.md#function-getlocalposition)**(const [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim) & point, const [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim) & shift) const |
| [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim) | **[getGlobalPosition](Classes/structmodel_1_1_periodic_patch_boundary.md#function-getglobalposition)**(const [VectorLowerDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectorlowerdim) & point) const |
| std::shared_ptr< [PeriodicPlaneNode](Classes/classmodel_1_1_periodic_plane_node.md)< dim > > | **[getSharedNode](Classes/structmodel_1_1_periodic_patch_boundary.md#function-getsharednode)**(const [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim) & pointDim, const [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim) & shift) |
| std::shared_ptr< [PeriodicPlanePatch](Classes/structmodel_1_1_periodic_plane_patch.md)< dim > > | **[getPatch](Classes/structmodel_1_1_periodic_patch_boundary.md#function-getpatch)**(const [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim) & shift) |
| [GlidePlaneKey](Namespaces/namespacemodel.md#using-glideplanekey)< dim > | **[getGlidePlaneKey](Classes/structmodel_1_1_periodic_patch_boundary.md#function-getglideplanekey)**(const [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim) & shift) |
| std::shared_ptr< [GlidePlane](Classes/structmodel_1_1_glide_plane.md)< dim > > | **[getGlidePlane](Classes/structmodel_1_1_periodic_patch_boundary.md#function-getglideplane)**(const [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim) & shift) |
| const [PatchContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-patchcontainertype) & | **[patches](Classes/structmodel_1_1_periodic_patch_boundary.md#function-patches)**() const |
| [PatchContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-patchcontainertype) & | **[patches](Classes/structmodel_1_1_periodic_patch_boundary.md#function-patches)**() |
| [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim) | **[rightHandedNormal](Classes/structmodel_1_1_periodic_patch_boundary.md#function-righthandednormal)**(const [std::vector](Files/infinite_displacement_8m.md#function-vector)< const [PeriodicPlaneEdge](Classes/structmodel_1_1_periodic_plane_edge.md)< dim > * > & bnd) |
| [VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim) | **[rightHandedNormal](Classes/structmodel_1_1_periodic_patch_boundary.md#function-righthandednormal)**(const [std::vector](Files/infinite_displacement_8m.md#function-vector)< const [PeriodicPlaneEdge](Classes/structmodel_1_1_periodic_plane_edge.md)< dim > * > & bnd) |

**Public Attributes inherited from [model::PeriodicPatchBoundary< dim >](Classes/structmodel_1_1_periodic_patch_boundary.md)**

|                | Name           |
| -------------- | -------------- |
| [BoundariesContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-boundariescontainertype) | **[_outerBoundaries](Classes/structmodel_1_1_periodic_patch_boundary.md#variable--outerboundaries)**  |
| [BoundariesContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-boundariescontainertype) | **[_innerBoundaries](Classes/structmodel_1_1_periodic_patch_boundary.md#variable--innerboundaries)**  |

**Public Functions inherited from [model::StaticID< PeriodicPatchBoundary< dim > >](Classes/classmodel_1_1_static_i_d.md)**

|                | Name           |
| -------------- | -------------- |
| | **[StaticID](Classes/classmodel_1_1_static_i_d.md#function-staticid)**() |
| | **[StaticID](Classes/classmodel_1_1_static_i_d.md#function-staticid)**(const [StaticID](Classes/classmodel_1_1_static_i_d.md) & ) |
| size_t | **[nextID](Classes/classmodel_1_1_static_i_d.md#function-nextid)**() |
| size_t & | **[get_count](Classes/classmodel_1_1_static_i_d.md#function-get-count)**() |
| void | **[set_count](Classes/classmodel_1_1_static_i_d.md#function-set-count)**(const size_t & newCount) |
| void | **[force_count](Classes/classmodel_1_1_static_i_d.md#function-force-count)**(const size_t & newCount) |
| void | **[set_increment](Classes/classmodel_1_1_static_i_d.md#function-set-increment)**(const size_t & newIncrement) |

**Public Attributes inherited from [model::StaticID< PeriodicPatchBoundary< dim > >](Classes/classmodel_1_1_static_i_d.md)**

|                | Name           |
| -------------- | -------------- |
| const size_t | **[sID](Classes/classmodel_1_1_static_i_d.md#variable-sid)** <br>The static ID of this.  |

**Public Types inherited from [model::KeyConstructableWeakPtrFactory< PeriodicPatchBoundary< dim >, PeriodicPlaneNode< dim >, PeriodicPlaneNode< dim >::CompareType >](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md)**

|                | Name           |
| -------------- | -------------- |
| typedef std::weak_ptr< ValueType > | **[WeakPtrType](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md#typedef-weakptrtype)**  |
| typedef std::shared_ptr< ValueType > | **[SharedPtrType](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md#typedef-sharedptrtype)**  |

**Public Functions inherited from [model::KeyConstructableWeakPtrFactory< PeriodicPatchBoundary< dim >, PeriodicPlaneNode< dim >, PeriodicPlaneNode< dim >::CompareType >](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md)**

|                | Name           |
| -------------- | -------------- |
| [SharedPtrType](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md#typedef-sharedptrtype) | **[getFromKey](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md#function-getfromkey)**(const [KeyType](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md#typedef-keytype) & key) |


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

Updated on 2026-07-23 at 17:34:06 +0000