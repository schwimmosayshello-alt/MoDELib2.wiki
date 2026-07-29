---

![Diagram](images/classmodel_1_1_dislocation_network__inherit__graph.jpg)
title: model::DislocationNetwork

---

# model::DislocationNetwork



 [More...](#detailed-description)


`#include <DislocationNetwork.h>`

Inherits from [model::MicrostructureBase< dim >](structmodel_1_1_microstructure_base), [model::LoopNetwork< DislocationNetwork< dim > >](classmodel_1_1_loop_network), [model::CRTP< Derived >](classmodel_1_1_c_r_t_p), [model::WeakPtrFactory< Derived, TypeTraits< Derived >::LoopType >](structmodel_1_1_weak_ptr_factory), std::map< TypeTraits< Derived >::LoopLinkType::KeyType, TypeTraits< Derived >::LoopLinkType >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [TypeTraits](structmodel_1_1_type_traits)< [DislocationNetwork](classmodel_1_1_dislocation_network)< dim > > | **[TraitsType](classmodel_1_1_dislocation_network#typedef-traitstype)**  |
| typedef [TraitsType::LoopNetworkType](structmodel_1_1_dislocation_network_traits_base#typedef-loopnetworktype) | **[LoopNetworkType](classmodel_1_1_dislocation_network#typedef-loopnetworktype)**  |
| typedef [TraitsType::LoopType](structmodel_1_1_dislocation_network_traits_base#typedef-looptype) | **[LoopType](classmodel_1_1_dislocation_network#typedef-looptype)**  |
| typedef [TraitsType::LoopNodeType](structmodel_1_1_dislocation_network_traits_base#typedef-loopnodetype) | **[LoopNodeType](classmodel_1_1_dislocation_network#typedef-loopnodetype)**  |
| typedef [TraitsType::LoopLinkType](structmodel_1_1_dislocation_network_traits_base#typedef-looplinktype) | **[LoopLinkType](classmodel_1_1_dislocation_network#typedef-looplinktype)**  |
| typedef TraitsType::NetworkNodeType | **[NetworkNodeType](classmodel_1_1_dislocation_network#typedef-networknodetype)**  |
| typedef [TraitsType::NetworkLinkType](structmodel_1_1_dislocation_network_traits_base#typedef-networklinktype) | **[NetworkLinkType](classmodel_1_1_dislocation_network#typedef-networklinktype)**  |
| typedef [TraitsType::FlowType](structmodel_1_1_dislocation_network_traits_base#typedef-flowtype) | **[FlowType](classmodel_1_1_dislocation_network#typedef-flowtype)**  |
| typedef TraitsType::VectorDim | **[VectorDim](classmodel_1_1_dislocation_network#typedef-vectordim)**  |
| typedef [TraitsType::VectorLowerDim](structmodel_1_1_dislocation_network_traits_base#typedef-vectorlowerdim) | **[VectorLowerDim](classmodel_1_1_dislocation_network#typedef-vectorlowerdim)**  |
| typedef [TraitsType::MatrixDim](structmodel_1_1_dislocation_network_traits_base#typedef-matrixdim) | **[MatrixDim](classmodel_1_1_dislocation_network#typedef-matrixdim)**  |
| typedef [MicrostructureContainer](structmodel_1_1_microstructure_container)< dim > | **[MicrostructureContainerType](classmodel_1_1_dislocation_network#typedef-microstructurecontainertype)**  |
| typedef [MicrostructureBase](structmodel_1_1_microstructure_base)< dim >::[ElementType](classmodel_1_1_dislocation_network#typedef-elementtype) | **[ElementType](classmodel_1_1_dislocation_network#typedef-elementtype)**  |
| typedef [MicrostructureBase](structmodel_1_1_microstructure_base)< dim >::[NodeType](classmodel_1_1_dislocation_network#typedef-nodetype) | **[NodeType](classmodel_1_1_dislocation_network#typedef-nodetype)**  |
| typedef [MicrostructureBase](structmodel_1_1_microstructure_base)< dim >::[SimplexDim](classmodel_1_1_dislocation_network#typedef-simplexdim) | **[SimplexDim](classmodel_1_1_dislocation_network#typedef-simplexdim)**  |
| typedef [MicrostructureBase](structmodel_1_1_microstructure_base)< dim >::[VectorMSize](classmodel_1_1_dislocation_network#typedef-vectormsize) | **[VectorMSize](classmodel_1_1_dislocation_network#typedef-vectormsize)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[moveNodes](classmodel_1_1_dislocation_network#function-movenodes)**(const double & dt_in) |
| void | **[storeSingleGlideStepDiscreteEvents](classmodel_1_1_dislocation_network#function-storesingleglidestepdiscreteevents)**(const long int & runID) |
| void | **[executeSingleGlideStepDiscreteEvents](classmodel_1_1_dislocation_network#function-executesingleglidestepdiscreteevents)**(const long int & runID) |
| void | **[updateBoundaryNodes](classmodel_1_1_dislocation_network#function-updateboundarynodes)**() |
| bool | **[contract](classmodel_1_1_dislocation_network#function-contract)**(std::shared_ptr< [NetworkNodeType](classmodel_1_1_dislocation_network#typedef-networknodetype) > nA, std::shared_ptr< [NetworkNodeType](classmodel_1_1_dislocation_network#typedef-networknodetype) > nB) |
| | **[DislocationNetwork](classmodel_1_1_dislocation_network#function-dislocationnetwork)**([MicrostructureContainerType](classmodel_1_1_dislocation_network#typedef-microstructurecontainertype) & mc) |
| virtual void | **[initializeConfiguration](classmodel_1_1_dislocation_network#function-initializeconfiguration)**(const [DDconfigIO](classmodel_1_1_d_dconfig_i_o)< dim > & configIO, const std::ofstream & f_file, const std::ofstream & F_labels) override |
| virtual void | **[solve](classmodel_1_1_dislocation_network#function-solve)**() override |
| virtual void | **[reSolve](classmodel_1_1_dislocation_network#function-resolve)**() override |
| virtual double | **[getDt](classmodel_1_1_dislocation_network#function-getdt)**() const override |
| virtual void | **[output](classmodel_1_1_dislocation_network#function-output)**([DDconfigIO](classmodel_1_1_d_dconfig_i_o)< dim > & configIO, [DDauxIO](structmodel_1_1_d_daux_i_o)< dim > & auxIO, std::ofstream & f_file, std::ofstream & F_labels) const override |
| virtual void | **[updateConfiguration](classmodel_1_1_dislocation_network#function-updateconfiguration)**() override |
| virtual [MatrixDim](classmodel_1_1_dislocation_network#typedef-matrixdim) | **[averagePlasticDistortion](classmodel_1_1_dislocation_network#function-averageplasticdistortion)**() const override |
| virtual [MatrixDim](classmodel_1_1_dislocation_network#typedef-matrixdim) | **[averagePlasticDistortionRate](classmodel_1_1_dislocation_network#function-averageplasticdistortionrate)**() const override |
| [VectorDim](classmodel_1_1_dislocation_network#typedef-vectordim) | **[displacement](classmodel_1_1_dislocation_network#function-displacement)**(const [VectorDim](classmodel_1_1_dislocation_network#typedef-vectordim) & x, const [NodeType](classmodel_1_1_dislocation_network#typedef-nodetype) * const , const [ElementType](classmodel_1_1_dislocation_network#typedef-elementtype) * const , const [SimplexDim](classmodel_1_1_dislocation_network#typedef-simplexdim) * const ) const override |
| [MatrixDim](classmodel_1_1_dislocation_network#typedef-matrixdim) | **[stress](classmodel_1_1_dislocation_network#function-stress)**(const [VectorDim](classmodel_1_1_dislocation_network#typedef-vectordim) & x, const [NodeType](classmodel_1_1_dislocation_network#typedef-nodetype) * const , const [ElementType](classmodel_1_1_dislocation_network#typedef-elementtype) *const ele, const [SimplexDim](classmodel_1_1_dislocation_network#typedef-simplexdim) *const guess) const override |
| virtual [MatrixDim](classmodel_1_1_dislocation_network#typedef-matrixdim) | **[averageStress](classmodel_1_1_dislocation_network#function-averagestress)**() const override |
| [VectorDim](classmodel_1_1_dislocation_network#typedef-vectordim) | **[inelasticDisplacementRate](classmodel_1_1_dislocation_network#function-inelasticdisplacementrate)**(const [VectorDim](classmodel_1_1_dislocation_network#typedef-vectordim) & , const [NodeType](classmodel_1_1_dislocation_network#typedef-nodetype) * const , const [ElementType](classmodel_1_1_dislocation_network#typedef-elementtype) * const , const [SimplexDim](classmodel_1_1_dislocation_network#typedef-simplexdim) * const ) const override |
| [VectorMSize](classmodel_1_1_dislocation_network#typedef-vectormsize) | **[mobileConcentration](classmodel_1_1_dislocation_network#function-mobileconcentration)**(const [VectorDim](classmodel_1_1_dislocation_network#typedef-vectordim) & x, const [NodeType](classmodel_1_1_dislocation_network#typedef-nodetype) * const node, const [ElementType](classmodel_1_1_dislocation_network#typedef-elementtype) * const ele, const [SimplexDim](classmodel_1_1_dislocation_network#typedef-simplexdim) * const guess) const override |
| void | **[setConfiguration](classmodel_1_1_dislocation_network#function-setconfiguration)**(const [DDconfigIO](classmodel_1_1_d_dconfig_i_o)< dim > & evl) |
| void | **[addConfiguration](classmodel_1_1_dislocation_network#function-addconfiguration)**(const [DDconfigIO](classmodel_1_1_d_dconfig_i_o)< dim > & evl) |
| [MatrixDim](classmodel_1_1_dislocation_network#typedef-matrixdim) | **[averagePlasticStrain](classmodel_1_1_dislocation_network#function-averageplasticstrain)**() const |
| std::map< std::pair< int, int >, double > | **[slipSystemAveragePlasticDistortion](classmodel_1_1_dislocation_network#function-slipsystemaverageplasticdistortion)**() const |
| [MatrixDim](classmodel_1_1_dislocation_network#typedef-matrixdim) | **[averagePlasticStrainRate](classmodel_1_1_dislocation_network#function-averageplasticstrainrate)**() const |
| void | **[updateGeometry](classmodel_1_1_dislocation_network#function-updategeometry)**() |
| std::tuple< double, double, double, double > | **[networkLength](classmodel_1_1_dislocation_network#function-networklength)**() const |
| [std::vector](infinite_displacement_8m#function-vector)< std::tuple< double, double, double, double > > | **[networkLengthPerSlipSystem](classmodel_1_1_dislocation_network#function-networklengthperslipsystem)**() const |
| bool | **[isClimbStep](classmodel_1_1_dislocation_network#function-isclimbstep)**() const |
| const std::shared_ptr< [InclusionMicrostructure](structmodel_1_1_inclusion_microstructure)< dim > > & | **[inclusions](classmodel_1_1_dislocation_network#function-inclusions)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[NdofXnode](classmodel_1_1_dislocation_network#variable-ndofxnode)**  |
| int | **[verboseDislocationNetwork](classmodel_1_1_dislocation_network#variable-verbosedislocationnetwork)**  |
| size_t | **[glideStepsSinceLastClimb](classmodel_1_1_dislocation_network#variable-glidestepssincelastclimb)**  |
| std::shared_ptr< [DislocationGlideSolverBase](structmodel_1_1_dislocation_glide_solver_base)< [DislocationNetwork](classmodel_1_1_dislocation_network)< dim > > > | **[glideSolver](classmodel_1_1_dislocation_network#variable-glidesolver)**  |
| std::shared_ptr< [DislocationClimbSolverBase](structmodel_1_1_dislocation_climb_solver_base)< [DislocationNetwork](classmodel_1_1_dislocation_network)< dim > > > | **[climbSolver](classmodel_1_1_dislocation_network#variable-climbsolver)**  |
| [DislocationDynamicsBase](structmodel_1_1_dislocation_dynamics_base)< dim > & | **[ddBase](classmodel_1_1_dislocation_network#variable-ddbase)**  |
| [DislocationNetworkRemesh](classmodel_1_1_dislocation_network_remesh)< [LoopNetworkType](classmodel_1_1_dislocation_network#typedef-loopnetworktype) > | **[networkRemesher](classmodel_1_1_dislocation_network#variable-networkremesher)**  |
| [DislocationJunctionFormation](classmodel_1_1_dislocation_junction_formation)< [DislocationNetwork](classmodel_1_1_dislocation_network)< dim > > | **[junctionsMaker](classmodel_1_1_dislocation_network#variable-junctionsmaker)**  |
| const std::shared_ptr< [BaseCrossSlipModel](structmodel_1_1_base_cross_slip_model)< [DislocationNetwork](classmodel_1_1_dislocation_network)< dim > > > | **[crossSlipModel](classmodel_1_1_dislocation_network#variable-crossslipmodel)**  |
| [DislocationCrossSlip](classmodel_1_1_dislocation_cross_slip)< [DislocationNetwork](classmodel_1_1_dislocation_network)< dim > > | **[crossSlipMaker](classmodel_1_1_dislocation_network#variable-crossslipmaker)**  |
| [DislocationNodeContraction](classmodel_1_1_dislocation_node_contraction)< [LoopNetworkType](classmodel_1_1_dislocation_network#typedef-loopnetworktype) > | **[nodeContractor](classmodel_1_1_dislocation_network#variable-nodecontractor)**  |
| [DDtimeStepper](structmodel_1_1_d_dtime_stepper)< [DislocationNetwork](classmodel_1_1_dislocation_network)< dim > > | **[timeStepper](classmodel_1_1_dislocation_network#variable-timestepper)**  |
| std::shared_ptr< [StochasticForceGenerator](structmodel_1_1_stochastic_force_generator) > | **[stochasticForceGenerator](classmodel_1_1_dislocation_network#variable-stochasticforcegenerator)**  |
| int | **[ddSolverType](classmodel_1_1_dislocation_network#variable-ddsolvertype)**  |
| int | **[bulkNucleationModel](classmodel_1_1_dislocation_network#variable-bulknucleationmodel)**  |
| int | **[surfaceNucleationModel](classmodel_1_1_dislocation_network#variable-surfacenucleationmodel)**  |
| bool | **[computeDDinteractions](classmodel_1_1_dislocation_network#variable-computeddinteractions)**  |
| bool | **[outputQuadraturePoints](classmodel_1_1_dislocation_network#variable-outputquadraturepoints)**  |
| bool | **[outputLinkingNumbers](classmodel_1_1_dislocation_network#variable-outputlinkingnumbers)**  |
| bool | **[outputLoopLength](classmodel_1_1_dislocation_network#variable-outputlooplength)**  |
| bool | **[outputSegmentPairDistances](classmodel_1_1_dislocation_network#variable-outputsegmentpairdistances)**  |
| const bool | **[outputPlasticDistortionPerSlipSystem](classmodel_1_1_dislocation_network#variable-outputplasticdistortionperslipsystem)**  |
| const bool | **[outputDislocationDensityPerSlipSystem](classmodel_1_1_dislocation_network#variable-outputdislocationdensityperslipsystem)**  |
| const bool | **[computeElasticEnergyPerLength](classmodel_1_1_dislocation_network#variable-computeelasticenergyperlength)**  |
| double | **[alphaLineTension](classmodel_1_1_dislocation_network#variable-alphalinetension)**  |
| std::set< const [LoopNodeType](classmodel_1_1_dislocation_network#typedef-loopnodetype) * > | **[danglingBoundaryLoopNodes](classmodel_1_1_dislocation_network#variable-danglingboundaryloopnodes)**  |
| const bool | **[use_velocityFilter](classmodel_1_1_dislocation_network#variable-use-velocityfilter)**  |
| const double | **[velocityReductionFactor](classmodel_1_1_dislocation_network#variable-velocityreductionfactor)**  |
| const Eigen::Matrix< double, Eigen::Dynamic, dim > | **[nodalVelocityConstraints](classmodel_1_1_dislocation_network#variable-nodalvelocityconstraints)**  |
| const std::set< int > | **[subcyclingBins](classmodel_1_1_dislocation_network#variable-subcyclingbins)**  |
| const int | **[verboseDislocationNode](classmodel_1_1_dislocation_network#variable-verbosedislocationnode)**  |

## Additional inherited members

**Public Types inherited from [model::MicrostructureBase< dim >](structmodel_1_1_microstructure_base)**

|                | Name           |
| -------------- | -------------- |
| typedef [FiniteElement](classmodel_1_1_finite_element)< [ElementType](structmodel_1_1_microstructure_base#typedef-elementtype) > | **[FiniteElementType](structmodel_1_1_microstructure_base#typedef-finiteelementtype)**  |

**Public Functions inherited from [model::MicrostructureBase< dim >](structmodel_1_1_microstructure_base)**

|                | Name           |
| -------------- | -------------- |
| | **[MicrostructureBase](structmodel_1_1_microstructure_base#function-microstructurebase)**(const [std::string](triangle_8cpp#variable-string) & tag_in, [MicrostructureContainer](structmodel_1_1_microstructure_container)< dim > & m_in) |
| virtual | **[~MicrostructureBase](structmodel_1_1_microstructure_base#function-~microstructurebase)**() =default |
| double | **[timeSinceLastUpdate](structmodel_1_1_microstructure_base#function-timesincelastupdate)**() const |
| std::set< const [Grain](classmodel_1_1_grain)< dim > * > | **[pointGrains](structmodel_1_1_microstructure_base#function-pointgrains)**(const [VectorDim](structmodel_1_1_microstructure_base#typedef-vectordim) & x, const [NodeType](structmodel_1_1_microstructure_base#typedef-nodetype) *const node, const [ElementType](structmodel_1_1_microstructure_base#typedef-elementtype) *const ele, const [SimplexDim](structmodel_1_1_microstructure_base#typedef-simplexdim) *const guess) const |

**Public Attributes inherited from [model::MicrostructureBase< dim >](structmodel_1_1_microstructure_base)**

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[mSize](structmodel_1_1_microstructure_base#variable-msize)**  |
| constexpr int | **[iSize](structmodel_1_1_microstructure_base#variable-isize)**  |
| const [std::string](triangle_8cpp#variable-string) | **[tag](structmodel_1_1_microstructure_base#variable-tag)**  |
| [MicrostructureContainerType](structmodel_1_1_microstructure_base#typedef-microstructurecontainertype) & | **[microstructures](structmodel_1_1_microstructure_base#variable-microstructures)**  |
| double | **[lastUpdateTime](structmodel_1_1_microstructure_base#variable-lastupdatetime)**  |

**Public Types inherited from [model::LoopNetwork< DislocationNetwork< dim > >](classmodel_1_1_loop_network)**

|                | Name           |
| -------------- | -------------- |
| typedef [WeakPtrFactory](structmodel_1_1_weak_ptr_factory)< Derived, [LoopType](classmodel_1_1_loop_network#typedef-looptype) > | **[LoopContainerType](classmodel_1_1_loop_network#typedef-loopcontainertype)**  |
| typedef std::map< typename LoopLinkType::KeyType, [LoopLinkType](classmodel_1_1_loop_network#typedef-looplinktype) > | **[LoopLinkContainerType](classmodel_1_1_loop_network#typedef-looplinkcontainertype)**  |
| typedef [WeakPtrFactory](structmodel_1_1_weak_ptr_factory)< Derived, [LoopNodeType](classmodel_1_1_loop_network#typedef-loopnodetype) > | **[LoopNodeContainerType](classmodel_1_1_loop_network#typedef-loopnodecontainertype)**  |
| typedef [WeakPtrFactory](structmodel_1_1_weak_ptr_factory)< Derived, [NetworkNodeType](classmodel_1_1_loop_network#typedef-networknodetype) > | **[NetworkNodeContainerType](classmodel_1_1_loop_network#typedef-networknodecontainertype)**  |
| typedef [WeakPtrFactory](structmodel_1_1_weak_ptr_factory)< Derived, [NetworkLinkType](classmodel_1_1_loop_network#typedef-networklinktype) > | **[NetworkLinkContainerType](classmodel_1_1_loop_network#typedef-networklinkcontainertype)**  |
| typedef [LoopNodeContainerType::SharedPtrType](structmodel_1_1_weak_ptr_factory#typedef-sharedptrtype) | **[SharedLoopNodePtrType](classmodel_1_1_loop_network#typedef-sharedloopnodeptrtype)**  |
| typedef [NetworkNodeContainerType::SharedPtrType](structmodel_1_1_weak_ptr_factory#typedef-sharedptrtype) | **[SharedNetworkNodePtrType](classmodel_1_1_loop_network#typedef-sharednetworknodeptrtype)**  |

**Public Functions inherited from [model::LoopNetwork< DislocationNetwork< dim > >](classmodel_1_1_loop_network)**

|                | Name           |
| -------------- | -------------- |
| const [LoopContainerType](classmodel_1_1_loop_network#typedef-loopcontainertype) & | **[loops](classmodel_1_1_loop_network#function-loops)**() const |
| [LoopContainerType](classmodel_1_1_loop_network#typedef-loopcontainertype) & | **[loops](classmodel_1_1_loop_network#function-loops)**() |
| const [LoopNodeContainerType](classmodel_1_1_loop_network#typedef-loopnodecontainertype) & | **[loopNodes](classmodel_1_1_loop_network#function-loopnodes)**() const |
| [LoopNodeContainerType](classmodel_1_1_loop_network#typedef-loopnodecontainertype) & | **[loopNodes](classmodel_1_1_loop_network#function-loopnodes)**() |
| const [NetworkNodeContainerType](classmodel_1_1_loop_network#typedef-networknodecontainertype) & | **[networkNodes](classmodel_1_1_loop_network#function-networknodes)**() const |
| [NetworkNodeContainerType](classmodel_1_1_loop_network#typedef-networknodecontainertype) & | **[networkNodes](classmodel_1_1_loop_network#function-networknodes)**() |
| [LoopLinkContainerType](classmodel_1_1_loop_network#typedef-looplinkcontainertype) & | **[loopLinks](classmodel_1_1_loop_network#function-looplinks)**() |
| const [LoopLinkContainerType](classmodel_1_1_loop_network#typedef-looplinkcontainertype) & | **[loopLinks](classmodel_1_1_loop_network#function-looplinks)**() const |
| [NetworkLinkContainerType](classmodel_1_1_loop_network#typedef-networklinkcontainertype) & | **[networkLinks](classmodel_1_1_loop_network#function-networklinks)**() |
| const [NetworkLinkContainerType](classmodel_1_1_loop_network#typedef-networklinkcontainertype) & | **[networkLinks](classmodel_1_1_loop_network#function-networklinks)**() const |
| void | **[insertLoop](classmodel_1_1_loop_network#function-insertloop)**(const std::shared_ptr< [LoopType](classmodel_1_1_loop_network#typedef-looptype) > & loop, const [std::vector](infinite_displacement_8m#function-vector)< std::shared_ptr< [LoopNodeType](classmodel_1_1_loop_network#typedef-loopnodetype) >> nodes) |
| void | **[insertLoop](classmodel_1_1_loop_network#function-insertloop)**(const std::shared_ptr< [LoopType](classmodel_1_1_loop_network#typedef-looptype) > & loop, const std::deque< std::shared_ptr< [LoopNodeType](classmodel_1_1_loop_network#typedef-loopnodetype) >> nodes) |
| void | **[deleteLoop](classmodel_1_1_loop_network#function-deleteloop)**(const size_t & loopID) |
| [SharedNetworkNodePtrType](classmodel_1_1_loop_network#typedef-sharednetworknodeptrtype) | **[expandNetworkLink](classmodel_1_1_loop_network#function-expandnetworklink)**(const std::shared_ptr< [NetworkLinkType](classmodel_1_1_loop_network#typedef-networklinktype) > & Lij, const [SharedNetworkNodePtrType](classmodel_1_1_loop_network#typedef-sharednetworknodeptrtype) & networkNode) |
| [SharedLoopNodePtrType](classmodel_1_1_loop_network#typedef-sharedloopnodeptrtype) | **[expandLoopLink](classmodel_1_1_loop_network#function-expandlooplink)**(const [LoopLinkType](classmodel_1_1_loop_network#typedef-looplinktype) & Lij, const [SharedLoopNodePtrType](classmodel_1_1_loop_network#typedef-sharedloopnodeptrtype) & loopNode) |
| void | **[removeNetworkNode](classmodel_1_1_loop_network#function-removenetworknode)**(const size_t & nodeID) |
| void | **[removeNetworkNode](classmodel_1_1_loop_network#function-removenetworknode)**(const [SharedNetworkNodePtrType](classmodel_1_1_loop_network#typedef-sharednetworknodeptrtype) & node) |
| void | **[removeLoopNode](classmodel_1_1_loop_network#function-removeloopnode)**(const size_t & nodeID) |
| void | **[removeLoopNode](classmodel_1_1_loop_network#function-removeloopnode)**(const [SharedLoopNodePtrType](classmodel_1_1_loop_network#typedef-sharedloopnodeptrtype) & node) |
| bool | **[contractLoopNodes](classmodel_1_1_loop_network#function-contractloopnodes)**(const [LoopNodeType](classmodel_1_1_loop_network#typedef-loopnodetype) *const Ni, const [LoopNodeType](classmodel_1_1_loop_network#typedef-loopnodetype) *const Nj) |
| bool | **[contractLoopNodes](classmodel_1_1_loop_network#function-contractloopnodes)**(const [SharedLoopNodePtrType](classmodel_1_1_loop_network#typedef-sharedloopnodeptrtype) & Ni, const [SharedLoopNodePtrType](classmodel_1_1_loop_network#typedef-sharedloopnodeptrtype) & Nj) |
| bool | **[contractNetworkNodes](classmodel_1_1_loop_network#function-contractnetworknodes)**(const [SharedNetworkNodePtrType](classmodel_1_1_loop_network#typedef-sharednetworknodeptrtype) & Ni, const [SharedNetworkNodePtrType](classmodel_1_1_loop_network#typedef-sharednetworknodeptrtype) & Nj) |
| void | **[printLoops](classmodel_1_1_loop_network#function-printloops)**() const |
| void | **[printLoopNodes](classmodel_1_1_loop_network#function-printloopnodes)**() const |
| void | **[printNetworkNodes](classmodel_1_1_loop_network#function-printnetworknodes)**() const |

**Public Attributes inherited from [model::LoopNetwork< DislocationNetwork< dim > >](classmodel_1_1_loop_network)**

|                | Name           |
| -------------- | -------------- |
| int | **[verboseLevel](classmodel_1_1_loop_network#variable-verboselevel)**  |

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

**Public Types inherited from [model::WeakPtrFactory< Derived, TypeTraits< Derived >::LoopType >](structmodel_1_1_weak_ptr_factory)**

|                | Name           |
| -------------- | -------------- |
| typedef ValueType::KeyType | **[KeyType](structmodel_1_1_weak_ptr_factory#typedef-keytype)**  |
| typedef std::weak_ptr< ValueType > | **[WeakPtrType](structmodel_1_1_weak_ptr_factory#typedef-weakptrtype)**  |
| typedef std::shared_ptr< ValueType > | **[SharedPtrType](structmodel_1_1_weak_ptr_factory#typedef-sharedptrtype)**  |

**Public Functions inherited from [model::WeakPtrFactory< Derived, TypeTraits< Derived >::LoopType >](structmodel_1_1_weak_ptr_factory)**

|                | Name           |
| -------------- | -------------- |
| template <typename... Args\> <br>[SharedPtrType](structmodel_1_1_weak_ptr_factory#typedef-sharedptrtype) | **[create](structmodel_1_1_weak_ptr_factory#function-create)**(const Args &... args) |
| [SharedPtrType](structmodel_1_1_weak_ptr_factory#typedef-sharedptrtype) | **[get](structmodel_1_1_weak_ptr_factory#function-get)**(const [KeyType](structmodel_1_1_weak_ptr_factory#typedef-keytype) & key) const |
| const ValueType & | **[getRef](structmodel_1_1_weak_ptr_factory#function-getref)**(const [KeyType](structmodel_1_1_weak_ptr_factory#typedef-keytype) & key) const |
| template <typename... Args\> <br>[SharedPtrType](structmodel_1_1_weak_ptr_factory#typedef-sharedptrtype) | **[clone](structmodel_1_1_weak_ptr_factory#function-clone)**(const [KeyType](structmodel_1_1_weak_ptr_factory#typedef-keytype) & key, const Args &... args) |


## Detailed Description

```cpp
template <int dim>
class model::DislocationNetwork;
```

## Public Types Documentation

### typedef TraitsType

```cpp
typedef TypeTraits<DislocationNetwork<dim> > model::DislocationNetwork< dim >::TraitsType;
```


### typedef LoopNetworkType

```cpp
typedef TraitsType::LoopNetworkType model::DislocationNetwork< dim >::LoopNetworkType;
```


### typedef LoopType

```cpp
typedef TraitsType::LoopType model::DislocationNetwork< dim >::LoopType;
```


### typedef LoopNodeType

```cpp
typedef TraitsType::LoopNodeType model::DislocationNetwork< dim >::LoopNodeType;
```


### typedef LoopLinkType

```cpp
typedef TraitsType::LoopLinkType model::DislocationNetwork< dim >::LoopLinkType;
```


### typedef NetworkNodeType

```cpp
typedef TraitsType::NetworkNodeType model::DislocationNetwork< dim >::NetworkNodeType;
```


### typedef NetworkLinkType

```cpp
typedef TraitsType::NetworkLinkType model::DislocationNetwork< dim >::NetworkLinkType;
```


### typedef FlowType

```cpp
typedef TraitsType::FlowType model::DislocationNetwork< dim >::FlowType;
```


### typedef VectorDim

```cpp
typedef TraitsType::VectorDim model::DislocationNetwork< dim >::VectorDim;
```


### typedef VectorLowerDim

```cpp
typedef TraitsType::VectorLowerDim model::DislocationNetwork< dim >::VectorLowerDim;
```


### typedef MatrixDim

```cpp
typedef TraitsType::MatrixDim model::DislocationNetwork< dim >::MatrixDim;
```


### typedef MicrostructureContainerType

```cpp
typedef MicrostructureContainer<dim> model::DislocationNetwork< dim >::MicrostructureContainerType;
```


### typedef ElementType

```cpp
typedef MicrostructureBase<dim>::ElementType model::DislocationNetwork< dim >::ElementType;
```


### typedef NodeType

```cpp
typedef MicrostructureBase<dim>::NodeType model::DislocationNetwork< dim >::NodeType;
```


### typedef SimplexDim

```cpp
typedef MicrostructureBase<dim>::SimplexDim model::DislocationNetwork< dim >::SimplexDim;
```


### typedef VectorMSize

```cpp
typedef MicrostructureBase<dim>::VectorMSize model::DislocationNetwork< dim >::VectorMSize;
```


## Public Functions Documentation

### function moveNodes

```cpp
void moveNodes(
    const double & dt_in
)
```


Moves all nodes in the [DislocationNetwork](classmodel_1_1_dislocation_network) using the stored glide velocity and current dt


### function storeSingleGlideStepDiscreteEvents

```cpp
void storeSingleGlideStepDiscreteEvents(
    const long int & runID
)
```


### function executeSingleGlideStepDiscreteEvents

```cpp
void executeSingleGlideStepDiscreteEvents(
    const long int & runID
)
```


### function updateBoundaryNodes

```cpp
void updateBoundaryNodes()
```


Step 1. Before removing populate the junction information This populates the network node where the junctions are needed to be preserved To pupulate junction information we create a map with key=pair(sourceNetNode,sinkNetNode) and val = set(loopIDs passing through nodes)

Step 2. Remove nodes in danglingBoundaryLoopNodes

Step 3. Create a map of new boundary [NetworkNode](classmodel_1_1_network_node) to be inserted key = tuple<souceNetNode, sinkNetNode, set<all mesh faces that current link is crossing>, set<current mesh faces contining new boundary NetworkNode>, number of mesh intersection crossed by link beyond new boundary [NetworkNode](classmodel_1_1_network_node)> value= new boundary [NetworkNode](classmodel_1_1_network_node)


### function contract

```cpp
bool contract(
    std::shared_ptr< NetworkNodeType > nA,
    std::shared_ptr< NetworkNodeType > nB
)
```


### function DislocationNetwork

```cpp
DislocationNetwork(
    MicrostructureContainerType & mc
)
```


### function initializeConfiguration

```cpp
virtual void initializeConfiguration(
    const DDconfigIO< dim > & configIO,
    const std::ofstream & f_file,
    const std::ofstream & F_labels
) override
```


**Reimplements**: [model::MicrostructureBase::initializeConfiguration](structmodel_1_1_microstructure_base#function-initializeconfiguration)


### function solve

```cpp
virtual void solve() override
```


**Reimplements**: [model::MicrostructureBase::solve](structmodel_1_1_microstructure_base#function-solve)


-1 Compute the interaction StressField between dislocation particles


### function reSolve

```cpp
virtual void reSolve() override
```


**Reimplements**: [model::MicrostructureBase::reSolve](structmodel_1_1_microstructure_base#function-resolve)


-1 Compute the interaction StressField between dislocation particles


### function getDt

```cpp
virtual double getDt() const override
```


**Reimplements**: [model::MicrostructureBase::getDt](structmodel_1_1_microstructure_base#function-getdt)


### function output

```cpp
virtual void output(
    DDconfigIO< dim > & configIO,
    DDauxIO< dim > & auxIO,
    std::ofstream & f_file,
    std::ofstream & F_labels
) const override
```


**Reimplements**: [model::MicrostructureBase::output](structmodel_1_1_microstructure_base#function-output)


### function updateConfiguration

```cpp
virtual void updateConfiguration() override
```


**Reimplements**: [model::MicrostructureBase::updateConfiguration](structmodel_1_1_microstructure_base#function-updateconfiguration)


### function averagePlasticDistortion

```cpp
virtual MatrixDim averagePlasticDistortion() const override
```


**Reimplements**: [model::MicrostructureBase::averagePlasticDistortion](structmodel_1_1_microstructure_base#function-averageplasticdistortion)


### function averagePlasticDistortionRate

```cpp
virtual MatrixDim averagePlasticDistortionRate() const override
```


**Reimplements**: [model::MicrostructureBase::averagePlasticDistortionRate](structmodel_1_1_microstructure_base#function-averageplasticdistortionrate)


### function displacement

```cpp
VectorDim displacement(
    const VectorDim & x,
    const NodeType * const ,
    const ElementType * const ,
    const SimplexDim * const 
) const override
```


Pposition vector 

The stress field generated by the [DislocationNetwork](classmodel_1_1_dislocation_network) at P


Note:


### function stress

```cpp
MatrixDim stress(
    const VectorDim & x,
    const NodeType * const ,
    const ElementType *const ele,
    const SimplexDim *const guess
) const override
```


Pposition vector 

The stress field generated by the [DislocationNetwork](classmodel_1_1_dislocation_network) at P


Note:


### function averageStress

```cpp
virtual MatrixDim averageStress() const override
```


**Reimplements**: [model::MicrostructureBase::averageStress](structmodel_1_1_microstructure_base#function-averagestress)


Pposition vector 

The stress field generated by the [DislocationNetwork](classmodel_1_1_dislocation_network) at P


Note:


### function inelasticDisplacementRate

```cpp
VectorDim inelasticDisplacementRate(
    const VectorDim & ,
    const NodeType * const ,
    const ElementType * const ,
    const SimplexDim * const 
) const override
```


### function mobileConcentration

```cpp
VectorMSize mobileConcentration(
    const VectorDim & x,
    const NodeType * const node,
    const ElementType * const ele,
    const SimplexDim * const guess
) const override
```


### function setConfiguration

```cpp
void setConfiguration(
    const DDconfigIO< dim > & evl
)
```


### function addConfiguration

```cpp
void addConfiguration(
    const DDconfigIO< dim > & evl
)
```


### function averagePlasticStrain

```cpp
MatrixDim averagePlasticStrain() const
```


the plastic strain rate tensor generated during the last time step.


### function slipSystemAveragePlasticDistortion

```cpp
std::map< std::pair< int, int >, double > slipSystemAveragePlasticDistortion() const
```


### function averagePlasticStrainRate

```cpp
MatrixDim averagePlasticStrainRate() const
```


the plastic strain rate tensor generated during the last time step.


### function updateGeometry

```cpp
void updateGeometry()
```


### function networkLength

```cpp
std::tuple< double, double, double, double > networkLength() const
```


the total line length of the [DislocationNetwork](classmodel_1_1_dislocation_network). The return value is a tuple, where the first value is the length of bulk glissile dislocations, the second value is the length of bulk sessile dislocations, and the third value is the length accumulated on the mesh boundary.


### function networkLengthPerSlipSystem

```cpp
std::vector< std::tuple< double, double, double, double > > networkLengthPerSlipSystem() const
```


### function isClimbStep

```cpp
bool isClimbStep() const
```


### function inclusions

```cpp
const std::shared_ptr< InclusionMicrostructure< dim > > & inclusions() const
```


## Public Attributes Documentation

### variable NdofXnode

```cpp
static constexpr static int NdofXnode =NetworkNodeType::NdofXnode;
```


### variable verboseDislocationNetwork

```cpp
static int verboseDislocationNetwork =0;
```


### variable glideStepsSinceLastClimb

```cpp
size_t glideStepsSinceLastClimb;
```


### variable glideSolver

```cpp
std::shared_ptr< DislocationGlideSolverBase< DislocationNetwork< dim > > > glideSolver;
```


### variable climbSolver

```cpp
std::shared_ptr< DislocationClimbSolverBase< DislocationNetwork< dim > > > climbSolver;
```


### variable ddBase

```cpp
DislocationDynamicsBase< dim > & ddBase;
```


### variable networkRemesher

```cpp
DislocationNetworkRemesh< LoopNetworkType > networkRemesher;
```


### variable junctionsMaker

```cpp
DislocationJunctionFormation< DislocationNetwork< dim > > junctionsMaker;
```


### variable crossSlipModel

```cpp
const std::shared_ptr< BaseCrossSlipModel< DislocationNetwork< dim > > > crossSlipModel;
```


### variable crossSlipMaker

```cpp
DislocationCrossSlip< DislocationNetwork< dim > > crossSlipMaker;
```


### variable nodeContractor

```cpp
DislocationNodeContraction< LoopNetworkType > nodeContractor;
```


### variable timeStepper

```cpp
DDtimeStepper< DislocationNetwork< dim > > timeStepper;
```


### variable stochasticForceGenerator

```cpp
std::shared_ptr< StochasticForceGenerator > stochasticForceGenerator;
```


### variable ddSolverType

```cpp
int ddSolverType;
```


### variable bulkNucleationModel

```cpp
int bulkNucleationModel;
```


### variable surfaceNucleationModel

```cpp
int surfaceNucleationModel;
```


### variable computeDDinteractions

```cpp
bool computeDDinteractions;
```


### variable outputQuadraturePoints

```cpp
bool outputQuadraturePoints;
```


### variable outputLinkingNumbers

```cpp
bool outputLinkingNumbers;
```


### variable outputLoopLength

```cpp
bool outputLoopLength;
```


### variable outputSegmentPairDistances

```cpp
bool outputSegmentPairDistances;
```


### variable outputPlasticDistortionPerSlipSystem

```cpp
const bool outputPlasticDistortionPerSlipSystem;
```


### variable outputDislocationDensityPerSlipSystem

```cpp
const bool outputDislocationDensityPerSlipSystem;
```


### variable computeElasticEnergyPerLength

```cpp
const bool computeElasticEnergyPerLength;
```


### variable alphaLineTension

```cpp
double alphaLineTension;
```


### variable danglingBoundaryLoopNodes

```cpp
std::set< const LoopNodeType * > danglingBoundaryLoopNodes;
```


### variable use_velocityFilter

```cpp
const bool use_velocityFilter;
```


### variable velocityReductionFactor

```cpp
const double velocityReductionFactor;
```


### variable nodalVelocityConstraints

```cpp
const Eigen::Matrix< double, Eigen::Dynamic, dim > nodalVelocityConstraints;
```


### variable subcyclingBins

```cpp
const std::set< int > subcyclingBins;
```


### variable verboseDislocationNode

```cpp
const int verboseDislocationNode;
```


-------------------------------

Updated on 2026-07-29 at 15:48:48 +0000
