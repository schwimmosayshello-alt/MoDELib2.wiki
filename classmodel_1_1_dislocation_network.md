---
title: model::DislocationNetwork

---

# model::DislocationNetwork



 [More...](#detailed-description)


`#include <DislocationNetwork.h>`

Inherits from [model::MicrostructureBase< dim >](Classes/structmodel_1_1_microstructure_base.md), [model::LoopNetwork< DislocationNetwork< dim > >](Classes/classmodel_1_1_loop_network.md), [model::CRTP< Derived >](Classes/classmodel_1_1_c_r_t_p.md), [model::WeakPtrFactory< Derived, TypeTraits< Derived >::LoopType >](Classes/structmodel_1_1_weak_ptr_factory.md), std::map< TypeTraits< Derived >::LoopLinkType::KeyType, TypeTraits< Derived >::LoopLinkType >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< [DislocationNetwork](Classes/classmodel_1_1_dislocation_network.md)< dim > > | **[TraitsType](Classes/classmodel_1_1_dislocation_network.md#typedef-traitstype)**  |
| typedef [TraitsType::LoopNetworkType](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-loopnetworktype) | **[LoopNetworkType](Classes/classmodel_1_1_dislocation_network.md#typedef-loopnetworktype)**  |
| typedef [TraitsType::LoopType](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-looptype) | **[LoopType](Classes/classmodel_1_1_dislocation_network.md#typedef-looptype)**  |
| typedef [TraitsType::LoopNodeType](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-loopnodetype) | **[LoopNodeType](Classes/classmodel_1_1_dislocation_network.md#typedef-loopnodetype)**  |
| typedef [TraitsType::LoopLinkType](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-looplinktype) | **[LoopLinkType](Classes/classmodel_1_1_dislocation_network.md#typedef-looplinktype)**  |
| typedef TraitsType::NetworkNodeType | **[NetworkNodeType](Classes/classmodel_1_1_dislocation_network.md#typedef-networknodetype)**  |
| typedef [TraitsType::NetworkLinkType](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-networklinktype) | **[NetworkLinkType](Classes/classmodel_1_1_dislocation_network.md#typedef-networklinktype)**  |
| typedef [TraitsType::FlowType](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-flowtype) | **[FlowType](Classes/classmodel_1_1_dislocation_network.md#typedef-flowtype)**  |
| typedef TraitsType::VectorDim | **[VectorDim](Classes/classmodel_1_1_dislocation_network.md#typedef-vectordim)**  |
| typedef [TraitsType::VectorLowerDim](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-vectorlowerdim) | **[VectorLowerDim](Classes/classmodel_1_1_dislocation_network.md#typedef-vectorlowerdim)**  |
| typedef [TraitsType::MatrixDim](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-matrixdim) | **[MatrixDim](Classes/classmodel_1_1_dislocation_network.md#typedef-matrixdim)**  |
| typedef [MicrostructureContainer](Classes/structmodel_1_1_microstructure_container.md)< dim > | **[MicrostructureContainerType](Classes/classmodel_1_1_dislocation_network.md#typedef-microstructurecontainertype)**  |
| typedef [MicrostructureBase](Classes/structmodel_1_1_microstructure_base.md)< dim >::[ElementType](Classes/classmodel_1_1_dislocation_network.md#typedef-elementtype) | **[ElementType](Classes/classmodel_1_1_dislocation_network.md#typedef-elementtype)**  |
| typedef [MicrostructureBase](Classes/structmodel_1_1_microstructure_base.md)< dim >::[NodeType](Classes/classmodel_1_1_dislocation_network.md#typedef-nodetype) | **[NodeType](Classes/classmodel_1_1_dislocation_network.md#typedef-nodetype)**  |
| typedef [MicrostructureBase](Classes/structmodel_1_1_microstructure_base.md)< dim >::[SimplexDim](Classes/classmodel_1_1_dislocation_network.md#typedef-simplexdim) | **[SimplexDim](Classes/classmodel_1_1_dislocation_network.md#typedef-simplexdim)**  |
| typedef [MicrostructureBase](Classes/structmodel_1_1_microstructure_base.md)< dim >::[VectorMSize](Classes/classmodel_1_1_dislocation_network.md#typedef-vectormsize) | **[VectorMSize](Classes/classmodel_1_1_dislocation_network.md#typedef-vectormsize)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[moveNodes](Classes/classmodel_1_1_dislocation_network.md#function-movenodes)**(const double & dt_in) |
| void | **[storeSingleGlideStepDiscreteEvents](Classes/classmodel_1_1_dislocation_network.md#function-storesingleglidestepdiscreteevents)**(const long int & runID) |
| void | **[executeSingleGlideStepDiscreteEvents](Classes/classmodel_1_1_dislocation_network.md#function-executesingleglidestepdiscreteevents)**(const long int & runID) |
| void | **[updateBoundaryNodes](Classes/classmodel_1_1_dislocation_network.md#function-updateboundarynodes)**() |
| bool | **[contract](Classes/classmodel_1_1_dislocation_network.md#function-contract)**(std::shared_ptr< [NetworkNodeType](Classes/classmodel_1_1_dislocation_network.md#typedef-networknodetype) > nA, std::shared_ptr< [NetworkNodeType](Classes/classmodel_1_1_dislocation_network.md#typedef-networknodetype) > nB) |
| | **[DislocationNetwork](Classes/classmodel_1_1_dislocation_network.md#function-dislocationnetwork)**([MicrostructureContainerType](Classes/classmodel_1_1_dislocation_network.md#typedef-microstructurecontainertype) & mc) |
| virtual void | **[initializeConfiguration](Classes/classmodel_1_1_dislocation_network.md#function-initializeconfiguration)**(const [DDconfigIO](Classes/classmodel_1_1_d_dconfig_i_o.md)< dim > & configIO, const std::ofstream & f_file, const std::ofstream & F_labels) override |
| virtual void | **[solve](Classes/classmodel_1_1_dislocation_network.md#function-solve)**() override |
| virtual void | **[reSolve](Classes/classmodel_1_1_dislocation_network.md#function-resolve)**() override |
| virtual double | **[getDt](Classes/classmodel_1_1_dislocation_network.md#function-getdt)**() const override |
| virtual void | **[output](Classes/classmodel_1_1_dislocation_network.md#function-output)**([DDconfigIO](Classes/classmodel_1_1_d_dconfig_i_o.md)< dim > & configIO, [DDauxIO](Classes/structmodel_1_1_d_daux_i_o.md)< dim > & auxIO, std::ofstream & f_file, std::ofstream & F_labels) const override |
| virtual void | **[updateConfiguration](Classes/classmodel_1_1_dislocation_network.md#function-updateconfiguration)**() override |
| virtual [MatrixDim](Classes/classmodel_1_1_dislocation_network.md#typedef-matrixdim) | **[averagePlasticDistortion](Classes/classmodel_1_1_dislocation_network.md#function-averageplasticdistortion)**() const override |
| virtual [MatrixDim](Classes/classmodel_1_1_dislocation_network.md#typedef-matrixdim) | **[averagePlasticDistortionRate](Classes/classmodel_1_1_dislocation_network.md#function-averageplasticdistortionrate)**() const override |
| [VectorDim](Classes/classmodel_1_1_dislocation_network.md#typedef-vectordim) | **[displacement](Classes/classmodel_1_1_dislocation_network.md#function-displacement)**(const [VectorDim](Classes/classmodel_1_1_dislocation_network.md#typedef-vectordim) & x, const [NodeType](Classes/classmodel_1_1_dislocation_network.md#typedef-nodetype) * const , const [ElementType](Classes/classmodel_1_1_dislocation_network.md#typedef-elementtype) * const , const [SimplexDim](Classes/classmodel_1_1_dislocation_network.md#typedef-simplexdim) * const ) const override |
| [MatrixDim](Classes/classmodel_1_1_dislocation_network.md#typedef-matrixdim) | **[stress](Classes/classmodel_1_1_dislocation_network.md#function-stress)**(const [VectorDim](Classes/classmodel_1_1_dislocation_network.md#typedef-vectordim) & x, const [NodeType](Classes/classmodel_1_1_dislocation_network.md#typedef-nodetype) * const , const [ElementType](Classes/classmodel_1_1_dislocation_network.md#typedef-elementtype) *const ele, const [SimplexDim](Classes/classmodel_1_1_dislocation_network.md#typedef-simplexdim) *const guess) const override |
| virtual [MatrixDim](Classes/classmodel_1_1_dislocation_network.md#typedef-matrixdim) | **[averageStress](Classes/classmodel_1_1_dislocation_network.md#function-averagestress)**() const override |
| [VectorDim](Classes/classmodel_1_1_dislocation_network.md#typedef-vectordim) | **[inelasticDisplacementRate](Classes/classmodel_1_1_dislocation_network.md#function-inelasticdisplacementrate)**(const [VectorDim](Classes/classmodel_1_1_dislocation_network.md#typedef-vectordim) & , const [NodeType](Classes/classmodel_1_1_dislocation_network.md#typedef-nodetype) * const , const [ElementType](Classes/classmodel_1_1_dislocation_network.md#typedef-elementtype) * const , const [SimplexDim](Classes/classmodel_1_1_dislocation_network.md#typedef-simplexdim) * const ) const override |
| [VectorMSize](Classes/classmodel_1_1_dislocation_network.md#typedef-vectormsize) | **[mobileConcentration](Classes/classmodel_1_1_dislocation_network.md#function-mobileconcentration)**(const [VectorDim](Classes/classmodel_1_1_dislocation_network.md#typedef-vectordim) & x, const [NodeType](Classes/classmodel_1_1_dislocation_network.md#typedef-nodetype) * const node, const [ElementType](Classes/classmodel_1_1_dislocation_network.md#typedef-elementtype) * const ele, const [SimplexDim](Classes/classmodel_1_1_dislocation_network.md#typedef-simplexdim) * const guess) const override |
| void | **[setConfiguration](Classes/classmodel_1_1_dislocation_network.md#function-setconfiguration)**(const [DDconfigIO](Classes/classmodel_1_1_d_dconfig_i_o.md)< dim > & evl) |
| void | **[addConfiguration](Classes/classmodel_1_1_dislocation_network.md#function-addconfiguration)**(const [DDconfigIO](Classes/classmodel_1_1_d_dconfig_i_o.md)< dim > & evl) |
| [MatrixDim](Classes/classmodel_1_1_dislocation_network.md#typedef-matrixdim) | **[averagePlasticStrain](Classes/classmodel_1_1_dislocation_network.md#function-averageplasticstrain)**() const |
| std::map< std::pair< int, int >, double > | **[slipSystemAveragePlasticDistortion](Classes/classmodel_1_1_dislocation_network.md#function-slipsystemaverageplasticdistortion)**() const |
| [MatrixDim](Classes/classmodel_1_1_dislocation_network.md#typedef-matrixdim) | **[averagePlasticStrainRate](Classes/classmodel_1_1_dislocation_network.md#function-averageplasticstrainrate)**() const |
| void | **[updateGeometry](Classes/classmodel_1_1_dislocation_network.md#function-updategeometry)**() |
| std::tuple< double, double, double, double > | **[networkLength](Classes/classmodel_1_1_dislocation_network.md#function-networklength)**() const |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< std::tuple< double, double, double, double > > | **[networkLengthPerSlipSystem](Classes/classmodel_1_1_dislocation_network.md#function-networklengthperslipsystem)**() const |
| bool | **[isClimbStep](Classes/classmodel_1_1_dislocation_network.md#function-isclimbstep)**() const |
| const std::shared_ptr< [InclusionMicrostructure](Classes/structmodel_1_1_inclusion_microstructure.md)< dim > > & | **[inclusions](Classes/classmodel_1_1_dislocation_network.md#function-inclusions)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[NdofXnode](Classes/classmodel_1_1_dislocation_network.md#variable-ndofxnode)**  |
| int | **[verboseDislocationNetwork](Classes/classmodel_1_1_dislocation_network.md#variable-verbosedislocationnetwork)**  |
| size_t | **[glideStepsSinceLastClimb](Classes/classmodel_1_1_dislocation_network.md#variable-glidestepssincelastclimb)**  |
| std::shared_ptr< [DislocationGlideSolverBase](Classes/structmodel_1_1_dislocation_glide_solver_base.md)< [DislocationNetwork](Classes/classmodel_1_1_dislocation_network.md)< dim > > > | **[glideSolver](Classes/classmodel_1_1_dislocation_network.md#variable-glidesolver)**  |
| std::shared_ptr< [DislocationClimbSolverBase](Classes/structmodel_1_1_dislocation_climb_solver_base.md)< [DislocationNetwork](Classes/classmodel_1_1_dislocation_network.md)< dim > > > | **[climbSolver](Classes/classmodel_1_1_dislocation_network.md#variable-climbsolver)**  |
| [DislocationDynamicsBase](Classes/structmodel_1_1_dislocation_dynamics_base.md)< dim > & | **[ddBase](Classes/classmodel_1_1_dislocation_network.md#variable-ddbase)**  |
| [DislocationNetworkRemesh](Classes/classmodel_1_1_dislocation_network_remesh.md)< [LoopNetworkType](Classes/classmodel_1_1_dislocation_network.md#typedef-loopnetworktype) > | **[networkRemesher](Classes/classmodel_1_1_dislocation_network.md#variable-networkremesher)**  |
| [DislocationJunctionFormation](Classes/classmodel_1_1_dislocation_junction_formation.md)< [DislocationNetwork](Classes/classmodel_1_1_dislocation_network.md)< dim > > | **[junctionsMaker](Classes/classmodel_1_1_dislocation_network.md#variable-junctionsmaker)**  |
| const std::shared_ptr< [BaseCrossSlipModel](Classes/structmodel_1_1_base_cross_slip_model.md)< [DislocationNetwork](Classes/classmodel_1_1_dislocation_network.md)< dim > > > | **[crossSlipModel](Classes/classmodel_1_1_dislocation_network.md#variable-crossslipmodel)**  |
| [DislocationCrossSlip](Classes/classmodel_1_1_dislocation_cross_slip.md)< [DislocationNetwork](Classes/classmodel_1_1_dislocation_network.md)< dim > > | **[crossSlipMaker](Classes/classmodel_1_1_dislocation_network.md#variable-crossslipmaker)**  |
| [DislocationNodeContraction](Classes/classmodel_1_1_dislocation_node_contraction.md)< [LoopNetworkType](Classes/classmodel_1_1_dislocation_network.md#typedef-loopnetworktype) > | **[nodeContractor](Classes/classmodel_1_1_dislocation_network.md#variable-nodecontractor)**  |
| [DDtimeStepper](Classes/structmodel_1_1_d_dtime_stepper.md)< [DislocationNetwork](Classes/classmodel_1_1_dislocation_network.md)< dim > > | **[timeStepper](Classes/classmodel_1_1_dislocation_network.md#variable-timestepper)**  |
| std::shared_ptr< [StochasticForceGenerator](Classes/structmodel_1_1_stochastic_force_generator.md) > | **[stochasticForceGenerator](Classes/classmodel_1_1_dislocation_network.md#variable-stochasticforcegenerator)**  |
| int | **[ddSolverType](Classes/classmodel_1_1_dislocation_network.md#variable-ddsolvertype)**  |
| int | **[bulkNucleationModel](Classes/classmodel_1_1_dislocation_network.md#variable-bulknucleationmodel)**  |
| int | **[surfaceNucleationModel](Classes/classmodel_1_1_dislocation_network.md#variable-surfacenucleationmodel)**  |
| bool | **[computeDDinteractions](Classes/classmodel_1_1_dislocation_network.md#variable-computeddinteractions)**  |
| bool | **[outputQuadraturePoints](Classes/classmodel_1_1_dislocation_network.md#variable-outputquadraturepoints)**  |
| bool | **[outputLinkingNumbers](Classes/classmodel_1_1_dislocation_network.md#variable-outputlinkingnumbers)**  |
| bool | **[outputLoopLength](Classes/classmodel_1_1_dislocation_network.md#variable-outputlooplength)**  |
| bool | **[outputSegmentPairDistances](Classes/classmodel_1_1_dislocation_network.md#variable-outputsegmentpairdistances)**  |
| const bool | **[outputPlasticDistortionPerSlipSystem](Classes/classmodel_1_1_dislocation_network.md#variable-outputplasticdistortionperslipsystem)**  |
| const bool | **[outputDislocationDensityPerSlipSystem](Classes/classmodel_1_1_dislocation_network.md#variable-outputdislocationdensityperslipsystem)**  |
| const bool | **[computeElasticEnergyPerLength](Classes/classmodel_1_1_dislocation_network.md#variable-computeelasticenergyperlength)**  |
| double | **[alphaLineTension](Classes/classmodel_1_1_dislocation_network.md#variable-alphalinetension)**  |
| std::set< const [LoopNodeType](Classes/classmodel_1_1_dislocation_network.md#typedef-loopnodetype) * > | **[danglingBoundaryLoopNodes](Classes/classmodel_1_1_dislocation_network.md#variable-danglingboundaryloopnodes)**  |
| const bool | **[use_velocityFilter](Classes/classmodel_1_1_dislocation_network.md#variable-use-velocityfilter)**  |
| const double | **[velocityReductionFactor](Classes/classmodel_1_1_dislocation_network.md#variable-velocityreductionfactor)**  |
| const Eigen::Matrix< double, Eigen::Dynamic, dim > | **[nodalVelocityConstraints](Classes/classmodel_1_1_dislocation_network.md#variable-nodalvelocityconstraints)**  |
| const std::set< int > | **[subcyclingBins](Classes/classmodel_1_1_dislocation_network.md#variable-subcyclingbins)**  |
| const int | **[verboseDislocationNode](Classes/classmodel_1_1_dislocation_network.md#variable-verbosedislocationnode)**  |

## Additional inherited members

**Public Types inherited from [model::MicrostructureBase< dim >](Classes/structmodel_1_1_microstructure_base.md)**

|                | Name           |
| -------------- | -------------- |
| typedef [FiniteElement](Classes/classmodel_1_1_finite_element.md)< [ElementType](Classes/structmodel_1_1_microstructure_base.md#typedef-elementtype) > | **[FiniteElementType](Classes/structmodel_1_1_microstructure_base.md#typedef-finiteelementtype)**  |

**Public Functions inherited from [model::MicrostructureBase< dim >](Classes/structmodel_1_1_microstructure_base.md)**

|                | Name           |
| -------------- | -------------- |
| | **[MicrostructureBase](Classes/structmodel_1_1_microstructure_base.md#function-microstructurebase)**(const [std::string](Files/triangle_8cpp.md#variable-string) & tag_in, [MicrostructureContainer](Classes/structmodel_1_1_microstructure_container.md)< dim > & m_in) |
| virtual | **[~MicrostructureBase](Classes/structmodel_1_1_microstructure_base.md#function-~microstructurebase)**() =default |
| double | **[timeSinceLastUpdate](Classes/structmodel_1_1_microstructure_base.md#function-timesincelastupdate)**() const |
| std::set< const [Grain](Classes/classmodel_1_1_grain.md)< dim > * > | **[pointGrains](Classes/structmodel_1_1_microstructure_base.md#function-pointgrains)**(const [VectorDim](Classes/structmodel_1_1_microstructure_base.md#typedef-vectordim) & x, const [NodeType](Classes/structmodel_1_1_microstructure_base.md#typedef-nodetype) *const node, const [ElementType](Classes/structmodel_1_1_microstructure_base.md#typedef-elementtype) *const ele, const [SimplexDim](Classes/structmodel_1_1_microstructure_base.md#typedef-simplexdim) *const guess) const |

**Public Attributes inherited from [model::MicrostructureBase< dim >](Classes/structmodel_1_1_microstructure_base.md)**

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[mSize](Classes/structmodel_1_1_microstructure_base.md#variable-msize)**  |
| constexpr int | **[iSize](Classes/structmodel_1_1_microstructure_base.md#variable-isize)**  |
| const [std::string](Files/triangle_8cpp.md#variable-string) | **[tag](Classes/structmodel_1_1_microstructure_base.md#variable-tag)**  |
| [MicrostructureContainerType](Classes/structmodel_1_1_microstructure_base.md#typedef-microstructurecontainertype) & | **[microstructures](Classes/structmodel_1_1_microstructure_base.md#variable-microstructures)**  |
| double | **[lastUpdateTime](Classes/structmodel_1_1_microstructure_base.md#variable-lastupdatetime)**  |

**Public Types inherited from [model::LoopNetwork< DislocationNetwork< dim > >](Classes/classmodel_1_1_loop_network.md)**

|                | Name           |
| -------------- | -------------- |
| typedef [WeakPtrFactory](Classes/structmodel_1_1_weak_ptr_factory.md)< Derived, [LoopType](Classes/classmodel_1_1_loop_network.md#typedef-looptype) > | **[LoopContainerType](Classes/classmodel_1_1_loop_network.md#typedef-loopcontainertype)**  |
| typedef std::map< typename LoopLinkType::KeyType, [LoopLinkType](Classes/classmodel_1_1_loop_network.md#typedef-looplinktype) > | **[LoopLinkContainerType](Classes/classmodel_1_1_loop_network.md#typedef-looplinkcontainertype)**  |
| typedef [WeakPtrFactory](Classes/structmodel_1_1_weak_ptr_factory.md)< Derived, [LoopNodeType](Classes/classmodel_1_1_loop_network.md#typedef-loopnodetype) > | **[LoopNodeContainerType](Classes/classmodel_1_1_loop_network.md#typedef-loopnodecontainertype)**  |
| typedef [WeakPtrFactory](Classes/structmodel_1_1_weak_ptr_factory.md)< Derived, [NetworkNodeType](Classes/classmodel_1_1_loop_network.md#typedef-networknodetype) > | **[NetworkNodeContainerType](Classes/classmodel_1_1_loop_network.md#typedef-networknodecontainertype)**  |
| typedef [WeakPtrFactory](Classes/structmodel_1_1_weak_ptr_factory.md)< Derived, [NetworkLinkType](Classes/classmodel_1_1_loop_network.md#typedef-networklinktype) > | **[NetworkLinkContainerType](Classes/classmodel_1_1_loop_network.md#typedef-networklinkcontainertype)**  |
| typedef [LoopNodeContainerType::SharedPtrType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-sharedptrtype) | **[SharedLoopNodePtrType](Classes/classmodel_1_1_loop_network.md#typedef-sharedloopnodeptrtype)**  |
| typedef [NetworkNodeContainerType::SharedPtrType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-sharedptrtype) | **[SharedNetworkNodePtrType](Classes/classmodel_1_1_loop_network.md#typedef-sharednetworknodeptrtype)**  |

**Public Functions inherited from [model::LoopNetwork< DislocationNetwork< dim > >](Classes/classmodel_1_1_loop_network.md)**

|                | Name           |
| -------------- | -------------- |
| const [LoopContainerType](Classes/classmodel_1_1_loop_network.md#typedef-loopcontainertype) & | **[loops](Classes/classmodel_1_1_loop_network.md#function-loops)**() const |
| [LoopContainerType](Classes/classmodel_1_1_loop_network.md#typedef-loopcontainertype) & | **[loops](Classes/classmodel_1_1_loop_network.md#function-loops)**() |
| const [LoopNodeContainerType](Classes/classmodel_1_1_loop_network.md#typedef-loopnodecontainertype) & | **[loopNodes](Classes/classmodel_1_1_loop_network.md#function-loopnodes)**() const |
| [LoopNodeContainerType](Classes/classmodel_1_1_loop_network.md#typedef-loopnodecontainertype) & | **[loopNodes](Classes/classmodel_1_1_loop_network.md#function-loopnodes)**() |
| const [NetworkNodeContainerType](Classes/classmodel_1_1_loop_network.md#typedef-networknodecontainertype) & | **[networkNodes](Classes/classmodel_1_1_loop_network.md#function-networknodes)**() const |
| [NetworkNodeContainerType](Classes/classmodel_1_1_loop_network.md#typedef-networknodecontainertype) & | **[networkNodes](Classes/classmodel_1_1_loop_network.md#function-networknodes)**() |
| [LoopLinkContainerType](Classes/classmodel_1_1_loop_network.md#typedef-looplinkcontainertype) & | **[loopLinks](Classes/classmodel_1_1_loop_network.md#function-looplinks)**() |
| const [LoopLinkContainerType](Classes/classmodel_1_1_loop_network.md#typedef-looplinkcontainertype) & | **[loopLinks](Classes/classmodel_1_1_loop_network.md#function-looplinks)**() const |
| [NetworkLinkContainerType](Classes/classmodel_1_1_loop_network.md#typedef-networklinkcontainertype) & | **[networkLinks](Classes/classmodel_1_1_loop_network.md#function-networklinks)**() |
| const [NetworkLinkContainerType](Classes/classmodel_1_1_loop_network.md#typedef-networklinkcontainertype) & | **[networkLinks](Classes/classmodel_1_1_loop_network.md#function-networklinks)**() const |
| void | **[insertLoop](Classes/classmodel_1_1_loop_network.md#function-insertloop)**(const std::shared_ptr< [LoopType](Classes/classmodel_1_1_loop_network.md#typedef-looptype) > & loop, const [std::vector](Files/infinite_displacement_8m.md#function-vector)< std::shared_ptr< [LoopNodeType](Classes/classmodel_1_1_loop_network.md#typedef-loopnodetype) >> nodes) |
| void | **[insertLoop](Classes/classmodel_1_1_loop_network.md#function-insertloop)**(const std::shared_ptr< [LoopType](Classes/classmodel_1_1_loop_network.md#typedef-looptype) > & loop, const std::deque< std::shared_ptr< [LoopNodeType](Classes/classmodel_1_1_loop_network.md#typedef-loopnodetype) >> nodes) |
| void | **[deleteLoop](Classes/classmodel_1_1_loop_network.md#function-deleteloop)**(const size_t & loopID) |
| [SharedNetworkNodePtrType](Classes/classmodel_1_1_loop_network.md#typedef-sharednetworknodeptrtype) | **[expandNetworkLink](Classes/classmodel_1_1_loop_network.md#function-expandnetworklink)**(const std::shared_ptr< [NetworkLinkType](Classes/classmodel_1_1_loop_network.md#typedef-networklinktype) > & Lij, const [SharedNetworkNodePtrType](Classes/classmodel_1_1_loop_network.md#typedef-sharednetworknodeptrtype) & networkNode) |
| [SharedLoopNodePtrType](Classes/classmodel_1_1_loop_network.md#typedef-sharedloopnodeptrtype) | **[expandLoopLink](Classes/classmodel_1_1_loop_network.md#function-expandlooplink)**(const [LoopLinkType](Classes/classmodel_1_1_loop_network.md#typedef-looplinktype) & Lij, const [SharedLoopNodePtrType](Classes/classmodel_1_1_loop_network.md#typedef-sharedloopnodeptrtype) & loopNode) |
| void | **[removeNetworkNode](Classes/classmodel_1_1_loop_network.md#function-removenetworknode)**(const size_t & nodeID) |
| void | **[removeNetworkNode](Classes/classmodel_1_1_loop_network.md#function-removenetworknode)**(const [SharedNetworkNodePtrType](Classes/classmodel_1_1_loop_network.md#typedef-sharednetworknodeptrtype) & node) |
| void | **[removeLoopNode](Classes/classmodel_1_1_loop_network.md#function-removeloopnode)**(const size_t & nodeID) |
| void | **[removeLoopNode](Classes/classmodel_1_1_loop_network.md#function-removeloopnode)**(const [SharedLoopNodePtrType](Classes/classmodel_1_1_loop_network.md#typedef-sharedloopnodeptrtype) & node) |
| bool | **[contractLoopNodes](Classes/classmodel_1_1_loop_network.md#function-contractloopnodes)**(const [LoopNodeType](Classes/classmodel_1_1_loop_network.md#typedef-loopnodetype) *const Ni, const [LoopNodeType](Classes/classmodel_1_1_loop_network.md#typedef-loopnodetype) *const Nj) |
| bool | **[contractLoopNodes](Classes/classmodel_1_1_loop_network.md#function-contractloopnodes)**(const [SharedLoopNodePtrType](Classes/classmodel_1_1_loop_network.md#typedef-sharedloopnodeptrtype) & Ni, const [SharedLoopNodePtrType](Classes/classmodel_1_1_loop_network.md#typedef-sharedloopnodeptrtype) & Nj) |
| bool | **[contractNetworkNodes](Classes/classmodel_1_1_loop_network.md#function-contractnetworknodes)**(const [SharedNetworkNodePtrType](Classes/classmodel_1_1_loop_network.md#typedef-sharednetworknodeptrtype) & Ni, const [SharedNetworkNodePtrType](Classes/classmodel_1_1_loop_network.md#typedef-sharednetworknodeptrtype) & Nj) |
| void | **[printLoops](Classes/classmodel_1_1_loop_network.md#function-printloops)**() const |
| void | **[printLoopNodes](Classes/classmodel_1_1_loop_network.md#function-printloopnodes)**() const |
| void | **[printNetworkNodes](Classes/classmodel_1_1_loop_network.md#function-printnetworknodes)**() const |

**Public Attributes inherited from [model::LoopNetwork< DislocationNetwork< dim > >](Classes/classmodel_1_1_loop_network.md)**

|                | Name           |
| -------------- | -------------- |
| int | **[verboseLevel](Classes/classmodel_1_1_loop_network.md#variable-verboselevel)**  |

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

**Public Types inherited from [model::WeakPtrFactory< Derived, TypeTraits< Derived >::LoopType >](Classes/structmodel_1_1_weak_ptr_factory.md)**

|                | Name           |
| -------------- | -------------- |
| typedef ValueType::KeyType | **[KeyType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-keytype)**  |
| typedef std::weak_ptr< ValueType > | **[WeakPtrType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-weakptrtype)**  |
| typedef std::shared_ptr< ValueType > | **[SharedPtrType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-sharedptrtype)**  |

**Public Functions inherited from [model::WeakPtrFactory< Derived, TypeTraits< Derived >::LoopType >](Classes/structmodel_1_1_weak_ptr_factory.md)**

|                | Name           |
| -------------- | -------------- |
| template <typename... Args\> <br>[SharedPtrType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-sharedptrtype) | **[create](Classes/structmodel_1_1_weak_ptr_factory.md#function-create)**(const Args &... args) |
| [SharedPtrType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-sharedptrtype) | **[get](Classes/structmodel_1_1_weak_ptr_factory.md#function-get)**(const [KeyType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-keytype) & key) const |
| const ValueType & | **[getRef](Classes/structmodel_1_1_weak_ptr_factory.md#function-getref)**(const [KeyType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-keytype) & key) const |
| template <typename... Args\> <br>[SharedPtrType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-sharedptrtype) | **[clone](Classes/structmodel_1_1_weak_ptr_factory.md#function-clone)**(const [KeyType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-keytype) & key, const Args &... args) |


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


Moves all nodes in the [DislocationNetwork](Classes/classmodel_1_1_dislocation_network.md) using the stored glide velocity and current dt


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

Step 3. Create a map of new boundary [NetworkNode](Classes/classmodel_1_1_network_node.md) to be inserted key = tuple<souceNetNode, sinkNetNode, set<all mesh faces that current link is crossing>, set<current mesh faces contining new boundary NetworkNode>, number of mesh intersection crossed by link beyond new boundary [NetworkNode](Classes/classmodel_1_1_network_node.md)> value= new boundary [NetworkNode](Classes/classmodel_1_1_network_node.md)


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


**Reimplements**: [model::MicrostructureBase::initializeConfiguration](Classes/structmodel_1_1_microstructure_base.md#function-initializeconfiguration)


### function solve

```cpp
virtual void solve() override
```


**Reimplements**: [model::MicrostructureBase::solve](Classes/structmodel_1_1_microstructure_base.md#function-solve)


-1 Compute the interaction StressField between dislocation particles


### function reSolve

```cpp
virtual void reSolve() override
```


**Reimplements**: [model::MicrostructureBase::reSolve](Classes/structmodel_1_1_microstructure_base.md#function-resolve)


-1 Compute the interaction StressField between dislocation particles


### function getDt

```cpp
virtual double getDt() const override
```


**Reimplements**: [model::MicrostructureBase::getDt](Classes/structmodel_1_1_microstructure_base.md#function-getdt)


### function output

```cpp
virtual void output(
    DDconfigIO< dim > & configIO,
    DDauxIO< dim > & auxIO,
    std::ofstream & f_file,
    std::ofstream & F_labels
) const override
```


**Reimplements**: [model::MicrostructureBase::output](Classes/structmodel_1_1_microstructure_base.md#function-output)


### function updateConfiguration

```cpp
virtual void updateConfiguration() override
```


**Reimplements**: [model::MicrostructureBase::updateConfiguration](Classes/structmodel_1_1_microstructure_base.md#function-updateconfiguration)


### function averagePlasticDistortion

```cpp
virtual MatrixDim averagePlasticDistortion() const override
```


**Reimplements**: [model::MicrostructureBase::averagePlasticDistortion](Classes/structmodel_1_1_microstructure_base.md#function-averageplasticdistortion)


### function averagePlasticDistortionRate

```cpp
virtual MatrixDim averagePlasticDistortionRate() const override
```


**Reimplements**: [model::MicrostructureBase::averagePlasticDistortionRate](Classes/structmodel_1_1_microstructure_base.md#function-averageplasticdistortionrate)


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

The stress field generated by the [DislocationNetwork](Classes/classmodel_1_1_dislocation_network.md) at P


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

The stress field generated by the [DislocationNetwork](Classes/classmodel_1_1_dislocation_network.md) at P


Note:


### function averageStress

```cpp
virtual MatrixDim averageStress() const override
```


**Reimplements**: [model::MicrostructureBase::averageStress](Classes/structmodel_1_1_microstructure_base.md#function-averagestress)


Pposition vector 

The stress field generated by the [DislocationNetwork](Classes/classmodel_1_1_dislocation_network.md) at P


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


the total line length of the [DislocationNetwork](Classes/classmodel_1_1_dislocation_network.md). The return value is a tuple, where the first value is the length of bulk glissile dislocations, the second value is the length of bulk sessile dislocations, and the third value is the length accumulated on the mesh boundary.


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

Updated on 2026-07-23 at 17:57:58 +0000