---
title: model::DislocationSegment

---

# model::DislocationSegment



 [More...](#detailed-description)


`#include <DislocationSegment.h>`

Inherits from [model::NetworkLink< DislocationSegment< dim > >](Classes/classmodel_1_1_network_link.md), [model::SplineSegment< dim, 0 >](Classes/classmodel_1_1_spline_segment.md), [model::DislocationQuadraturePointContainer< dim >](Classes/classmodel_1_1_dislocation_quadrature_point_container.md), [model::StaticID< Derived >](Classes/classmodel_1_1_static_i_d.md), [model::CRTP< Derived >](Classes/classmodel_1_1_c_r_t_p.md), [model::NetworkBase< Derived, std::pair< size_t, size_t > >](Classes/classmodel_1_1_network_base.md), std::set< TypeTraits< Derived >::LoopLinkType * >, [model::ParametricCurve< SplineSegment< _dim, corder >, _dim >](Classes/classmodel_1_1_parametric_curve.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< [DislocationSegment](Classes/classmodel_1_1_dislocation_segment.md)< [dim](Classes/classmodel_1_1_spline_segment.md#variable-dim) > > | **[TraitsType](Classes/classmodel_1_1_dislocation_segment.md#typedef-traitstype)**  |
| typedef TraitsType::LoopNetworkType | **[LoopNetworkType](Classes/classmodel_1_1_dislocation_segment.md#typedef-loopnetworktype)**  |
| typedef [TraitsType::LoopType](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-looptype) | **[LoopType](Classes/classmodel_1_1_dislocation_segment.md#typedef-looptype)**  |
| typedef [TraitsType::LoopNodeType](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-loopnodetype) | **[LoopNodeType](Classes/classmodel_1_1_dislocation_segment.md#typedef-loopnodetype)**  |
| typedef TraitsType::LoopLinkType | **[LoopLinkType](Classes/classmodel_1_1_dislocation_segment.md#typedef-looplinktype)**  |
| typedef TraitsType::NetworkNodeType | **[NetworkNodeType](Classes/classmodel_1_1_dislocation_segment.md#typedef-networknodetype)**  |
| typedef [TraitsType::NetworkLinkType](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-networklinktype) | **[NetworkLinkType](Classes/classmodel_1_1_dislocation_segment.md#typedef-networklinktype)**  |
| typedef [TraitsType::FlowType](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-flowtype) | **[FlowType](Classes/classmodel_1_1_dislocation_segment.md#typedef-flowtype)**  |
| typedef TraitsType::VectorDim | **[VectorDim](Classes/classmodel_1_1_dislocation_segment.md#typedef-vectordim)**  |
| typedef [TraitsType::MatrixDim](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-matrixdim) | **[MatrixDim](Classes/classmodel_1_1_dislocation_segment.md#typedef-matrixdim)**  |
| typedef [TraitsType::MeshLocation](Classes/structmodel_1_1_dislocation_network_traits_base.md#enum-meshlocation) | **[MeshLocation](Classes/classmodel_1_1_dislocation_segment.md#typedef-meshlocation)**  |
| typedef [SplineSegment](Classes/classmodel_1_1_spline_segment.md)< [dim](Classes/classmodel_1_1_spline_segment.md#variable-dim), 0 > | **[SplineSegmentType](Classes/classmodel_1_1_dislocation_segment.md#typedef-splinesegmenttype)**  |
| typedef [SplineSegmentType::VectorNdof](Classes/classmodel_1_1_spline_segment.md#typedef-vectorndof) | **[VectorNdof](Classes/classmodel_1_1_dislocation_segment.md#typedef-vectorndof)**  |
| typedef [SplineSegmentType::MatrixNdof](Classes/classmodel_1_1_spline_segment.md#typedef-matrixndof) | **[MatrixNdof](Classes/classmodel_1_1_dislocation_segment.md#typedef-matrixndof)**  |
| typedef [SplineSegmentType::VectorNcoeff](Classes/classmodel_1_1_spline_segment.md#typedef-vectorncoeff) | **[VectorNcoeff](Classes/classmodel_1_1_dislocation_segment.md#typedef-vectorncoeff)**  |
| typedef [Grain](Classes/classmodel_1_1_grain.md)< [dim](Classes/classmodel_1_1_spline_segment.md#variable-dim) > | **[GrainType](Classes/classmodel_1_1_dislocation_segment.md#typedef-graintype)**  |
| typedef std::set< const [GrainType](Classes/classmodel_1_1_dislocation_segment.md#typedef-graintype) * > | **[GrainContainerType](Classes/classmodel_1_1_dislocation_segment.md#typedef-graincontainertype)**  |
| typedef [GlidePlane](Classes/structmodel_1_1_glide_plane.md)< [dim](Classes/classmodel_1_1_spline_segment.md#variable-dim) > | **[GlidePlaneType](Classes/classmodel_1_1_dislocation_segment.md#typedef-glideplanetype)**  |
| typedef std::set< const [GlidePlaneType](Classes/classmodel_1_1_dislocation_segment.md#typedef-glideplanetype) * > | **[GlidePlaneContainerType](Classes/classmodel_1_1_dislocation_segment.md#typedef-glideplanecontainertype)**  |
| typedef [PlanarMeshFace](Classes/structmodel_1_1_planar_mesh_face.md)< [dim](Classes/classmodel_1_1_spline_segment.md#variable-dim) > | **[PlanarMeshFaceType](Classes/classmodel_1_1_dislocation_segment.md#typedef-planarmeshfacetype)**  |
| typedef std::set< const [PlanarMeshFaceType](Classes/classmodel_1_1_dislocation_segment.md#typedef-planarmeshfacetype) * > | **[PlanarMeshFaceContainerType](Classes/classmodel_1_1_dislocation_segment.md#typedef-planarmeshfacecontainertype)**  |
| typedef [DislocationQuadraturePoint](Classes/structmodel_1_1_dislocation_quadrature_point.md)< [dim](Classes/classmodel_1_1_spline_segment.md#variable-dim) >::[QuadratureDynamicType](Classes/structmodel_1_1_quadrature_dynamic.md) | **[QuadratureDynamicType](Classes/classmodel_1_1_dislocation_segment.md#typedef-quadraturedynamictype)**  |
| typedef Eigen::Matrix< double, [mSize](Classes/classmodel_1_1_dislocation_segment.md#variable-msize), 2 > | **[ConcentrationMatrixType](Classes/classmodel_1_1_dislocation_segment.md#typedef-concentrationmatrixtype)**  |
| typedef Eigen::Matrix< double, [mSize](Classes/classmodel_1_1_dislocation_segment.md#variable-msize), 1 > | **[ConcentrationVectorType](Classes/classmodel_1_1_dislocation_segment.md#typedef-concentrationvectortype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DislocationSegment](Classes/classmodel_1_1_dislocation_segment.md#function-dislocationsegment)**([LoopNetworkType](Classes/classmodel_1_1_dislocation_segment.md#typedef-loopnetworktype) *const net, const std::shared_ptr< [NetworkNodeType](Classes/classmodel_1_1_dislocation_segment.md#typedef-networknodetype) > & nI, const std::shared_ptr< [NetworkNodeType](Classes/classmodel_1_1_dislocation_segment.md#typedef-networknodetype) > & nJ) |
| void | **[addLoopLink](Classes/classmodel_1_1_dislocation_segment.md#function-addlooplink)**([LoopLinkType](Classes/classmodel_1_1_dislocation_segment.md#typedef-looplinktype) *const pL) |
| void | **[removeLoopLink](Classes/classmodel_1_1_dislocation_segment.md#function-removelooplink)**([LoopLinkType](Classes/classmodel_1_1_dislocation_segment.md#typedef-looplinktype) *const pL) |
| void | **[updateSlipSystem](Classes/classmodel_1_1_dislocation_segment.md#function-updateslipsystem)**() |
| [MeshLocation](Classes/structmodel_1_1_dislocation_network_traits_base.md#enum-meshlocation) | **[meshLocation](Classes/classmodel_1_1_dislocation_segment.md#function-meshlocation)**() const |
| bool | **[isBoundarySegment](Classes/classmodel_1_1_dislocation_segment.md#function-isboundarysegment)**() const |
| bool | **[isGrainBoundarySegment](Classes/classmodel_1_1_dislocation_segment.md#function-isgrainboundarysegment)**() const |
| void | **[updateGeometry](Classes/classmodel_1_1_dislocation_segment.md#function-updategeometry)**() |
| const std::shared_ptr< [SlipSystem](Classes/structmodel_1_1_slip_system.md) > & | **[slipSystem](Classes/classmodel_1_1_dislocation_segment.md#function-slipsystem)**() const |
| bool | **[hasZeroBurgers](Classes/classmodel_1_1_dislocation_segment.md#function-haszeroburgers)**() const |
| bool | **[isGlissile](Classes/classmodel_1_1_dislocation_segment.md#function-isglissile)**() const |
| bool | **[isSessile](Classes/classmodel_1_1_dislocation_segment.md#function-issessile)**() const |
| const [VectorDim](Classes/classmodel_1_1_dislocation_segment.md#typedef-vectordim) & | **[burgers](Classes/classmodel_1_1_dislocation_segment.md#function-burgers)**() const |
| const [VectorDim](Classes/classmodel_1_1_dislocation_segment.md#typedef-vectordim) & | **[glidePlaneNormal](Classes/classmodel_1_1_dislocation_segment.md#function-glideplanenormal)**() const |
| void | **[addToGlobalAssembly](Classes/classmodel_1_1_dislocation_segment.md#function-addtoglobalassembly)**(std::deque< Eigen::Triplet< double > > & kqqT, Eigen::VectorXd & FQ) const |
| void | **[createQuadraturePoints](Classes/classmodel_1_1_dislocation_segment.md#function-createquadraturepoints)**(const bool & isClimbStep) |
| void | **[updateQuadraturePoints](Classes/classmodel_1_1_dislocation_segment.md#function-updatequadraturepoints)**(const bool & isClimbStep) |
| int | **[velocityGroup](Classes/classmodel_1_1_dislocation_segment.md#function-velocitygroup)**(const double & maxVelocity, const std::set< int > & subcyclingBins) const |
| [GlidePlaneContainerType](Classes/classmodel_1_1_dislocation_segment.md#typedef-glideplanecontainertype) | **[glidePlanes](Classes/classmodel_1_1_dislocation_segment.md#function-glideplanes)**() const |
| [PlanarMeshFaceContainerType](Classes/classmodel_1_1_dislocation_segment.md#typedef-planarmeshfacecontainertype) | **[meshFaces](Classes/classmodel_1_1_dislocation_segment.md#function-meshfaces)**() const |
| bool | **[isOnExternalBoundary](Classes/classmodel_1_1_dislocation_segment.md#function-isonexternalboundary)**() const |
| bool | **[isOnInternalBoundary](Classes/classmodel_1_1_dislocation_segment.md#function-isoninternalboundary)**() const |
| bool | **[isOnBoundary](Classes/classmodel_1_1_dislocation_segment.md#function-isonboundary)**() const |
| [VectorDim](Classes/classmodel_1_1_dislocation_segment.md#typedef-vectordim) | **[bndNormal](Classes/classmodel_1_1_dislocation_segment.md#function-bndnormal)**() const |
| [GrainContainerType](Classes/classmodel_1_1_dislocation_segment.md#typedef-graincontainertype) | **[grains](Classes/classmodel_1_1_dislocation_segment.md#function-grains)**() const |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< std::pair< const [GlidePlane](Classes/structmodel_1_1_glide_plane.md)< [dim](Classes/classmodel_1_1_spline_segment.md#variable-dim) > *const, const [GlidePlane](Classes/structmodel_1_1_glide_plane.md)< [dim](Classes/classmodel_1_1_spline_segment.md#variable-dim) > *const  > > | **[parallelAndCoincidentGlidePlanes](Classes/classmodel_1_1_dislocation_segment.md#function-parallelandcoincidentglideplanes)**(const [GlidePlaneContainerType](Classes/classmodel_1_1_dislocation_segment.md#typedef-glideplanecontainertype) & other) const |
| [VectorDim](Classes/classmodel_1_1_dislocation_segment.md#typedef-vectordim) | **[snapToGlidePlanes](Classes/classmodel_1_1_dislocation_segment.md#function-snaptoglideplanes)**(const [VectorDim](Classes/classmodel_1_1_dislocation_segment.md#typedef-vectordim) & P) const |
| [VectorDim](Classes/classmodel_1_1_dislocation_segment.md#typedef-vectordim) | **[climbDirection](Classes/classmodel_1_1_dislocation_segment.md#function-climbdirection)**() const |
| [ConcentrationMatrixType](Classes/classmodel_1_1_dislocation_segment.md#typedef-concentrationmatrixtype) | **[concentrationMatrices](Classes/classmodel_1_1_dislocation_segment.md#function-concentrationmatrices)**(const [VectorDim](Classes/classmodel_1_1_dislocation_segment.md#typedef-vectordim) & x, const [ClusterDynamicsParameters](Classes/structmodel_1_1_cluster_dynamics_parameters.md)< [dim](Classes/classmodel_1_1_spline_segment.md#variable-dim) > & icp) const |
| [ConcentrationVectorType](Classes/classmodel_1_1_dislocation_segment.md#typedef-concentrationvectortype) | **[clusterConcentration](Classes/classmodel_1_1_dislocation_segment.md#function-clusterconcentration)**(const [VectorDim](Classes/classmodel_1_1_dislocation_segment.md#typedef-vectordim) & x, const [ClusterDynamicsParameters](Classes/structmodel_1_1_cluster_dynamics_parameters.md)< [dim](Classes/classmodel_1_1_spline_segment.md#variable-dim) > & icp) const |
| void | **[initFromFile](Classes/classmodel_1_1_dislocation_segment.md#function-initfromfile)**(const [std::string](Files/triangle_8cpp.md#variable-string) & fileName) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[Ndof](Classes/classmodel_1_1_dislocation_segment.md#variable-ndof)**  |
| constexpr int | **[Ncoeff](Classes/classmodel_1_1_dislocation_segment.md#variable-ncoeff)**  |
| constexpr int | **[mSize](Classes/classmodel_1_1_dislocation_segment.md#variable-msize)**  |
| const [VectorDim](Classes/classmodel_1_1_dislocation_segment.md#typedef-vectordim) | **[zeroVector](Classes/classmodel_1_1_dislocation_segment.md#variable-zerovector)**  |
| double | **[quadPerLength](Classes/classmodel_1_1_dislocation_segment.md#variable-quadperlength)**  |
| int | **[verboseDislocationSegment](Classes/classmodel_1_1_dislocation_segment.md#variable-verbosedislocationsegment)**  |
| [VectorDim](Classes/classmodel_1_1_dislocation_segment.md#typedef-vectordim) | **[Burgers](Classes/classmodel_1_1_dislocation_segment.md#variable-burgers)**  |
| double | **[BurgersNorm](Classes/classmodel_1_1_dislocation_segment.md#variable-burgersnorm)** <br>The Burgers vector.  |
| [StraightDislocationSegment](Classes/classmodel_1_1_straight_dislocation_segment.md)< [dim](Classes/classmodel_1_1_spline_segment.md#variable-dim) > | **[straight](Classes/classmodel_1_1_dislocation_segment.md#variable-straight)**  |
| std::shared_ptr< [SlipSystem](Classes/structmodel_1_1_slip_system.md) > | **[_slipSystem](Classes/classmodel_1_1_dislocation_segment.md#variable--slipsystem)**  |

## Additional inherited members

**Public Types inherited from [model::NetworkLink< DislocationSegment< dim > >](Classes/classmodel_1_1_network_link.md)**

|                | Name           |
| -------------- | -------------- |
| typedef [NetworkBase](Classes/classmodel_1_1_network_base.md)< Derived, std::pair< size_t, size_t > > | **[NetworkBaseType](Classes/classmodel_1_1_network_link.md#typedef-networkbasetype)**  |
| typedef std::set< [LoopLinkType](Classes/classmodel_1_1_network_link.md#typedef-looplinktype) * > | **[LoopLinkContainerType](Classes/classmodel_1_1_network_link.md#typedef-looplinkcontainertype)**  |

**Public Functions inherited from [model::NetworkLink< DislocationSegment< dim > >](Classes/classmodel_1_1_network_link.md)**

|                | Name           |
| -------------- | -------------- |
| | **[NetworkLink](Classes/classmodel_1_1_network_link.md#function-networklink)**([LoopNetworkType](Classes/classmodel_1_1_network_link.md#typedef-loopnetworktype) *const loopNetwork, const std::shared_ptr< [NetworkNodeType](Classes/classmodel_1_1_network_link.md#typedef-networknodetype) > & nI, const std::shared_ptr< [NetworkNodeType](Classes/classmodel_1_1_network_link.md#typedef-networknodetype) > & nJ) |
| | **[~NetworkLink](Classes/classmodel_1_1_network_link.md#function-~networklink)**() |
| std::set< [LoopType](Classes/classmodel_1_1_network_link.md#typedef-looptype) * > | **[loops](Classes/classmodel_1_1_network_link.md#function-loops)**() const |
| std::set< size_t > | **[loopIDs](Classes/classmodel_1_1_network_link.md#function-loopids)**() const |
| [LoopLinkContainerType](Classes/classmodel_1_1_network_link.md#typedef-looplinkcontainertype) & | **[loopLinks](Classes/classmodel_1_1_network_link.md#function-looplinks)**() |
| const [LoopLinkContainerType](Classes/classmodel_1_1_network_link.md#typedef-looplinkcontainertype) & | **[loopLinks](Classes/classmodel_1_1_network_link.md#function-looplinks)**() const |
| [std::string](Files/triangle_8cpp.md#variable-string) | **[tag](Classes/classmodel_1_1_network_link.md#function-tag)**() const |
| [NetworkBaseType::KeyType](Classes/classmodel_1_1_network_base.md#typedef-keytype) | **[getKey](Classes/classmodel_1_1_network_link.md#function-getkey)**(const [LoopLinkType](Classes/classmodel_1_1_network_link.md#typedef-looplinktype) *const pL) |
| [NetworkBaseType::KeyType](Classes/classmodel_1_1_network_base.md#typedef-keytype) | **[getKey](Classes/classmodel_1_1_network_link.md#function-getkey)**(const std::shared_ptr< [NetworkNodeType](Classes/classmodel_1_1_network_link.md#typedef-networknodetype) > & Ni, const std::shared_ptr< [NetworkNodeType](Classes/classmodel_1_1_network_link.md#typedef-networknodetype) > & Nj) |
| [NetworkBaseType::KeyType](Classes/classmodel_1_1_network_base.md#typedef-keytype) | **[getKey](Classes/classmodel_1_1_network_link.md#function-getkey)**(const size_t & i, const size_t & j) |

**Public Attributes inherited from [model::NetworkLink< DislocationSegment< dim > >](Classes/classmodel_1_1_network_link.md)**

|                | Name           |
| -------------- | -------------- |
| const std::shared_ptr< [NetworkNodeType](Classes/classmodel_1_1_network_link.md#typedef-networknodetype) > | **[source](Classes/classmodel_1_1_network_link.md#variable-source)**  |
| const std::shared_ptr< [NetworkNodeType](Classes/classmodel_1_1_network_link.md#typedef-networknodetype) > | **[sink](Classes/classmodel_1_1_network_link.md#variable-sink)**  |
| int | **[verboseLevel](Classes/classmodel_1_1_network_link.md#variable-verboselevel)**  |

**Public Types inherited from [model::SplineSegment< dim, 0 >](Classes/classmodel_1_1_spline_segment.md)**

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, 1, [Ncoeff](Classes/classmodel_1_1_spline_segment.md#variable-ncoeff) > | **[RowNcoeff](Classes/classmodel_1_1_spline_segment.md#typedef-rowncoeff)**  |
| typedef Eigen::Matrix< double, 1, [Ncoeff](Classes/classmodel_1_1_spline_segment.md#variable-ncoeff)-1 > | **[RowNcoeffu](Classes/classmodel_1_1_spline_segment.md#typedef-rowncoeffu)**  |
| typedef Eigen::Matrix< double, 1, [Ncoeff](Classes/classmodel_1_1_spline_segment.md#variable-ncoeff)-2 > | **[RowNcoeffuu](Classes/classmodel_1_1_spline_segment.md#typedef-rowncoeffuu)**  |
| typedef Eigen::Matrix< double, [Ncoeff](Classes/classmodel_1_1_spline_segment.md#variable-ncoeff), [Ncoeff](Classes/classmodel_1_1_spline_segment.md#variable-ncoeff) > | **[MatrixNcoeff](Classes/classmodel_1_1_spline_segment.md#typedef-matrixncoeff)**  |
| typedef Eigen::Matrix< double, [Ncoeff](Classes/classmodel_1_1_spline_segment.md#variable-ncoeff), [dim](Classes/classmodel_1_1_spline_segment.md#variable-dim) > | **[MatrixNcoeffDim](Classes/classmodel_1_1_spline_segment.md#typedef-matrixncoeffdim)**  |
| typedef Eigen::Matrix< double, [dim](Classes/classmodel_1_1_spline_segment.md#variable-dim), [Ndof](Classes/classmodel_1_1_spline_segment.md#variable-ndof) > | **[MatrixDimNdof](Classes/classmodel_1_1_spline_segment.md#typedef-matrixdimndof)**  |
| typedef [SplineSegmentBase](Classes/classmodel_1_1_spline_segment_base.md)< [dim](Classes/classmodel_1_1_spline_segment.md#variable-dim), corder > | **[SplineSegmentBaseType](Classes/classmodel_1_1_spline_segment.md#typedef-splinesegmentbasetype)**  |
| typedef [ParametricCurve](Classes/classmodel_1_1_parametric_curve.md)< [SplineSegment](Classes/classmodel_1_1_spline_segment.md)< _dim, corder >, [dim](Classes/classmodel_1_1_spline_segment.md#variable-dim) > | **[ParametricCurveType](Classes/classmodel_1_1_spline_segment.md#typedef-parametriccurvetype)**  |

**Public Functions inherited from [model::SplineSegment< dim, 0 >](Classes/classmodel_1_1_spline_segment.md)**

|                | Name           |
| -------------- | -------------- |
| | **[SplineSegment](Classes/classmodel_1_1_spline_segment.md#function-splinesegment)**(const [VectorDim](Classes/classmodel_1_1_spline_segment.md#typedef-vectordim) & sourceP_in, const [VectorDim](Classes/classmodel_1_1_spline_segment.md#typedef-vectordim) & sinkP_in) |
| [MatrixNcoeffDim](Classes/classmodel_1_1_spline_segment.md#typedef-matrixncoeffdim) | **[hermiteDofs](Classes/classmodel_1_1_spline_segment.md#function-hermitedofs)**() const |
| std::pair< Eigen::Matrix< double, [Ncoeff](Classes/classmodel_1_1_spline_segment.md#variable-ncoeff), Eigen::Dynamic >, Eigen::Matrix< double, Eigen::Dynamic, [dim](Classes/classmodel_1_1_spline_segment.md#variable-dim) > > | **[hermite2posMatrix](Classes/classmodel_1_1_spline_segment.md#function-hermite2posmatrix)**() const |
| SplineSegmentBaseType::H2PmapType | **[hermite2posMap](Classes/classmodel_1_1_spline_segment.md#function-hermite2posmap)**() const |
| Eigen::Matrix< double, [dim](Classes/classmodel_1_1_spline_segment.md#variable-dim), [Ncoeff](Classes/classmodel_1_1_spline_segment.md#variable-ncoeff) > | **[hermiteCoefficients](Classes/classmodel_1_1_spline_segment.md#function-hermitecoefficients)**() const |
| Eigen::Matrix< double, [dim](Classes/classmodel_1_1_spline_segment.md#variable-dim), [Ncoeff](Classes/classmodel_1_1_spline_segment.md#variable-ncoeff) > | **[polynomialCoeff](Classes/classmodel_1_1_spline_segment.md#function-polynomialcoeff)**() const |
| [MatrixNcoeff](Classes/classmodel_1_1_spline_segment.md#typedef-matrixncoeff) | **[sfCoeffs](Classes/classmodel_1_1_spline_segment.md#function-sfcoeffs)**() const |
| const [VectorDim](Classes/classmodel_1_1_spline_segment.md#typedef-vectordim) & | **[chord](Classes/classmodel_1_1_spline_segment.md#function-chord)**() const |
| const double & | **[chordLength](Classes/classmodel_1_1_spline_segment.md#function-chordlength)**() const |
| const double & | **[chordLengthSquared](Classes/classmodel_1_1_spline_segment.md#function-chordlengthsquared)**() const |
| const [VectorDim](Classes/classmodel_1_1_spline_segment.md#typedef-vectordim) & | **[unitDirection](Classes/classmodel_1_1_spline_segment.md#function-unitdirection)**() const |
| double | **[parametricChordLength](Classes/classmodel_1_1_spline_segment.md#function-parametricchordlength)**() const |
| [VectorDim](Classes/classmodel_1_1_spline_segment.md#typedef-vectordim) | **[get_r](Classes/classmodel_1_1_spline_segment.md#function-get-r)**(const double & u) const |
| [RowNcoeff](Classes/classmodel_1_1_spline_segment.md#typedef-rowncoeff) | **[sf](Classes/classmodel_1_1_spline_segment.md#function-sf)**(const double & u) const |
| [VectorDim](Classes/classmodel_1_1_spline_segment.md#typedef-vectordim) | **[get_ru](Classes/classmodel_1_1_spline_segment.md#function-get-ru)**(const double & uin) const |
| [VectorDim](Classes/classmodel_1_1_spline_segment.md#typedef-vectordim) | **[get_rmu](Classes/classmodel_1_1_spline_segment.md#function-get-rmu)**(const double & uin) const |
| [VectorDim](Classes/classmodel_1_1_spline_segment.md#typedef-vectordim) | **[get_ruu](Classes/classmodel_1_1_spline_segment.md#function-get-ruu)**(const double & uin) const |
| [VectorDim](Classes/classmodel_1_1_spline_segment.md#typedef-vectordim) | **[get_rmumu](Classes/classmodel_1_1_spline_segment.md#function-get-rmumu)**(const double & uin) const |
| std::pair< double, std::pair< double, [VectorDim](Classes/classmodel_1_1_spline_segment.md#typedef-vectordim) > > | **[closestPoint](Classes/classmodel_1_1_spline_segment.md#function-closestpoint)**(const [VectorDim](Classes/classmodel_1_1_spline_segment.md#typedef-vectordim) & P0) const |

**Public Attributes inherited from [model::SplineSegment< dim, 0 >](Classes/classmodel_1_1_spline_segment.md)**

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dim](Classes/classmodel_1_1_spline_segment.md#variable-dim)**  |
| constexpr int | **[pOrder](Classes/classmodel_1_1_spline_segment.md#variable-porder)**  |
| constexpr int | **[eigenSize](Classes/classmodel_1_1_spline_segment.md#variable-eigensize)**  |
| double | **[alpha](Classes/classmodel_1_1_spline_segment.md#variable-alpha)**  |
| const [VectorDim](Classes/classmodel_1_1_spline_segment.md#typedef-vectordim) & | **[sourceP](Classes/classmodel_1_1_spline_segment.md#variable-sourcep)**  |
| const [VectorDim](Classes/classmodel_1_1_spline_segment.md#typedef-vectordim) & | **[sinkP](Classes/classmodel_1_1_spline_segment.md#variable-sinkp)**  |

**Public Functions inherited from [model::DislocationQuadraturePointContainer< dim >](Classes/classmodel_1_1_dislocation_quadrature_point_container.md)**

|                | Name           |
| -------------- | -------------- |
| void | **[update](Classes/classmodel_1_1_dislocation_quadrature_point_container.md#function-update)**(const [LinkType](Classes/classmodel_1_1_dislocation_segment.md) & parentSegment, const bool & isClimbStep) |
| void | **[create](Classes/classmodel_1_1_dislocation_quadrature_point_container.md#function-create)**(const [LinkType](Classes/classmodel_1_1_dislocation_segment.md) & parentSegment, const double & quadPerLength, const bool & isClimbStep) |
| const [DislocationQuadraturePointContainerType](Classes/classmodel_1_1_dislocation_quadrature_point_container.md) & | **[quadraturePoints](Classes/classmodel_1_1_dislocation_quadrature_point_container.md#function-quadraturepoints)**() const |
| [DislocationQuadraturePointContainerType](Classes/classmodel_1_1_dislocation_quadrature_point_container.md) & | **[quadraturePoints](Classes/classmodel_1_1_dislocation_quadrature_point_container.md#function-quadraturepoints)**() |
| const [DislocationQuadraturePointType](Classes/structmodel_1_1_dislocation_quadrature_point.md) & | **[quadraturePoint](Classes/classmodel_1_1_dislocation_quadrature_point_container.md#function-quadraturepoint)**(const int & k) const |
| VectorNdof | **[nodalVelocityVector](Classes/classmodel_1_1_dislocation_quadrature_point_container.md#function-nodalvelocityvector)**(const [LinkType](Classes/classmodel_1_1_dislocation_segment.md) & parentSegment) const |
| MatrixNdof | **[nodalVelocityMatrix](Classes/classmodel_1_1_dislocation_quadrature_point_container.md#function-nodalvelocitymatrix)**(const [LinkType](Classes/classmodel_1_1_dislocation_segment.md) & parentSegment) const |
| VectorDim | **[glideVelocityIntegral](Classes/classmodel_1_1_dislocation_quadrature_point_container.md#function-glidevelocityintegral)**() const |
| VectorDim | **[pkIntegral](Classes/classmodel_1_1_dislocation_quadrature_point_container.md#function-pkintegral)**() const |
| MatrixDim | **[stressIntegral](Classes/classmodel_1_1_dislocation_quadrature_point_container.md#function-stressintegral)**() const |

**Public Functions inherited from [model::StaticID< Derived >](Classes/classmodel_1_1_static_i_d.md)**

|                | Name           |
| -------------- | -------------- |
| | **[StaticID](Classes/classmodel_1_1_static_i_d.md#function-staticid)**() |
| | **[StaticID](Classes/classmodel_1_1_static_i_d.md#function-staticid)**(const [StaticID](Classes/classmodel_1_1_static_i_d.md) & ) |
| size_t | **[nextID](Classes/classmodel_1_1_static_i_d.md#function-nextid)**() |
| size_t & | **[get_count](Classes/classmodel_1_1_static_i_d.md#function-get-count)**() |
| void | **[set_count](Classes/classmodel_1_1_static_i_d.md#function-set-count)**(const size_t & newCount) |
| void | **[force_count](Classes/classmodel_1_1_static_i_d.md#function-force-count)**(const size_t & newCount) |
| void | **[set_increment](Classes/classmodel_1_1_static_i_d.md#function-set-increment)**(const size_t & newIncrement) |

**Public Attributes inherited from [model::StaticID< Derived >](Classes/classmodel_1_1_static_i_d.md)**

|                | Name           |
| -------------- | -------------- |
| const size_t | **[sID](Classes/classmodel_1_1_static_i_d.md#variable-sid)** <br>The static ID of this.  |

**Public Functions inherited from [model::CRTP< Derived >](Classes/classmodel_1_1_c_r_t_p.md)**

|                | Name           |
| -------------- | -------------- |
| | **[CRTP](Classes/classmodel_1_1_c_r_t_p.md#function-crtp)**()<br>The default constructor.  |

**Protected Functions inherited from [model::CRTP< Derived >](Classes/classmodel_1_1_c_r_t_p.md)**

|                | Name           |
| -------------- | -------------- |
| Derived & | **[derived](Classes/classmodel_1_1_c_r_t_p.md#function-derived)**()<br>[A](Classes/class_a.md) reference to the derived object.  |
| Derived * | **[p_derived](Classes/classmodel_1_1_c_r_t_p.md#function-p-derived)**()<br>[A](Classes/class_a.md) pointer to the derived object.  |
| const Derived & | **[derived](Classes/classmodel_1_1_c_r_t_p.md#function-derived)**() const<br>[A](Classes/class_a.md) reference to the const derived object.  |
| const Derived * | **[p_derived](Classes/classmodel_1_1_c_r_t_p.md#function-p-derived)**() const<br>[A](Classes/class_a.md) pointer to the const derived object.  |

**Public Types inherited from [model::NetworkBase< Derived, std::pair< size_t, size_t > >](Classes/classmodel_1_1_network_base.md)**

|                | Name           |
| -------------- | -------------- |
| typedef _KeyType | **[KeyType](Classes/classmodel_1_1_network_base.md#typedef-keytype)**  |

**Public Functions inherited from [model::NetworkBase< Derived, std::pair< size_t, size_t > >](Classes/classmodel_1_1_network_base.md)**

|                | Name           |
| -------------- | -------------- |
| | **[NetworkBase](Classes/classmodel_1_1_network_base.md#function-networkbase)**(const [NetworkBase](Classes/classmodel_1_1_network_base.md)< LoopNetworkType, [KeyType](Classes/classmodel_1_1_network_base.md#typedef-keytype) > & ) =delete |
| [NetworkBase](Classes/classmodel_1_1_network_base.md) & | **[operator=](Classes/classmodel_1_1_network_base.md#function-operator=)**(const [NetworkBase](Classes/classmodel_1_1_network_base.md)< LoopNetworkType, [KeyType](Classes/classmodel_1_1_network_base.md#typedef-keytype) > & other) =delete |
| | **[NetworkBase](Classes/classmodel_1_1_network_base.md#function-networkbase)**(LoopNetworkType *const metwork_in, WeakPtrContainerType *const wpc, const [KeyType](Classes/classmodel_1_1_network_base.md#typedef-keytype) & key_in) |
| | **[~NetworkBase](Classes/classmodel_1_1_network_base.md#function-~networkbase)**() |
| const LoopNetworkType & | **[network](Classes/classmodel_1_1_network_base.md#function-network)**() const |
| LoopNetworkType & | **[network](Classes/classmodel_1_1_network_base.md#function-network)**() |
| LoopNetworkType * | **[p_network](Classes/classmodel_1_1_network_base.md#function-p-network)**() const |
| size_t | **[networkID](Classes/classmodel_1_1_network_base.md#function-networkid)**() const |

**Public Attributes inherited from [model::NetworkBase< Derived, std::pair< size_t, size_t > >](Classes/classmodel_1_1_network_base.md)**

|                | Name           |
| -------------- | -------------- |
| const [KeyType](Classes/classmodel_1_1_network_base.md#typedef-keytype) | **[key](Classes/classmodel_1_1_network_base.md#variable-key)**  |

**Public Functions inherited from [model::ParametricCurve< SplineSegment< _dim, corder >, _dim >](Classes/classmodel_1_1_parametric_curve.md)**

|                | Name           |
| -------------- | -------------- |
| double | **[get_j](Classes/classmodel_1_1_parametric_curve.md#function-get-j)**(const double & u) const |
| double | **[get_jSquare](Classes/classmodel_1_1_parametric_curve.md#function-get-jsquare)**(const double & u) const |
| VectorDim | **[get_rl](Classes/classmodel_1_1_parametric_curve.md#function-get-rl)**(const double & u) const |
| double | **[get_ju](Classes/classmodel_1_1_parametric_curve.md#function-get-ju)**(const double & u) const |
| VectorDim | **[get_rll](Classes/classmodel_1_1_parametric_curve.md#function-get-rll)**(const double & u) const |
| double | **[get_kappa](Classes/classmodel_1_1_parametric_curve.md#function-get-kappa)**(const double & u) const<br>the scalar curvature  |
| template <short unsigned int qOrder,template< short unsigned int, size_t > class QuadratureRule\> <br>double | **[arcLength](Classes/classmodel_1_1_parametric_curve.md#function-arclength)**() const |
| template <short unsigned int qOrder,template< short unsigned int, size_t > class QuadratureRule\> <br>VectorDim | **[rm](Classes/classmodel_1_1_parametric_curve.md#function-rm)**() const |
| VectorDim | **[rm_integrand](Classes/classmodel_1_1_parametric_curve.md#function-rm-integrand)**(const double & u) const |


## Detailed Description

```cpp
template <int dim>
class model::DislocationSegment;
```

## Public Types Documentation

### typedef TraitsType

```cpp
typedef TypeTraits<DislocationSegment<dim> > model::DislocationSegment< dim >::TraitsType;
```


### typedef LoopNetworkType

```cpp
typedef TraitsType::LoopNetworkType model::DislocationSegment< dim >::LoopNetworkType;
```


### typedef LoopType

```cpp
typedef TraitsType::LoopType model::DislocationSegment< dim >::LoopType;
```


### typedef LoopNodeType

```cpp
typedef TraitsType::LoopNodeType model::DislocationSegment< dim >::LoopNodeType;
```


### typedef LoopLinkType

```cpp
typedef TraitsType::LoopLinkType model::DislocationSegment< dim >::LoopLinkType;
```


### typedef NetworkNodeType

```cpp
typedef TraitsType::NetworkNodeType model::DislocationSegment< dim >::NetworkNodeType;
```


### typedef NetworkLinkType

```cpp
typedef TraitsType::NetworkLinkType model::DislocationSegment< dim >::NetworkLinkType;
```


### typedef FlowType

```cpp
typedef TraitsType::FlowType model::DislocationSegment< dim >::FlowType;
```


### typedef VectorDim

```cpp
typedef TraitsType::VectorDim model::DislocationSegment< dim >::VectorDim;
```


### typedef MatrixDim

```cpp
typedef TraitsType::MatrixDim model::DislocationSegment< dim >::MatrixDim;
```


### typedef MeshLocation

```cpp
typedef TraitsType::MeshLocation model::DislocationSegment< dim >::MeshLocation;
```


### typedef SplineSegmentType

```cpp
typedef SplineSegment<dim,0> model::DislocationSegment< dim >::SplineSegmentType;
```


### typedef VectorNdof

```cpp
typedef SplineSegmentType::VectorNdof model::DislocationSegment< dim >::VectorNdof;
```


### typedef MatrixNdof

```cpp
typedef SplineSegmentType::MatrixNdof model::DislocationSegment< dim >::MatrixNdof;
```


### typedef VectorNcoeff

```cpp
typedef SplineSegmentType::VectorNcoeff model::DislocationSegment< dim >::VectorNcoeff;
```


### typedef GrainType

```cpp
typedef Grain<dim> model::DislocationSegment< dim >::GrainType;
```


### typedef GrainContainerType

```cpp
typedef std::set<const GrainType *> model::DislocationSegment< dim >::GrainContainerType;
```


### typedef GlidePlaneType

```cpp
typedef GlidePlane<dim> model::DislocationSegment< dim >::GlidePlaneType;
```


### typedef GlidePlaneContainerType

```cpp
typedef std::set<const GlidePlaneType *> model::DislocationSegment< dim >::GlidePlaneContainerType;
```


### typedef PlanarMeshFaceType

```cpp
typedef PlanarMeshFace<dim> model::DislocationSegment< dim >::PlanarMeshFaceType;
```


### typedef PlanarMeshFaceContainerType

```cpp
typedef std::set<const PlanarMeshFaceType *> model::DislocationSegment< dim >::PlanarMeshFaceContainerType;
```


### typedef QuadratureDynamicType

```cpp
typedef DislocationQuadraturePoint<dim>::QuadratureDynamicType model::DislocationSegment< dim >::QuadratureDynamicType;
```


### typedef ConcentrationMatrixType

```cpp
typedef Eigen::Matrix<double,mSize,2> model::DislocationSegment< dim >::ConcentrationMatrixType;
```


### typedef ConcentrationVectorType

```cpp
typedef Eigen::Matrix<double,mSize,1> model::DislocationSegment< dim >::ConcentrationVectorType;
```


## Public Functions Documentation

### function DislocationSegment

```cpp
DislocationSegment(
    LoopNetworkType *const net,
    const std::shared_ptr< NetworkNodeType > & nI,
    const std::shared_ptr< NetworkNodeType > & nJ
)
```


### function addLoopLink

```cpp
void addLoopLink(
    LoopLinkType *const pL
)
```


### function removeLoopLink

```cpp
void removeLoopLink(
    LoopLinkType *const pL
)
```


### function updateSlipSystem

```cpp
void updateSlipSystem()
```


### function meshLocation

```cpp
MeshLocation meshLocation() const
```


the position of *this relative to the bonudary: 1 = inside mesh 2 = on mesh boundary


### function isBoundarySegment

```cpp
bool isBoundarySegment() const
```


true if both nodes are boundary nodes, and the midpoint is on the boundary.


### function isGrainBoundarySegment

```cpp
bool isGrainBoundarySegment() const
```


### function updateGeometry

```cpp
void updateGeometry()
```


### function slipSystem

```cpp
const std::shared_ptr< SlipSystem > & slipSystem() const
```


### function hasZeroBurgers

```cpp
bool hasZeroBurgers() const
```


### function isGlissile

```cpp
bool isGlissile() const
```


### function isSessile

```cpp
bool isSessile() const
```


### function burgers

```cpp
const VectorDim & burgers() const
```


### function glidePlaneNormal

```cpp
const VectorDim & glidePlaneNormal() const
```


### function addToGlobalAssembly

```cpp
void addToGlobalAssembly(
    std::deque< Eigen::Triplet< double > > & kqqT,
    Eigen::VectorXd & FQ
) const
```


kqqTthe stiffness matrix of the network component 

FQthe force vector of the network component


### function createQuadraturePoints

```cpp
void createQuadraturePoints(
    const bool & isClimbStep
)
```


### function updateQuadraturePoints

```cpp
void updateQuadraturePoints(
    const bool & isClimbStep
)
```


### function velocityGroup

```cpp
int velocityGroup(
    const double & maxVelocity,
    const std::set< int > & subcyclingBins
) const
```


### function glidePlanes

```cpp
GlidePlaneContainerType glidePlanes() const
```


### function meshFaces

```cpp
PlanarMeshFaceContainerType meshFaces() const
```


### function isOnExternalBoundary

```cpp
bool isOnExternalBoundary() const
```


_isOnExternalBoundarySegment.


### function isOnInternalBoundary

```cpp
bool isOnInternalBoundary() const
```


### function isOnBoundary

```cpp
bool isOnBoundary() const
```


### function bndNormal

```cpp
VectorDim bndNormal() const
```


### function grains

```cpp
GrainContainerType grains() const
```


### function parallelAndCoincidentGlidePlanes

```cpp
std::vector< std::pair< const GlidePlane< dim > *const, const GlidePlane< dim > *const  > > parallelAndCoincidentGlidePlanes(
    const GlidePlaneContainerType & other
) const
```


### function snapToGlidePlanes

```cpp
VectorDim snapToGlidePlanes(
    const VectorDim & P
) const
```


### function climbDirection

```cpp
VectorDim climbDirection() const
```


### function concentrationMatrices

```cpp
ConcentrationMatrixType concentrationMatrices(
    const VectorDim & x,
    const ClusterDynamicsParameters< dim > & icp
) const
```


### function clusterConcentration

```cpp
ConcentrationVectorType clusterConcentration(
    const VectorDim & x,
    const ClusterDynamicsParameters< dim > & icp
) const
```


### function initFromFile

```cpp
static void initFromFile(
    const std::string & fileName
)
```


## Public Attributes Documentation

### variable Ndof

```cpp
static constexpr int Ndof = SplineSegmentType::Ndof;
```


### variable Ncoeff

```cpp
static constexpr int Ncoeff = SplineSegmentType::Ncoeff;
```


### variable mSize

```cpp
static constexpr int mSize =ClusterDynamicsParameters<dim>::mSize;
```


### variable zeroVector

```cpp
static const VectorDim zeroVector =DislocationSegment<dim>::VectorDim::Zero();
```


### variable quadPerLength

```cpp
static double quadPerLength =0.2;
```


### variable verboseDislocationSegment

```cpp
static int verboseDislocationSegment =0;
```


### variable Burgers

```cpp
VectorDim Burgers;
```


### variable BurgersNorm

```cpp
double BurgersNorm;
```

The Burgers vector. 

### variable straight

```cpp
StraightDislocationSegment< dim > straight;
```


### variable _slipSystem

```cpp
std::shared_ptr< SlipSystem > _slipSystem;
```


-------------------------------

Updated on 2026-07-21 at 18:38:10 +0000