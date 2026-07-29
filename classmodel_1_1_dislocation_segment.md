---

![Diagram](images/classmodel_1_1_dislocation_segment__inherit__graph.jpg)
title: model::DislocationSegment

---

# model::DislocationSegment



 [More...](#detailed-description)


`#include <DislocationSegment.h>`

Inherits from [model::NetworkLink< DislocationSegment< dim > >](classmodel_1_1_network_link), [model::SplineSegment< dim, 0 >](classmodel_1_1_spline_segment), [model::DislocationQuadraturePointContainer< dim >](classmodel_1_1_dislocation_quadrature_point_container), [model::StaticID< Derived >](classmodel_1_1_static_i_d), [model::CRTP< Derived >](classmodel_1_1_c_r_t_p), [model::NetworkBase< Derived, std::pair< size_t, size_t > >](classmodel_1_1_network_base), std::set< TypeTraits< Derived >::LoopLinkType * >, [model::ParametricCurve< SplineSegment< _dim, corder >, _dim >](classmodel_1_1_parametric_curve)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [TypeTraits](structmodel_1_1_type_traits)< [DislocationSegment](classmodel_1_1_dislocation_segment)< [dim](classmodel_1_1_spline_segment#variable-dim) > > | **[TraitsType](classmodel_1_1_dislocation_segment#typedef-traitstype)**  |
| typedef TraitsType::LoopNetworkType | **[LoopNetworkType](classmodel_1_1_dislocation_segment#typedef-loopnetworktype)**  |
| typedef [TraitsType::LoopType](structmodel_1_1_dislocation_network_traits_base#typedef-looptype) | **[LoopType](classmodel_1_1_dislocation_segment#typedef-looptype)**  |
| typedef [TraitsType::LoopNodeType](structmodel_1_1_dislocation_network_traits_base#typedef-loopnodetype) | **[LoopNodeType](classmodel_1_1_dislocation_segment#typedef-loopnodetype)**  |
| typedef TraitsType::LoopLinkType | **[LoopLinkType](classmodel_1_1_dislocation_segment#typedef-looplinktype)**  |
| typedef TraitsType::NetworkNodeType | **[NetworkNodeType](classmodel_1_1_dislocation_segment#typedef-networknodetype)**  |
| typedef [TraitsType::NetworkLinkType](structmodel_1_1_dislocation_network_traits_base#typedef-networklinktype) | **[NetworkLinkType](classmodel_1_1_dislocation_segment#typedef-networklinktype)**  |
| typedef [TraitsType::FlowType](structmodel_1_1_dislocation_network_traits_base#typedef-flowtype) | **[FlowType](classmodel_1_1_dislocation_segment#typedef-flowtype)**  |
| typedef TraitsType::VectorDim | **[VectorDim](classmodel_1_1_dislocation_segment#typedef-vectordim)**  |
| typedef [TraitsType::MatrixDim](structmodel_1_1_dislocation_network_traits_base#typedef-matrixdim) | **[MatrixDim](classmodel_1_1_dislocation_segment#typedef-matrixdim)**  |
| typedef [TraitsType::MeshLocation](structmodel_1_1_dislocation_network_traits_base#enum-meshlocation) | **[MeshLocation](classmodel_1_1_dislocation_segment#typedef-meshlocation)**  |
| typedef [SplineSegment](classmodel_1_1_spline_segment)< [dim](classmodel_1_1_spline_segment#variable-dim), 0 > | **[SplineSegmentType](classmodel_1_1_dislocation_segment#typedef-splinesegmenttype)**  |
| typedef [SplineSegmentType::VectorNdof](classmodel_1_1_spline_segment#typedef-vectorndof) | **[VectorNdof](classmodel_1_1_dislocation_segment#typedef-vectorndof)**  |
| typedef [SplineSegmentType::MatrixNdof](classmodel_1_1_spline_segment#typedef-matrixndof) | **[MatrixNdof](classmodel_1_1_dislocation_segment#typedef-matrixndof)**  |
| typedef [SplineSegmentType::VectorNcoeff](classmodel_1_1_spline_segment#typedef-vectorncoeff) | **[VectorNcoeff](classmodel_1_1_dislocation_segment#typedef-vectorncoeff)**  |
| typedef [Grain](classmodel_1_1_grain)< [dim](classmodel_1_1_spline_segment#variable-dim) > | **[GrainType](classmodel_1_1_dislocation_segment#typedef-graintype)**  |
| typedef std::set< const [GrainType](classmodel_1_1_dislocation_segment#typedef-graintype) * > | **[GrainContainerType](classmodel_1_1_dislocation_segment#typedef-graincontainertype)**  |
| typedef [GlidePlane](structmodel_1_1_glide_plane)< [dim](classmodel_1_1_spline_segment#variable-dim) > | **[GlidePlaneType](classmodel_1_1_dislocation_segment#typedef-glideplanetype)**  |
| typedef std::set< const [GlidePlaneType](classmodel_1_1_dislocation_segment#typedef-glideplanetype) * > | **[GlidePlaneContainerType](classmodel_1_1_dislocation_segment#typedef-glideplanecontainertype)**  |
| typedef [PlanarMeshFace](structmodel_1_1_planar_mesh_face)< [dim](classmodel_1_1_spline_segment#variable-dim) > | **[PlanarMeshFaceType](classmodel_1_1_dislocation_segment#typedef-planarmeshfacetype)**  |
| typedef std::set< const [PlanarMeshFaceType](classmodel_1_1_dislocation_segment#typedef-planarmeshfacetype) * > | **[PlanarMeshFaceContainerType](classmodel_1_1_dislocation_segment#typedef-planarmeshfacecontainertype)**  |
| typedef [DislocationQuadraturePoint](structmodel_1_1_dislocation_quadrature_point)< [dim](classmodel_1_1_spline_segment#variable-dim) >::[QuadratureDynamicType](structmodel_1_1_quadrature_dynamic) | **[QuadratureDynamicType](classmodel_1_1_dislocation_segment#typedef-quadraturedynamictype)**  |
| typedef Eigen::Matrix< double, [mSize](classmodel_1_1_dislocation_segment#variable-msize), 2 > | **[ConcentrationMatrixType](classmodel_1_1_dislocation_segment#typedef-concentrationmatrixtype)**  |
| typedef Eigen::Matrix< double, [mSize](classmodel_1_1_dislocation_segment#variable-msize), 1 > | **[ConcentrationVectorType](classmodel_1_1_dislocation_segment#typedef-concentrationvectortype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DislocationSegment](classmodel_1_1_dislocation_segment#function-dislocationsegment)**([LoopNetworkType](classmodel_1_1_dislocation_segment#typedef-loopnetworktype) *const net, const std::shared_ptr< [NetworkNodeType](classmodel_1_1_dislocation_segment#typedef-networknodetype) > & nI, const std::shared_ptr< [NetworkNodeType](classmodel_1_1_dislocation_segment#typedef-networknodetype) > & nJ) |
| void | **[addLoopLink](classmodel_1_1_dislocation_segment#function-addlooplink)**([LoopLinkType](classmodel_1_1_dislocation_segment#typedef-looplinktype) *const pL) |
| void | **[removeLoopLink](classmodel_1_1_dislocation_segment#function-removelooplink)**([LoopLinkType](classmodel_1_1_dislocation_segment#typedef-looplinktype) *const pL) |
| void | **[updateSlipSystem](classmodel_1_1_dislocation_segment#function-updateslipsystem)**() |
| [MeshLocation](structmodel_1_1_dislocation_network_traits_base#enum-meshlocation) | **[meshLocation](classmodel_1_1_dislocation_segment#function-meshlocation)**() const |
| bool | **[isBoundarySegment](classmodel_1_1_dislocation_segment#function-isboundarysegment)**() const |
| bool | **[isGrainBoundarySegment](classmodel_1_1_dislocation_segment#function-isgrainboundarysegment)**() const |
| void | **[updateGeometry](classmodel_1_1_dislocation_segment#function-updategeometry)**() |
| const std::shared_ptr< [SlipSystem](structmodel_1_1_slip_system) > & | **[slipSystem](classmodel_1_1_dislocation_segment#function-slipsystem)**() const |
| bool | **[hasZeroBurgers](classmodel_1_1_dislocation_segment#function-haszeroburgers)**() const |
| bool | **[isGlissile](classmodel_1_1_dislocation_segment#function-isglissile)**() const |
| bool | **[isSessile](classmodel_1_1_dislocation_segment#function-issessile)**() const |
| const [VectorDim](classmodel_1_1_dislocation_segment#typedef-vectordim) & | **[burgers](classmodel_1_1_dislocation_segment#function-burgers)**() const |
| const [VectorDim](classmodel_1_1_dislocation_segment#typedef-vectordim) & | **[glidePlaneNormal](classmodel_1_1_dislocation_segment#function-glideplanenormal)**() const |
| void | **[addToGlobalAssembly](classmodel_1_1_dislocation_segment#function-addtoglobalassembly)**(std::deque< Eigen::Triplet< double > > & kqqT, Eigen::VectorXd & FQ) const |
| void | **[createQuadraturePoints](classmodel_1_1_dislocation_segment#function-createquadraturepoints)**(const bool & isClimbStep) |
| void | **[updateQuadraturePoints](classmodel_1_1_dislocation_segment#function-updatequadraturepoints)**(const bool & isClimbStep) |
| int | **[velocityGroup](classmodel_1_1_dislocation_segment#function-velocitygroup)**(const double & maxVelocity, const std::set< int > & subcyclingBins) const |
| [GlidePlaneContainerType](classmodel_1_1_dislocation_segment#typedef-glideplanecontainertype) | **[glidePlanes](classmodel_1_1_dislocation_segment#function-glideplanes)**() const |
| [PlanarMeshFaceContainerType](classmodel_1_1_dislocation_segment#typedef-planarmeshfacecontainertype) | **[meshFaces](classmodel_1_1_dislocation_segment#function-meshfaces)**() const |
| bool | **[isOnExternalBoundary](classmodel_1_1_dislocation_segment#function-isonexternalboundary)**() const |
| bool | **[isOnInternalBoundary](classmodel_1_1_dislocation_segment#function-isoninternalboundary)**() const |
| bool | **[isOnBoundary](classmodel_1_1_dislocation_segment#function-isonboundary)**() const |
| [VectorDim](classmodel_1_1_dislocation_segment#typedef-vectordim) | **[bndNormal](classmodel_1_1_dislocation_segment#function-bndnormal)**() const |
| [GrainContainerType](classmodel_1_1_dislocation_segment#typedef-graincontainertype) | **[grains](classmodel_1_1_dislocation_segment#function-grains)**() const |
| [std::vector](infinite_displacement_8m#function-vector)< std::pair< const [GlidePlane](structmodel_1_1_glide_plane)< [dim](classmodel_1_1_spline_segment#variable-dim) > *const, const [GlidePlane](structmodel_1_1_glide_plane)< [dim](classmodel_1_1_spline_segment#variable-dim) > *const  > > | **[parallelAndCoincidentGlidePlanes](classmodel_1_1_dislocation_segment#function-parallelandcoincidentglideplanes)**(const [GlidePlaneContainerType](classmodel_1_1_dislocation_segment#typedef-glideplanecontainertype) & other) const |
| [VectorDim](classmodel_1_1_dislocation_segment#typedef-vectordim) | **[snapToGlidePlanes](classmodel_1_1_dislocation_segment#function-snaptoglideplanes)**(const [VectorDim](classmodel_1_1_dislocation_segment#typedef-vectordim) & P) const |
| [VectorDim](classmodel_1_1_dislocation_segment#typedef-vectordim) | **[climbDirection](classmodel_1_1_dislocation_segment#function-climbdirection)**() const |
| [ConcentrationMatrixType](classmodel_1_1_dislocation_segment#typedef-concentrationmatrixtype) | **[concentrationMatrices](classmodel_1_1_dislocation_segment#function-concentrationmatrices)**(const [VectorDim](classmodel_1_1_dislocation_segment#typedef-vectordim) & x, const [ClusterDynamicsParameters](structmodel_1_1_cluster_dynamics_parameters)< [dim](classmodel_1_1_spline_segment#variable-dim) > & icp) const |
| [ConcentrationVectorType](classmodel_1_1_dislocation_segment#typedef-concentrationvectortype) | **[clusterConcentration](classmodel_1_1_dislocation_segment#function-clusterconcentration)**(const [VectorDim](classmodel_1_1_dislocation_segment#typedef-vectordim) & x, const [ClusterDynamicsParameters](structmodel_1_1_cluster_dynamics_parameters)< [dim](classmodel_1_1_spline_segment#variable-dim) > & icp) const |
| void | **[initFromFile](classmodel_1_1_dislocation_segment#function-initfromfile)**(const [std::string](triangle_8cpp#variable-string) & fileName) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[Ndof](classmodel_1_1_dislocation_segment#variable-ndof)**  |
| constexpr int | **[Ncoeff](classmodel_1_1_dislocation_segment#variable-ncoeff)**  |
| constexpr int | **[mSize](classmodel_1_1_dislocation_segment#variable-msize)**  |
| const [VectorDim](classmodel_1_1_dislocation_segment#typedef-vectordim) | **[zeroVector](classmodel_1_1_dislocation_segment#variable-zerovector)**  |
| double | **[quadPerLength](classmodel_1_1_dislocation_segment#variable-quadperlength)**  |
| int | **[verboseDislocationSegment](classmodel_1_1_dislocation_segment#variable-verbosedislocationsegment)**  |
| [VectorDim](classmodel_1_1_dislocation_segment#typedef-vectordim) | **[Burgers](classmodel_1_1_dislocation_segment#variable-burgers)**  |
| double | **[BurgersNorm](classmodel_1_1_dislocation_segment#variable-burgersnorm)** <br>The Burgers vector.  |
| [StraightDislocationSegment](classmodel_1_1_straight_dislocation_segment)< [dim](classmodel_1_1_spline_segment#variable-dim) > | **[straight](classmodel_1_1_dislocation_segment#variable-straight)**  |
| std::shared_ptr< [SlipSystem](structmodel_1_1_slip_system) > | **[_slipSystem](classmodel_1_1_dislocation_segment#variable--slipsystem)**  |

## Additional inherited members

**Public Types inherited from [model::NetworkLink< DislocationSegment< dim > >](classmodel_1_1_network_link)**

|                | Name           |
| -------------- | -------------- |
| typedef [NetworkBase](classmodel_1_1_network_base)< Derived, std::pair< size_t, size_t > > | **[NetworkBaseType](classmodel_1_1_network_link#typedef-networkbasetype)**  |
| typedef std::set< [LoopLinkType](classmodel_1_1_network_link#typedef-looplinktype) * > | **[LoopLinkContainerType](classmodel_1_1_network_link#typedef-looplinkcontainertype)**  |

**Public Functions inherited from [model::NetworkLink< DislocationSegment< dim > >](classmodel_1_1_network_link)**

|                | Name           |
| -------------- | -------------- |
| | **[NetworkLink](classmodel_1_1_network_link#function-networklink)**([LoopNetworkType](classmodel_1_1_network_link#typedef-loopnetworktype) *const loopNetwork, const std::shared_ptr< [NetworkNodeType](classmodel_1_1_network_link#typedef-networknodetype) > & nI, const std::shared_ptr< [NetworkNodeType](classmodel_1_1_network_link#typedef-networknodetype) > & nJ) |
| | **[~NetworkLink](classmodel_1_1_network_link#function-~networklink)**() |
| std::set< [LoopType](classmodel_1_1_network_link#typedef-looptype) * > | **[loops](classmodel_1_1_network_link#function-loops)**() const |
| std::set< size_t > | **[loopIDs](classmodel_1_1_network_link#function-loopids)**() const |
| [LoopLinkContainerType](classmodel_1_1_network_link#typedef-looplinkcontainertype) & | **[loopLinks](classmodel_1_1_network_link#function-looplinks)**() |
| const [LoopLinkContainerType](classmodel_1_1_network_link#typedef-looplinkcontainertype) & | **[loopLinks](classmodel_1_1_network_link#function-looplinks)**() const |
| [std::string](triangle_8cpp#variable-string) | **[tag](classmodel_1_1_network_link#function-tag)**() const |
| [NetworkBaseType::KeyType](classmodel_1_1_network_base#typedef-keytype) | **[getKey](classmodel_1_1_network_link#function-getkey)**(const [LoopLinkType](classmodel_1_1_network_link#typedef-looplinktype) *const pL) |
| [NetworkBaseType::KeyType](classmodel_1_1_network_base#typedef-keytype) | **[getKey](classmodel_1_1_network_link#function-getkey)**(const std::shared_ptr< [NetworkNodeType](classmodel_1_1_network_link#typedef-networknodetype) > & Ni, const std::shared_ptr< [NetworkNodeType](classmodel_1_1_network_link#typedef-networknodetype) > & Nj) |
| [NetworkBaseType::KeyType](classmodel_1_1_network_base#typedef-keytype) | **[getKey](classmodel_1_1_network_link#function-getkey)**(const size_t & i, const size_t & j) |

**Public Attributes inherited from [model::NetworkLink< DislocationSegment< dim > >](classmodel_1_1_network_link)**

|                | Name           |
| -------------- | -------------- |
| const std::shared_ptr< [NetworkNodeType](classmodel_1_1_network_link#typedef-networknodetype) > | **[source](classmodel_1_1_network_link#variable-source)**  |
| const std::shared_ptr< [NetworkNodeType](classmodel_1_1_network_link#typedef-networknodetype) > | **[sink](classmodel_1_1_network_link#variable-sink)**  |
| int | **[verboseLevel](classmodel_1_1_network_link#variable-verboselevel)**  |

**Public Types inherited from [model::SplineSegment< dim, 0 >](classmodel_1_1_spline_segment)**

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, 1, [Ncoeff](classmodel_1_1_spline_segment#variable-ncoeff) > | **[RowNcoeff](classmodel_1_1_spline_segment#typedef-rowncoeff)**  |
| typedef Eigen::Matrix< double, 1, [Ncoeff](classmodel_1_1_spline_segment#variable-ncoeff)-1 > | **[RowNcoeffu](classmodel_1_1_spline_segment#typedef-rowncoeffu)**  |
| typedef Eigen::Matrix< double, 1, [Ncoeff](classmodel_1_1_spline_segment#variable-ncoeff)-2 > | **[RowNcoeffuu](classmodel_1_1_spline_segment#typedef-rowncoeffuu)**  |
| typedef Eigen::Matrix< double, [Ncoeff](classmodel_1_1_spline_segment#variable-ncoeff), [Ncoeff](classmodel_1_1_spline_segment#variable-ncoeff) > | **[MatrixNcoeff](classmodel_1_1_spline_segment#typedef-matrixncoeff)**  |
| typedef Eigen::Matrix< double, [Ncoeff](classmodel_1_1_spline_segment#variable-ncoeff), [dim](classmodel_1_1_spline_segment#variable-dim) > | **[MatrixNcoeffDim](classmodel_1_1_spline_segment#typedef-matrixncoeffdim)**  |
| typedef Eigen::Matrix< double, [dim](classmodel_1_1_spline_segment#variable-dim), [Ndof](classmodel_1_1_spline_segment#variable-ndof) > | **[MatrixDimNdof](classmodel_1_1_spline_segment#typedef-matrixdimndof)**  |
| typedef [SplineSegmentBase](classmodel_1_1_spline_segment_base)< [dim](classmodel_1_1_spline_segment#variable-dim), corder > | **[SplineSegmentBaseType](classmodel_1_1_spline_segment#typedef-splinesegmentbasetype)**  |
| typedef [ParametricCurve](classmodel_1_1_parametric_curve)< [SplineSegment](classmodel_1_1_spline_segment)< _dim, corder >, [dim](classmodel_1_1_spline_segment#variable-dim) > | **[ParametricCurveType](classmodel_1_1_spline_segment#typedef-parametriccurvetype)**  |

**Public Functions inherited from [model::SplineSegment< dim, 0 >](classmodel_1_1_spline_segment)**

|                | Name           |
| -------------- | -------------- |
| | **[SplineSegment](classmodel_1_1_spline_segment#function-splinesegment)**(const [VectorDim](classmodel_1_1_spline_segment#typedef-vectordim) & sourceP_in, const [VectorDim](classmodel_1_1_spline_segment#typedef-vectordim) & sinkP_in) |
| [MatrixNcoeffDim](classmodel_1_1_spline_segment#typedef-matrixncoeffdim) | **[hermiteDofs](classmodel_1_1_spline_segment#function-hermitedofs)**() const |
| std::pair< Eigen::Matrix< double, [Ncoeff](classmodel_1_1_spline_segment#variable-ncoeff), Eigen::Dynamic >, Eigen::Matrix< double, Eigen::Dynamic, [dim](classmodel_1_1_spline_segment#variable-dim) > > | **[hermite2posMatrix](classmodel_1_1_spline_segment#function-hermite2posmatrix)**() const |
| SplineSegmentBaseType::H2PmapType | **[hermite2posMap](classmodel_1_1_spline_segment#function-hermite2posmap)**() const |
| Eigen::Matrix< double, [dim](classmodel_1_1_spline_segment#variable-dim), [Ncoeff](classmodel_1_1_spline_segment#variable-ncoeff) > | **[hermiteCoefficients](classmodel_1_1_spline_segment#function-hermitecoefficients)**() const |
| Eigen::Matrix< double, [dim](classmodel_1_1_spline_segment#variable-dim), [Ncoeff](classmodel_1_1_spline_segment#variable-ncoeff) > | **[polynomialCoeff](classmodel_1_1_spline_segment#function-polynomialcoeff)**() const |
| [MatrixNcoeff](classmodel_1_1_spline_segment#typedef-matrixncoeff) | **[sfCoeffs](classmodel_1_1_spline_segment#function-sfcoeffs)**() const |
| const [VectorDim](classmodel_1_1_spline_segment#typedef-vectordim) & | **[chord](classmodel_1_1_spline_segment#function-chord)**() const |
| const double & | **[chordLength](classmodel_1_1_spline_segment#function-chordlength)**() const |
| const double & | **[chordLengthSquared](classmodel_1_1_spline_segment#function-chordlengthsquared)**() const |
| const [VectorDim](classmodel_1_1_spline_segment#typedef-vectordim) & | **[unitDirection](classmodel_1_1_spline_segment#function-unitdirection)**() const |
| double | **[parametricChordLength](classmodel_1_1_spline_segment#function-parametricchordlength)**() const |
| [VectorDim](classmodel_1_1_spline_segment#typedef-vectordim) | **[get_r](classmodel_1_1_spline_segment#function-get-r)**(const double & u) const |
| [RowNcoeff](classmodel_1_1_spline_segment#typedef-rowncoeff) | **[sf](classmodel_1_1_spline_segment#function-sf)**(const double & u) const |
| [VectorDim](classmodel_1_1_spline_segment#typedef-vectordim) | **[get_ru](classmodel_1_1_spline_segment#function-get-ru)**(const double & uin) const |
| [VectorDim](classmodel_1_1_spline_segment#typedef-vectordim) | **[get_rmu](classmodel_1_1_spline_segment#function-get-rmu)**(const double & uin) const |
| [VectorDim](classmodel_1_1_spline_segment#typedef-vectordim) | **[get_ruu](classmodel_1_1_spline_segment#function-get-ruu)**(const double & uin) const |
| [VectorDim](classmodel_1_1_spline_segment#typedef-vectordim) | **[get_rmumu](classmodel_1_1_spline_segment#function-get-rmumu)**(const double & uin) const |
| std::pair< double, std::pair< double, [VectorDim](classmodel_1_1_spline_segment#typedef-vectordim) > > | **[closestPoint](classmodel_1_1_spline_segment#function-closestpoint)**(const [VectorDim](classmodel_1_1_spline_segment#typedef-vectordim) & P0) const |

**Public Attributes inherited from [model::SplineSegment< dim, 0 >](classmodel_1_1_spline_segment)**

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dim](classmodel_1_1_spline_segment#variable-dim)**  |
| constexpr int | **[pOrder](classmodel_1_1_spline_segment#variable-porder)**  |
| constexpr int | **[eigenSize](classmodel_1_1_spline_segment#variable-eigensize)**  |
| double | **[alpha](classmodel_1_1_spline_segment#variable-alpha)**  |
| const [VectorDim](classmodel_1_1_spline_segment#typedef-vectordim) & | **[sourceP](classmodel_1_1_spline_segment#variable-sourcep)**  |
| const [VectorDim](classmodel_1_1_spline_segment#typedef-vectordim) & | **[sinkP](classmodel_1_1_spline_segment#variable-sinkp)**  |

**Public Functions inherited from [model::DislocationQuadraturePointContainer< dim >](classmodel_1_1_dislocation_quadrature_point_container)**

|                | Name           |
| -------------- | -------------- |
| void | **[update](classmodel_1_1_dislocation_quadrature_point_container#function-update)**(const [LinkType](classmodel_1_1_dislocation_segment) & parentSegment, const bool & isClimbStep) |
| void | **[create](classmodel_1_1_dislocation_quadrature_point_container#function-create)**(const [LinkType](classmodel_1_1_dislocation_segment) & parentSegment, const double & quadPerLength, const bool & isClimbStep) |
| const [DislocationQuadraturePointContainerType](classmodel_1_1_dislocation_quadrature_point_container) & | **[quadraturePoints](classmodel_1_1_dislocation_quadrature_point_container#function-quadraturepoints)**() const |
| [DislocationQuadraturePointContainerType](classmodel_1_1_dislocation_quadrature_point_container) & | **[quadraturePoints](classmodel_1_1_dislocation_quadrature_point_container#function-quadraturepoints)**() |
| const [DislocationQuadraturePointType](structmodel_1_1_dislocation_quadrature_point) & | **[quadraturePoint](classmodel_1_1_dislocation_quadrature_point_container#function-quadraturepoint)**(const int & k) const |
| VectorNdof | **[nodalVelocityVector](classmodel_1_1_dislocation_quadrature_point_container#function-nodalvelocityvector)**(const [LinkType](classmodel_1_1_dislocation_segment) & parentSegment) const |
| MatrixNdof | **[nodalVelocityMatrix](classmodel_1_1_dislocation_quadrature_point_container#function-nodalvelocitymatrix)**(const [LinkType](classmodel_1_1_dislocation_segment) & parentSegment) const |
| VectorDim | **[glideVelocityIntegral](classmodel_1_1_dislocation_quadrature_point_container#function-glidevelocityintegral)**() const |
| VectorDim | **[pkIntegral](classmodel_1_1_dislocation_quadrature_point_container#function-pkintegral)**() const |
| MatrixDim | **[stressIntegral](classmodel_1_1_dislocation_quadrature_point_container#function-stressintegral)**() const |

**Public Functions inherited from [model::StaticID< Derived >](classmodel_1_1_static_i_d)**

|                | Name           |
| -------------- | -------------- |
| | **[StaticID](classmodel_1_1_static_i_d#function-staticid)**() |
| | **[StaticID](classmodel_1_1_static_i_d#function-staticid)**(const [StaticID](classmodel_1_1_static_i_d) & ) |
| size_t | **[nextID](classmodel_1_1_static_i_d#function-nextid)**() |
| size_t & | **[get_count](classmodel_1_1_static_i_d#function-get-count)**() |
| void | **[set_count](classmodel_1_1_static_i_d#function-set-count)**(const size_t & newCount) |
| void | **[force_count](classmodel_1_1_static_i_d#function-force-count)**(const size_t & newCount) |
| void | **[set_increment](classmodel_1_1_static_i_d#function-set-increment)**(const size_t & newIncrement) |

**Public Attributes inherited from [model::StaticID< Derived >](classmodel_1_1_static_i_d)**

|                | Name           |
| -------------- | -------------- |
| const size_t | **[sID](classmodel_1_1_static_i_d#variable-sid)** <br>The static ID of this.  |

**Public Functions inherited from [model::CRTP< Derived >](classmodel_1_1_c_r_t_p)**

|                | Name           |
| -------------- | -------------- |
| | **[CRTP](classmodel_1_1_c_r_t_p#function-crtp)**()<br>The default constructor.  |

**Protected Functions inherited from [model::CRTP< Derived >](classmodel_1_1_c_r_t_p)**

|                | Name           |
| -------------- | -------------- |
| Derived & | **[derived](classmodel_1_1_c_r_t_p#function-derived)**()<br>[A](class_a) reference to the derived object.  |
| Derived * | **[p_derived](classmodel_1_1_c_r_t_p#function-p-derived)**()<br>[A](class_a) pointer to the derived object.  |
| const Derived & | **[derived](classmodel_1_1_c_r_t_p#function-derived)**() const<br>[A](class_a) reference to the const derived object.  |
| const Derived * | **[p_derived](classmodel_1_1_c_r_t_p#function-p-derived)**() const<br>[A](class_a) pointer to the const derived object.  |

**Public Types inherited from [model::NetworkBase< Derived, std::pair< size_t, size_t > >](classmodel_1_1_network_base)**

|                | Name           |
| -------------- | -------------- |
| typedef _KeyType | **[KeyType](classmodel_1_1_network_base#typedef-keytype)**  |

**Public Functions inherited from [model::NetworkBase< Derived, std::pair< size_t, size_t > >](classmodel_1_1_network_base)**

|                | Name           |
| -------------- | -------------- |
| | **[NetworkBase](classmodel_1_1_network_base#function-networkbase)**(const [NetworkBase](classmodel_1_1_network_base)< LoopNetworkType, [KeyType](classmodel_1_1_network_base#typedef-keytype) > & ) =delete |
| [NetworkBase](classmodel_1_1_network_base) & | **[operator=](classmodel_1_1_network_base#function-operator=)**(const [NetworkBase](classmodel_1_1_network_base)< LoopNetworkType, [KeyType](classmodel_1_1_network_base#typedef-keytype) > & other) =delete |
| | **[NetworkBase](classmodel_1_1_network_base#function-networkbase)**(LoopNetworkType *const metwork_in, WeakPtrContainerType *const wpc, const [KeyType](classmodel_1_1_network_base#typedef-keytype) & key_in) |
| | **[~NetworkBase](classmodel_1_1_network_base#function-~networkbase)**() |
| const LoopNetworkType & | **[network](classmodel_1_1_network_base#function-network)**() const |
| LoopNetworkType & | **[network](classmodel_1_1_network_base#function-network)**() |
| LoopNetworkType * | **[p_network](classmodel_1_1_network_base#function-p-network)**() const |
| size_t | **[networkID](classmodel_1_1_network_base#function-networkid)**() const |

**Public Attributes inherited from [model::NetworkBase< Derived, std::pair< size_t, size_t > >](classmodel_1_1_network_base)**

|                | Name           |
| -------------- | -------------- |
| const [KeyType](classmodel_1_1_network_base#typedef-keytype) | **[key](classmodel_1_1_network_base#variable-key)**  |

**Public Functions inherited from [model::ParametricCurve< SplineSegment< _dim, corder >, _dim >](classmodel_1_1_parametric_curve)**

|                | Name           |
| -------------- | -------------- |
| double | **[get_j](classmodel_1_1_parametric_curve#function-get-j)**(const double & u) const |
| double | **[get_jSquare](classmodel_1_1_parametric_curve#function-get-jsquare)**(const double & u) const |
| VectorDim | **[get_rl](classmodel_1_1_parametric_curve#function-get-rl)**(const double & u) const |
| double | **[get_ju](classmodel_1_1_parametric_curve#function-get-ju)**(const double & u) const |
| VectorDim | **[get_rll](classmodel_1_1_parametric_curve#function-get-rll)**(const double & u) const |
| double | **[get_kappa](classmodel_1_1_parametric_curve#function-get-kappa)**(const double & u) const<br>the scalar curvature  |
| template <short unsigned int qOrder,template< short unsigned int, size_t > class QuadratureRule\> <br>double | **[arcLength](classmodel_1_1_parametric_curve#function-arclength)**() const |
| template <short unsigned int qOrder,template< short unsigned int, size_t > class QuadratureRule\> <br>VectorDim | **[rm](classmodel_1_1_parametric_curve#function-rm)**() const |
| VectorDim | **[rm_integrand](classmodel_1_1_parametric_curve#function-rm-integrand)**(const double & u) const |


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

Updated on 2026-07-29 at 15:47:13 +0000
