---

![Diagram](images/structmodel_1_1_periodic_patch_boundary__inherit__graph.jpg)
title: model::PeriodicPatchBoundary

---

# model::PeriodicPatchBoundary



 [More...](#detailed-description)


`#include <PeriodicGlidePlane.h>`

Inherits from [model::StaticID< PeriodicPatchBoundary< dim > >](classmodel_1_1_static_i_d), [model::KeyConstructableWeakPtrFactory< PeriodicPatchBoundary< dim >, PeriodicPlaneNode< dim >, PeriodicPlaneNode< dim >::CompareType >](structmodel_1_1_key_constructable_weak_ptr_factory), std::set< const PeriodicPlaneEdge< dim > * >, [model::KeyConstructableWeakPtrFactory< PeriodicPatchBoundary< dim >, PeriodicPlanePatch< dim >, PeriodicPlanePatch< dim >::CompareType >](structmodel_1_1_key_constructable_weak_ptr_factory), [model::StaticID< PeriodicPatchBoundary< dim > >](classmodel_1_1_static_i_d), [model::KeyConstructableWeakPtrFactory< PeriodicPatchBoundary< dim >, PeriodicPlaneNode< dim >, PeriodicPlaneNode< dim >::CompareType >](structmodel_1_1_key_constructable_weak_ptr_factory), std::set< const PeriodicPlaneEdge< dim > * >, [model::KeyConstructableWeakPtrFactory< PeriodicPatchBoundary< dim >, PeriodicPlanePatch< dim >, PeriodicPlanePatch< dim >::CompareType >](structmodel_1_1_key_constructable_weak_ptr_factory)

Inherited by [model::PeriodicGlidePlane< dim >](classmodel_1_1_periodic_glide_plane), [model::PeriodicGlidePlane< dim >](classmodel_1_1_periodic_glide_plane)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDim](structmodel_1_1_periodic_patch_boundary#typedef-matrixdim)**  |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim)**  |
| typedef Eigen::Matrix< double, dim-1, 1 > | **[VectorLowerDim](structmodel_1_1_periodic_patch_boundary#typedef-vectorlowerdim)**  |
| typedef [KeyConstructableWeakPtrFactory](structmodel_1_1_key_constructable_weak_ptr_factory)< [PeriodicPatchBoundary](structmodel_1_1_periodic_patch_boundary)< dim >, [PeriodicPlaneNode](classmodel_1_1_periodic_plane_node)< dim >, typename [PeriodicPlaneNode](classmodel_1_1_periodic_plane_node)< dim >::CompareType > | **[NodeCointainerType](structmodel_1_1_periodic_patch_boundary#typedef-nodecointainertype)**  |
| typedef std::set< const [PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge)< dim > * > | **[UntwinnedEdgeContainerType](structmodel_1_1_periodic_patch_boundary#typedef-untwinnededgecontainertype)**  |
| typedef [std::vector](infinite_displacement_8m#function-vector)< const [PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge)< dim > * > | **[BoundaryContainerType](structmodel_1_1_periodic_patch_boundary#typedef-boundarycontainertype)**  |
| typedef [std::vector](infinite_displacement_8m#function-vector)< [BoundaryContainerType](structmodel_1_1_periodic_patch_boundary#typedef-boundarycontainertype) > | **[BoundariesContainerType](structmodel_1_1_periodic_patch_boundary#typedef-boundariescontainertype)**  |
| typedef [KeyConstructableWeakPtrFactory](structmodel_1_1_key_constructable_weak_ptr_factory)< [PeriodicPatchBoundary](structmodel_1_1_periodic_patch_boundary)< dim >, [PeriodicPlanePatch](structmodel_1_1_periodic_plane_patch)< dim >, typename [PeriodicPlanePatch](structmodel_1_1_periodic_plane_patch)< dim >::CompareType > | **[PatchContainerType](structmodel_1_1_periodic_patch_boundary#typedef-patchcontainertype)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDim](structmodel_1_1_periodic_patch_boundary#typedef-matrixdim)**  |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](structmodel_1_1_periodic_patch_boundary#typedef-vectordim)**  |
| typedef Eigen::Matrix< double, dim-1, 1 > | **[VectorLowerDim](structmodel_1_1_periodic_patch_boundary#typedef-vectorlowerdim)**  |
| typedef [KeyConstructableWeakPtrFactory](structmodel_1_1_key_constructable_weak_ptr_factory)< [PeriodicPatchBoundary](structmodel_1_1_periodic_patch_boundary)< dim >, [PeriodicPlaneNode](classmodel_1_1_periodic_plane_node)< dim >, typename [PeriodicPlaneNode](classmodel_1_1_periodic_plane_node)< dim >::CompareType > | **[NodeCointainerType](structmodel_1_1_periodic_patch_boundary#typedef-nodecointainertype)**  |
| typedef std::set< const [PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge)< dim > * > | **[UntwinnedEdgeContainerType](structmodel_1_1_periodic_patch_boundary#typedef-untwinnededgecontainertype)**  |
| typedef [std::vector](infinite_displacement_8m#function-vector)< const [PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge)< dim > * > | **[BoundaryContainerType](structmodel_1_1_periodic_patch_boundary#typedef-boundarycontainertype)**  |
| typedef [std::vector](infinite_displacement_8m#function-vector)< [BoundaryContainerType](structmodel_1_1_periodic_patch_boundary#typedef-boundarycontainertype) > | **[BoundariesContainerType](structmodel_1_1_periodic_patch_boundary#typedef-boundariescontainertype)**  |
| typedef [KeyConstructableWeakPtrFactory](structmodel_1_1_key_constructable_weak_ptr_factory)< [PeriodicPatchBoundary](structmodel_1_1_periodic_patch_boundary)< dim >, [PeriodicPlanePatch](structmodel_1_1_periodic_plane_patch)< dim >, typename [PeriodicPlanePatch](structmodel_1_1_periodic_plane_patch)< dim >::CompareType > | **[PatchContainerType](structmodel_1_1_periodic_patch_boundary#typedef-patchcontainertype)**  |

## Public Functions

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

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [BoundariesContainerType](structmodel_1_1_periodic_patch_boundary#typedef-boundariescontainertype) | **[_outerBoundaries](structmodel_1_1_periodic_patch_boundary#variable--outerboundaries)**  |
| [BoundariesContainerType](structmodel_1_1_periodic_patch_boundary#typedef-boundariescontainertype) | **[_innerBoundaries](structmodel_1_1_periodic_patch_boundary#variable--innerboundaries)**  |
| [GlidePlaneFactory](structmodel_1_1_glide_plane_factory)< dim > & | **[glidePlaneFactory](structmodel_1_1_periodic_patch_boundary#variable-glideplanefactory)**  |
| const std::shared_ptr< [GlidePlane](structmodel_1_1_glide_plane)< dim > > | **[referencePlane](structmodel_1_1_periodic_patch_boundary#variable-referenceplane)**  |

## Additional inherited members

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
| typedef ValueType::KeyType | **[KeyType](structmodel_1_1_key_constructable_weak_ptr_factory#typedef-keytype)**  |
| typedef std::weak_ptr< ValueType > | **[WeakPtrType](structmodel_1_1_key_constructable_weak_ptr_factory#typedef-weakptrtype)**  |
| typedef std::shared_ptr< ValueType > | **[SharedPtrType](structmodel_1_1_key_constructable_weak_ptr_factory#typedef-sharedptrtype)**  |

**Public Functions inherited from [model::KeyConstructableWeakPtrFactory< PeriodicPatchBoundary< dim >, PeriodicPlaneNode< dim >, PeriodicPlaneNode< dim >::CompareType >](structmodel_1_1_key_constructable_weak_ptr_factory)**

|                | Name           |
| -------------- | -------------- |
| [SharedPtrType](structmodel_1_1_key_constructable_weak_ptr_factory#typedef-sharedptrtype) | **[getFromKey](structmodel_1_1_key_constructable_weak_ptr_factory#function-getfromkey)**(const [KeyType](structmodel_1_1_key_constructable_weak_ptr_factory#typedef-keytype) & key) |

**Public Types inherited from [model::KeyConstructableWeakPtrFactory< PeriodicPatchBoundary< dim >, PeriodicPlanePatch< dim >, PeriodicPlanePatch< dim >::CompareType >](structmodel_1_1_key_constructable_weak_ptr_factory)**

|                | Name           |
| -------------- | -------------- |
| typedef ValueType::KeyType | **[KeyType](structmodel_1_1_key_constructable_weak_ptr_factory#typedef-keytype)**  |
| typedef std::weak_ptr< ValueType > | **[WeakPtrType](structmodel_1_1_key_constructable_weak_ptr_factory#typedef-weakptrtype)**  |
| typedef std::shared_ptr< ValueType > | **[SharedPtrType](structmodel_1_1_key_constructable_weak_ptr_factory#typedef-sharedptrtype)**  |

**Public Functions inherited from [model::KeyConstructableWeakPtrFactory< PeriodicPatchBoundary< dim >, PeriodicPlanePatch< dim >, PeriodicPlanePatch< dim >::CompareType >](structmodel_1_1_key_constructable_weak_ptr_factory)**

|                | Name           |
| -------------- | -------------- |
| [SharedPtrType](structmodel_1_1_key_constructable_weak_ptr_factory#typedef-sharedptrtype) | **[getFromKey](structmodel_1_1_key_constructable_weak_ptr_factory#function-getfromkey)**(const [KeyType](structmodel_1_1_key_constructable_weak_ptr_factory#typedef-keytype) & key) |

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
| typedef ValueType::KeyType | **[KeyType](structmodel_1_1_key_constructable_weak_ptr_factory#typedef-keytype)**  |
| typedef std::weak_ptr< ValueType > | **[WeakPtrType](structmodel_1_1_key_constructable_weak_ptr_factory#typedef-weakptrtype)**  |
| typedef std::shared_ptr< ValueType > | **[SharedPtrType](structmodel_1_1_key_constructable_weak_ptr_factory#typedef-sharedptrtype)**  |

**Public Functions inherited from [model::KeyConstructableWeakPtrFactory< PeriodicPatchBoundary< dim >, PeriodicPlaneNode< dim >, PeriodicPlaneNode< dim >::CompareType >](structmodel_1_1_key_constructable_weak_ptr_factory)**

|                | Name           |
| -------------- | -------------- |
| [SharedPtrType](structmodel_1_1_key_constructable_weak_ptr_factory#typedef-sharedptrtype) | **[getFromKey](structmodel_1_1_key_constructable_weak_ptr_factory#function-getfromkey)**(const [KeyType](structmodel_1_1_key_constructable_weak_ptr_factory#typedef-keytype) & key) |

**Public Types inherited from [model::KeyConstructableWeakPtrFactory< PeriodicPatchBoundary< dim >, PeriodicPlanePatch< dim >, PeriodicPlanePatch< dim >::CompareType >](structmodel_1_1_key_constructable_weak_ptr_factory)**

|                | Name           |
| -------------- | -------------- |
| typedef ValueType::KeyType | **[KeyType](structmodel_1_1_key_constructable_weak_ptr_factory#typedef-keytype)**  |
| typedef std::weak_ptr< ValueType > | **[WeakPtrType](structmodel_1_1_key_constructable_weak_ptr_factory#typedef-weakptrtype)**  |
| typedef std::shared_ptr< ValueType > | **[SharedPtrType](structmodel_1_1_key_constructable_weak_ptr_factory#typedef-sharedptrtype)**  |

**Public Functions inherited from [model::KeyConstructableWeakPtrFactory< PeriodicPatchBoundary< dim >, PeriodicPlanePatch< dim >, PeriodicPlanePatch< dim >::CompareType >](structmodel_1_1_key_constructable_weak_ptr_factory)**

|                | Name           |
| -------------- | -------------- |
| [SharedPtrType](structmodel_1_1_key_constructable_weak_ptr_factory#typedef-sharedptrtype) | **[getFromKey](structmodel_1_1_key_constructable_weak_ptr_factory#function-getfromkey)**(const [KeyType](structmodel_1_1_key_constructable_weak_ptr_factory#typedef-keytype) & key) |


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

Updated on 2026-08-04 at 19:20:26 +0000
