---
title: model::PeriodicPatchBoundary

---

# model::PeriodicPatchBoundary



 [More...](#detailed-description)


`#include <PeriodicGlidePlane.h>`

Inherits from [model::StaticID< PeriodicPatchBoundary< dim > >](Classes/classmodel_1_1_static_i_d.md), [model::KeyConstructableWeakPtrFactory< PeriodicPatchBoundary< dim >, PeriodicPlaneNode< dim >, PeriodicPlaneNode< dim >::CompareType >](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md), std::set< const PeriodicPlaneEdge< dim > * >, [model::KeyConstructableWeakPtrFactory< PeriodicPatchBoundary< dim >, PeriodicPlanePatch< dim >, PeriodicPlanePatch< dim >::CompareType >](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md), [model::StaticID< PeriodicPatchBoundary< dim > >](Classes/classmodel_1_1_static_i_d.md), [model::KeyConstructableWeakPtrFactory< PeriodicPatchBoundary< dim >, PeriodicPlaneNode< dim >, PeriodicPlaneNode< dim >::CompareType >](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md), std::set< const PeriodicPlaneEdge< dim > * >, [model::KeyConstructableWeakPtrFactory< PeriodicPatchBoundary< dim >, PeriodicPlanePatch< dim >, PeriodicPlanePatch< dim >::CompareType >](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md)

Inherited by [model::PeriodicGlidePlane< dim >](Classes/classmodel_1_1_periodic_glide_plane.md), [model::PeriodicGlidePlane< dim >](Classes/classmodel_1_1_periodic_glide_plane.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-matrixdim)**  |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim)**  |
| typedef Eigen::Matrix< double, dim-1, 1 > | **[VectorLowerDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectorlowerdim)**  |
| typedef [KeyConstructableWeakPtrFactory](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md)< [PeriodicPatchBoundary](Classes/structmodel_1_1_periodic_patch_boundary.md)< dim >, [PeriodicPlaneNode](Classes/classmodel_1_1_periodic_plane_node.md)< dim >, typename [PeriodicPlaneNode](Classes/classmodel_1_1_periodic_plane_node.md)< dim >::CompareType > | **[NodeCointainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-nodecointainertype)**  |
| typedef std::set< const [PeriodicPlaneEdge](Classes/structmodel_1_1_periodic_plane_edge.md)< dim > * > | **[UntwinnedEdgeContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-untwinnededgecontainertype)**  |
| typedef [std::vector](Files/infinite_displacement_8m.md#function-vector)< const [PeriodicPlaneEdge](Classes/structmodel_1_1_periodic_plane_edge.md)< dim > * > | **[BoundaryContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-boundarycontainertype)**  |
| typedef [std::vector](Files/infinite_displacement_8m.md#function-vector)< [BoundaryContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-boundarycontainertype) > | **[BoundariesContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-boundariescontainertype)**  |
| typedef [KeyConstructableWeakPtrFactory](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md)< [PeriodicPatchBoundary](Classes/structmodel_1_1_periodic_patch_boundary.md)< dim >, [PeriodicPlanePatch](Classes/structmodel_1_1_periodic_plane_patch.md)< dim >, typename [PeriodicPlanePatch](Classes/structmodel_1_1_periodic_plane_patch.md)< dim >::CompareType > | **[PatchContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-patchcontainertype)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-matrixdim)**  |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectordim)**  |
| typedef Eigen::Matrix< double, dim-1, 1 > | **[VectorLowerDim](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-vectorlowerdim)**  |
| typedef [KeyConstructableWeakPtrFactory](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md)< [PeriodicPatchBoundary](Classes/structmodel_1_1_periodic_patch_boundary.md)< dim >, [PeriodicPlaneNode](Classes/classmodel_1_1_periodic_plane_node.md)< dim >, typename [PeriodicPlaneNode](Classes/classmodel_1_1_periodic_plane_node.md)< dim >::CompareType > | **[NodeCointainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-nodecointainertype)**  |
| typedef std::set< const [PeriodicPlaneEdge](Classes/structmodel_1_1_periodic_plane_edge.md)< dim > * > | **[UntwinnedEdgeContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-untwinnededgecontainertype)**  |
| typedef [std::vector](Files/infinite_displacement_8m.md#function-vector)< const [PeriodicPlaneEdge](Classes/structmodel_1_1_periodic_plane_edge.md)< dim > * > | **[BoundaryContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-boundarycontainertype)**  |
| typedef [std::vector](Files/infinite_displacement_8m.md#function-vector)< [BoundaryContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-boundarycontainertype) > | **[BoundariesContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-boundariescontainertype)**  |
| typedef [KeyConstructableWeakPtrFactory](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md)< [PeriodicPatchBoundary](Classes/structmodel_1_1_periodic_patch_boundary.md)< dim >, [PeriodicPlanePatch](Classes/structmodel_1_1_periodic_plane_patch.md)< dim >, typename [PeriodicPlanePatch](Classes/structmodel_1_1_periodic_plane_patch.md)< dim >::CompareType > | **[PatchContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-patchcontainertype)**  |

## Public Functions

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

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [BoundariesContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-boundariescontainertype) | **[_outerBoundaries](Classes/structmodel_1_1_periodic_patch_boundary.md#variable--outerboundaries)**  |
| [BoundariesContainerType](Classes/structmodel_1_1_periodic_patch_boundary.md#typedef-boundariescontainertype) | **[_innerBoundaries](Classes/structmodel_1_1_periodic_patch_boundary.md#variable--innerboundaries)**  |
| [GlidePlaneFactory](Classes/structmodel_1_1_glide_plane_factory.md)< dim > & | **[glidePlaneFactory](Classes/structmodel_1_1_periodic_patch_boundary.md#variable-glideplanefactory)**  |
| const std::shared_ptr< [GlidePlane](Classes/structmodel_1_1_glide_plane.md)< dim > > | **[referencePlane](Classes/structmodel_1_1_periodic_patch_boundary.md#variable-referenceplane)**  |

## Additional inherited members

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
| typedef ValueType::KeyType | **[KeyType](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md#typedef-keytype)**  |
| typedef std::weak_ptr< ValueType > | **[WeakPtrType](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md#typedef-weakptrtype)**  |
| typedef std::shared_ptr< ValueType > | **[SharedPtrType](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md#typedef-sharedptrtype)**  |

**Public Functions inherited from [model::KeyConstructableWeakPtrFactory< PeriodicPatchBoundary< dim >, PeriodicPlaneNode< dim >, PeriodicPlaneNode< dim >::CompareType >](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md)**

|                | Name           |
| -------------- | -------------- |
| [SharedPtrType](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md#typedef-sharedptrtype) | **[getFromKey](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md#function-getfromkey)**(const [KeyType](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md#typedef-keytype) & key) |

**Public Types inherited from [model::KeyConstructableWeakPtrFactory< PeriodicPatchBoundary< dim >, PeriodicPlanePatch< dim >, PeriodicPlanePatch< dim >::CompareType >](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md)**

|                | Name           |
| -------------- | -------------- |
| typedef ValueType::KeyType | **[KeyType](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md#typedef-keytype)**  |
| typedef std::weak_ptr< ValueType > | **[WeakPtrType](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md#typedef-weakptrtype)**  |
| typedef std::shared_ptr< ValueType > | **[SharedPtrType](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md#typedef-sharedptrtype)**  |

**Public Functions inherited from [model::KeyConstructableWeakPtrFactory< PeriodicPatchBoundary< dim >, PeriodicPlanePatch< dim >, PeriodicPlanePatch< dim >::CompareType >](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md)**

|                | Name           |
| -------------- | -------------- |
| [SharedPtrType](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md#typedef-sharedptrtype) | **[getFromKey](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md#function-getfromkey)**(const [KeyType](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md#typedef-keytype) & key) |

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
| typedef ValueType::KeyType | **[KeyType](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md#typedef-keytype)**  |
| typedef std::weak_ptr< ValueType > | **[WeakPtrType](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md#typedef-weakptrtype)**  |
| typedef std::shared_ptr< ValueType > | **[SharedPtrType](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md#typedef-sharedptrtype)**  |

**Public Functions inherited from [model::KeyConstructableWeakPtrFactory< PeriodicPatchBoundary< dim >, PeriodicPlaneNode< dim >, PeriodicPlaneNode< dim >::CompareType >](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md)**

|                | Name           |
| -------------- | -------------- |
| [SharedPtrType](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md#typedef-sharedptrtype) | **[getFromKey](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md#function-getfromkey)**(const [KeyType](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md#typedef-keytype) & key) |

**Public Types inherited from [model::KeyConstructableWeakPtrFactory< PeriodicPatchBoundary< dim >, PeriodicPlanePatch< dim >, PeriodicPlanePatch< dim >::CompareType >](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md)**

|                | Name           |
| -------------- | -------------- |
| typedef ValueType::KeyType | **[KeyType](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md#typedef-keytype)**  |
| typedef std::weak_ptr< ValueType > | **[WeakPtrType](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md#typedef-weakptrtype)**  |
| typedef std::shared_ptr< ValueType > | **[SharedPtrType](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md#typedef-sharedptrtype)**  |

**Public Functions inherited from [model::KeyConstructableWeakPtrFactory< PeriodicPatchBoundary< dim >, PeriodicPlanePatch< dim >, PeriodicPlanePatch< dim >::CompareType >](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md)**

|                | Name           |
| -------------- | -------------- |
| [SharedPtrType](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md#typedef-sharedptrtype) | **[getFromKey](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md#function-getfromkey)**(const [KeyType](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md#typedef-keytype) & key) |


## Detailed Description

```cpp
template <int dim>
struct model::PeriodicPatchBoundary;
```

## Public Types Documentation

### typedef MatrixDim

```cpp
typedef Eigen::Matrix<double,dim,dim> model::PeriodicPatchBoundary< dim >::MatrixDim;
```


### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,dim,1> model::PeriodicPatchBoundary< dim >::VectorDim;
```


### typedef VectorLowerDim

```cpp
typedef Eigen::Matrix<double,dim-1,1> model::PeriodicPatchBoundary< dim >::VectorLowerDim;
```


### typedef NodeCointainerType

```cpp
typedef KeyConstructableWeakPtrFactory<PeriodicPatchBoundary<dim>,PeriodicPlaneNode<dim>,typename PeriodicPlaneNode<dim>::CompareType> model::PeriodicPatchBoundary< dim >::NodeCointainerType;
```


### typedef UntwinnedEdgeContainerType

```cpp
typedef std::set<const PeriodicPlaneEdge<dim>*> model::PeriodicPatchBoundary< dim >::UntwinnedEdgeContainerType;
```


### typedef BoundaryContainerType

```cpp
typedef std::vector<const PeriodicPlaneEdge<dim>*> model::PeriodicPatchBoundary< dim >::BoundaryContainerType;
```


### typedef BoundariesContainerType

```cpp
typedef std::vector<BoundaryContainerType> model::PeriodicPatchBoundary< dim >::BoundariesContainerType;
```


### typedef PatchContainerType

```cpp
typedef KeyConstructableWeakPtrFactory<PeriodicPatchBoundary<dim>,PeriodicPlanePatch<dim>,typename PeriodicPlanePatch<dim>::CompareType> model::PeriodicPatchBoundary< dim >::PatchContainerType;
```


### typedef MatrixDim

```cpp
typedef Eigen::Matrix<double,dim,dim> model::PeriodicPatchBoundary< dim >::MatrixDim;
```


### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,dim,1> model::PeriodicPatchBoundary< dim >::VectorDim;
```


### typedef VectorLowerDim

```cpp
typedef Eigen::Matrix<double,dim-1,1> model::PeriodicPatchBoundary< dim >::VectorLowerDim;
```


### typedef NodeCointainerType

```cpp
typedef KeyConstructableWeakPtrFactory<PeriodicPatchBoundary<dim>,PeriodicPlaneNode<dim>,typename PeriodicPlaneNode<dim>::CompareType> model::PeriodicPatchBoundary< dim >::NodeCointainerType;
```


### typedef UntwinnedEdgeContainerType

```cpp
typedef std::set<const PeriodicPlaneEdge<dim>*> model::PeriodicPatchBoundary< dim >::UntwinnedEdgeContainerType;
```


### typedef BoundaryContainerType

```cpp
typedef std::vector<const PeriodicPlaneEdge<dim>*> model::PeriodicPatchBoundary< dim >::BoundaryContainerType;
```


### typedef BoundariesContainerType

```cpp
typedef std::vector<BoundaryContainerType> model::PeriodicPatchBoundary< dim >::BoundariesContainerType;
```


### typedef PatchContainerType

```cpp
typedef KeyConstructableWeakPtrFactory<PeriodicPatchBoundary<dim>,PeriodicPlanePatch<dim>,typename PeriodicPlanePatch<dim>::CompareType> model::PeriodicPatchBoundary< dim >::PatchContainerType;
```


## Public Functions Documentation

### function PeriodicPatchBoundary

```cpp
PeriodicPatchBoundary(
    GlidePlaneFactory< dim > & glidePlaneFactory_in,
    const std::shared_ptr< GlidePlane< dim >> & referencePlane_in
)
```


### function createNewBoundary

```cpp
void createNewBoundary(
    const PeriodicPlaneEdge< dim > * currentEdge,
    UntwinnedEdgeContainerType & untwinnedCopy
)
```


### function updateBoundaries

```cpp
void updateBoundaries()
```


### function outerBoundaries

```cpp
BoundariesContainerType & outerBoundaries()
```


### function outerBoundaries

```cpp
const BoundariesContainerType & outerBoundaries() const
```


### function innerBoundaries

```cpp
BoundariesContainerType & innerBoundaries()
```


### function innerBoundaries

```cpp
const BoundariesContainerType & innerBoundaries() const
```


### function untwinnedEdges

```cpp
const UntwinnedEdgeContainerType & untwinnedEdges() const
```


### function untwinnedEdges

```cpp
UntwinnedEdgeContainerType & untwinnedEdges()
```


### function addUntwinnedEdge

```cpp
void addUntwinnedEdge(
    const PeriodicPlaneEdge< dim > * link
)
```


### function removeUntwinnedEdge

```cpp
void removeUntwinnedEdge(
    const PeriodicPlaneEdge< dim > * link
)
```


### function nodes

```cpp
NodeCointainerType & nodes()
```


### function nodes

```cpp
const NodeCointainerType & nodes() const
```


### function isInsideOuterBoundary

```cpp
int isInsideOuterBoundary(
    const VectorLowerDim & test
)
```


### function isCompact

```cpp
bool isCompact() const
```


### function rightHandedArea

```cpp
double rightHandedArea(
    const std::vector< const PeriodicPlaneEdge< dim > * > & bnd
)
```


### function isRightHandedBoundary

```cpp
bool isRightHandedBoundary(
    const std::vector< const PeriodicPlaneEdge< dim > * > & bnd
)
```


### function getLocalPosition

```cpp
VectorLowerDim getLocalPosition(
    const VectorDim & point,
    const VectorDim & shift
) const
```


### function getGlobalPosition

```cpp
VectorDim getGlobalPosition(
    const VectorLowerDim & point
) const
```


### function getSharedNode

```cpp
std::shared_ptr< PeriodicPlaneNode< dim > > getSharedNode(
    const VectorDim & pointDim,
    const VectorDim & shift
)
```


### function getPatch

```cpp
std::shared_ptr< PeriodicPlanePatch< dim > > getPatch(
    const VectorDim & shift
)
```


### function getGlidePlaneKey

```cpp
GlidePlaneKey< dim > getGlidePlaneKey(
    const VectorDim & shift
)
```


### function getGlidePlane

```cpp
std::shared_ptr< GlidePlane< dim > > getGlidePlane(
    const VectorDim & shift
)
```


### function patches

```cpp
const PatchContainerType & patches() const
```


### function patches

```cpp
PatchContainerType & patches()
```


### function PeriodicPatchBoundary

```cpp
PeriodicPatchBoundary(
    GlidePlaneFactory< dim > & glidePlaneFactory_in,
    const std::shared_ptr< GlidePlane< dim >> & referencePlane_in
)
```


### function createNewBoundary

```cpp
void createNewBoundary(
    const PeriodicPlaneEdge< dim > * currentEdge,
    UntwinnedEdgeContainerType & untwinnedCopy
)
```


### function updateBoundaries

```cpp
void updateBoundaries()
```


### function outerBoundaries

```cpp
BoundariesContainerType & outerBoundaries()
```


### function outerBoundaries

```cpp
const BoundariesContainerType & outerBoundaries() const
```


### function innerBoundaries

```cpp
BoundariesContainerType & innerBoundaries()
```


### function innerBoundaries

```cpp
const BoundariesContainerType & innerBoundaries() const
```


### function untwinnedEdges

```cpp
const UntwinnedEdgeContainerType & untwinnedEdges() const
```


### function untwinnedEdges

```cpp
UntwinnedEdgeContainerType & untwinnedEdges()
```


### function addUntwinnedEdge

```cpp
void addUntwinnedEdge(
    const PeriodicPlaneEdge< dim > * link
)
```


### function removeUntwinnedEdge

```cpp
void removeUntwinnedEdge(
    const PeriodicPlaneEdge< dim > * link
)
```


### function nodes

```cpp
NodeCointainerType & nodes()
```


### function nodes

```cpp
const NodeCointainerType & nodes() const
```


### function isInsideOuterBoundary

```cpp
int isInsideOuterBoundary(
    const VectorLowerDim & test
)
```


### function isCompact

```cpp
bool isCompact() const
```


### function rightHandedArea

```cpp
double rightHandedArea(
    const std::vector< const PeriodicPlaneEdge< dim > * > & bnd
)
```


### function isRightHandedBoundary

```cpp
bool isRightHandedBoundary(
    const std::vector< const PeriodicPlaneEdge< dim > * > & bnd
)
```


### function getLocalPosition

```cpp
VectorLowerDim getLocalPosition(
    const VectorDim & point,
    const VectorDim & shift
) const
```


### function getGlobalPosition

```cpp
VectorDim getGlobalPosition(
    const VectorLowerDim & point
) const
```


### function getSharedNode

```cpp
std::shared_ptr< PeriodicPlaneNode< dim > > getSharedNode(
    const VectorDim & pointDim,
    const VectorDim & shift
)
```


### function getPatch

```cpp
std::shared_ptr< PeriodicPlanePatch< dim > > getPatch(
    const VectorDim & shift
)
```


### function getGlidePlaneKey

```cpp
GlidePlaneKey< dim > getGlidePlaneKey(
    const VectorDim & shift
)
```


### function getGlidePlane

```cpp
std::shared_ptr< GlidePlane< dim > > getGlidePlane(
    const VectorDim & shift
)
```


### function patches

```cpp
const PatchContainerType & patches() const
```


### function patches

```cpp
PatchContainerType & patches()
```


### function rightHandedNormal

```cpp
static VectorDim rightHandedNormal(
    const std::vector< const PeriodicPlaneEdge< dim > * > & bnd
)
```


### function rightHandedNormal

```cpp
static VectorDim rightHandedNormal(
    const std::vector< const PeriodicPlaneEdge< dim > * > & bnd
)
```


## Public Attributes Documentation

### variable _outerBoundaries

```cpp
BoundariesContainerType _outerBoundaries;
```


### variable _innerBoundaries

```cpp
BoundariesContainerType _innerBoundaries;
```


### variable glidePlaneFactory

```cpp
GlidePlaneFactory< dim > & glidePlaneFactory;
```


### variable referencePlane

```cpp
const std::shared_ptr< GlidePlane< dim > > referencePlane;
```


-------------------------------

Updated on 2026-07-28 at 15:02:37 +0000