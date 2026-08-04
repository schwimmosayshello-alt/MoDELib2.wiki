- [Home](Home)
- [DDconverter](_d_d_converter)
- [dipoleGenerator](_d_d_dipole_generator)
- [Dislocation Edge file](_d_d_edge)
- [Dislocation Dynamics input file](_d_d_input)
- [Dislocation Vertex file](_d_d_vertex)
- [The Dislocation Dynamics Viewer](_d_d_visualization)
- [Finite Element Method (FEM)](_f_e_m_intro)
- [Simplicial Mesh module](_mesh_intro)
- [Particle Interaction Library (PIL)](_p_i_l)
- [Numeric Quadrature module](_quadrature_intro)
- [AnalyticalSolidSolutionCorrelations](analytical_solid_solution_correlations)
- [dislocationMobility](dislocation_mobility)
- [gammaSurface](gamma_surface)
- [generateInputFiles.py](generate_input_files_docs)
- [DD on the Hoffman2 cluster](hoffman2)
- [Mac osX](macosx)
- [mdSolidSolutionsCorrelations](md_solid_solutions_correlations)
- [mdSolidSolutionsNoiseSample](md_solid_solutions_noise_sample)
- [mdStackingFaultCorrelations](md_stacking_fault_correlations)
- [mdStackingFaultNoiseSample](md_stacking_fault_noise_sample)
- [METIS](metis)
- [open-MPI](openmpi)
- [periodicFields](periodic_fields)
- [README](readme)
- [Generating Meshes with Tetgen](tetgen)
- [Todo List](todo)
- [Tools](tools_page)

<details>
<summary>Classes</summary>





* **namespace [DDMobilityPy](namespace_d_d_mobility_py)** 
* **namespace [Eigen](namespace_eigen)** 
    * **struct [NumTraits< model::Rational >](struct_eigen_1_1_num_traits_3_01model_1_1_rational_01_4)** 
    * **struct [NumTraits< model::Rational< IntScalarType > >](struct_eigen_1_1_num_traits_3_01model_1_1_rational_3_01_int_scalar_type_01_4_01_4)** 
* **class [LoopLink](class_loop_link)** 
* **class [LoopNode](class_loop_node)** 
* **namespace [MLglideSolver](namespace_m_lglide_solver)** 
    * **class [GCN](class_m_lglide_solver_1_1_g_c_n)** 
* **class [NetworkLink](class_network_link)** 
* **namespace [TypeTraits](namespace_type_traits)** 
* **struct [badsubseg](structbadsubseg)** 
* **struct [badtriang](structbadtriang)** 
* **struct [behavior](structbehavior)** 
* **namespace [defectFields](namespacedefect_fields)** 
* **struct [event](structevent)** 
* **struct [flipstacker](structflipstacker)** 
* **namespace [generateInputFiles](namespacegenerate_input_files)** 
* **namespace [ifdef _MODEL_MPI_ public Eigen](namespaceifdef_01___m_o_d_e_l___m_p_i___01public_01_eigen)** 
    * **namespace [Mapelse public Eigen](namespaceifdef_01___m_o_d_e_l___m_p_i___01public_01_eigen_1_1_mapelse_01public_01_eigen)** 
* **namespace [main](namespacemain)** 
* **struct [memorypool](structmemorypool)** 
* **struct [mesh](structmesh)** 
* **namespace [model](namespacemodel)** 
    * **struct [AnalyticalSolidSolutionNoise](structmodel_1_1_analytical_solid_solution_noise)** 
    * **class [AtPoint](classmodel_1_1_at_point)** 
    * **class [AtXmax](classmodel_1_1_at_xmax)** 
    * **class [AtXmin](classmodel_1_1_at_xmin)** 
    * **struct [AthermalCrossSlipModel](structmodel_1_1_athermal_cross_slip_model)** 
    * **struct [AxisRotation](structmodel_1_1_axis_rotation)** 
    * **struct [BCClattice](structmodel_1_1_b_c_clattice)** 
    * **struct [BCClattice< 3 >](structmodel_1_1_b_c_clattice_3_013_01_4)** 
    * **struct [BarycentricTraits](structmodel_1_1_barycentric_traits)** 
    * **struct [BaseCrossSlipModel](structmodel_1_1_base_cross_slip_model)** 
    * **class [BestRationalApproximation](classmodel_1_1_best_rational_approximation)** 
    * **class [BiCrystal](classmodel_1_1_bi_crystal)** 
    * **struct [BilinearForm](structmodel_1_1_bilinear_form)** 
    * **struct [BilinearWeakExpression](structmodel_1_1_bilinear_weak_expression)** 
    * **struct [BilinearWeakForm](structmodel_1_1_bilinear_weak_form)** 
    * **struct [BilinearWeakSum](structmodel_1_1_bilinear_weak_sum)** <br>A class template that performs the sum of two [BilinearWeakExpression](structmodel_1_1_bilinear_weak_expression). 
    * **class [BinaryFileReader](classmodel_1_1_binary_file_reader)** <br>A class template that reads generic binary files containing arrays of DataType elements. 
    * **class [BoundaryIntersection](classmodel_1_1_boundary_intersection)** 
    * **struct [BoundarySimplex](structmodel_1_1_boundary_simplex)** 
    * **struct [BoundarySimplex< dim, 0 >](structmodel_1_1_boundary_simplex_3_01dim_00_010_01_4)** 
    * **struct [BoundarySimplex< dim, 1 >](structmodel_1_1_boundary_simplex_3_01dim_00_011_01_4)** 
    * **struct [BoundingMeshSegments](structmodel_1_1_bounding_mesh_segments)** 
    * **class [CRTP](classmodel_1_1_c_r_t_p)** <br>Implementation of the Curiously Recurring Template Pattern ([CRTP]()). [CRTP]() achieves static polyphormism by offerings access to the derived class within the base class. 
    * **class [CSL](classmodel_1_1_c_s_l)** 
    * **struct [CTM](structmodel_1_1_c_t_m)** 
    * **struct [CatmullRom](structmodel_1_1_catmull_rom)** 
    * **class [CatmullRomSplineSegment](classmodel_1_1_catmull_rom_spline_segment)** 
    * **struct [ChartActor](structmodel_1_1_chart_actor)** 
    * **class [CircularCrackGenerator](classmodel_1_1_circular_crack_generator)** 
    * **struct [CircularCrackIndividualSpecification](structmodel_1_1_circular_crack_individual_specification)** 
    * **struct [ClusterDynamics](structmodel_1_1_cluster_dynamics)** 
    * **struct [ClusterDynamicsFEM](structmodel_1_1_cluster_dynamics_f_e_m)** 
    * **struct [ClusterDynamicsParameters](structmodel_1_1_cluster_dynamics_parameters)** 
    * **class [Coeff2Hermite](classmodel_1_1_coeff2_hermite)** <br>Class template that performs the transformation between the polynomial coefficient matrix \( \mathbf{C}=\left[\mathbf{c}_0\ \mathbf{c}_1\ \ldots \ \mathbf{c}_P\right]\) and the [Hermite]() coefficient matrix \( \mathbf{H}=\left[\mathbf{r}(0),\ \ldots \frac{d^\frac{P-1}{2}\mathbf{r}}{dt^\frac{P-1}{2}}(0),\ \mathbf{r}(1),\ \ldots \frac{d^\frac{P-1}{2}\mathbf{r}}{dt^\frac{P-1}{2}}(1)\right]\) of a spline \(\mathbf{r}(u)=\sum_{i=0}^P\mathbf{c}_it^i\) of odd degree \(P\), parametrized in \([0\ 1]\). 
    * **struct [CombinationWithRepetition](structmodel_1_1_combination_with_repetition)** 
    * **struct [CombinationWithRepetition< 1, 0 >](structmodel_1_1_combination_with_repetition_3_011_00_010_01_4)** 
    * **struct [CombinationWithRepetition< 1, 1 >](structmodel_1_1_combination_with_repetition_3_011_00_011_01_4)** 
    * **struct [CombinationWithRepetition< 1, k >](structmodel_1_1_combination_with_repetition_3_011_00_01k_01_4)** 
    * **struct [CombinationWithRepetition< _N, 0 >](structmodel_1_1_combination_with_repetition_3_01___n_00_010_01_4)** 
    * **struct [CombinationWithRepetition< _N, 1 >](structmodel_1_1_combination_with_repetition_3_01___n_00_011_01_4)** 
    * **struct [CombinationWithoutRepetition](structmodel_1_1_combination_without_repetition)** 
    * **struct [CombinationWithoutRepetition< N, 1 >](structmodel_1_1_combination_without_repetition_3_01_n_00_011_01_4)** 
    * **struct [CombinationWithoutRepetition< k, k >](structmodel_1_1_combination_without_repetition_3_01k_00_01k_01_4)** 
    * **struct [CompareVectorsByComponent](structmodel_1_1_compare_vectors_by_component)** 
    * **struct [CompareVectorsByComponent< T, 1, PrecisionType >](structmodel_1_1_compare_vectors_by_component_3_01_t_00_011_00_01_precision_type_01_4)** 
    * **struct [Constant](structmodel_1_1_constant)** 
    * **struct [ConvexHull](structmodel_1_1_convex_hull)** 
    * **struct [ConvexHull< 2, T >](structmodel_1_1_convex_hull_3_012_00_01_t_01_4)** 
    * **class [CrackMeshGenerator](classmodel_1_1_crack_mesh_generator)** 
    * **struct [CrackMeshIndividualSpecification](structmodel_1_1_crack_mesh_individual_specification)** 
    * **class [CrackSystem](classmodel_1_1_crack_system)** 
    * **struct [CubicFluoriteCrystal](structmodel_1_1_cubic_fluorite_crystal)** 
    * **struct [CubicFluoriteCrystal< 3 >](structmodel_1_1_cubic_fluorite_crystal_3_013_01_4)** 
    * **struct [DDFieldWidget](structmodel_1_1_d_d_field_widget)** 
    * **struct [DDLineField](structmodel_1_1_d_d_line_field)** 
    * **struct [DDPlaneField](structmodel_1_1_d_d_plane_field)** 
    * **struct [DDauxIO](structmodel_1_1_d_daux_i_o)** 
    * **struct [DDbaseIO](structmodel_1_1_d_dbase_i_o)** 
    * **class [DDconfigIO](classmodel_1_1_d_dconfig_i_o)** 
    * **struct [DDqtMainWindow](structmodel_1_1_d_dqt_main_window)** 
    * **struct [DDqtVTKwidget](structmodel_1_1_d_dqt_v_t_kwidget)** 
    * **struct [DDtimeStepper](structmodel_1_1_d_dtime_stepper)** 
    * **struct [DDtraitsIO](structmodel_1_1_d_dtraits_i_o)** 
    * **class [DSCL](classmodel_1_1_d_s_c_l)** 
    * **class [DefectiveCrystal](classmodel_1_1_defective_crystal)** 
    * **struct [DefectiveCrystalActor](structmodel_1_1_defective_crystal_actor)** 
    * **struct [DefectiveCrystalParameters](structmodel_1_1_defective_crystal_parameters)** 
    * **class [DiophantineSolver](classmodel_1_1_diophantine_solver)** 
    * **struct [DirichletCondition](structmodel_1_1_dirichlet_condition)** 
    * **class [DiscontinuousLagrangeElement](classmodel_1_1_discontinuous_lagrange_element)** <br>Class template for a Lagrange finite element of degree p on a d-dimensional [Simplex](). 
    * **struct [DislocationClimbSolverBase](structmodel_1_1_dislocation_climb_solver_base)** 
    * **struct [DislocationClimbSolverFactory](structmodel_1_1_dislocation_climb_solver_factory)** 
    * **class [DislocationCrossSlip](classmodel_1_1_dislocation_cross_slip)** 
    * **struct [DislocationDynamicsBase](structmodel_1_1_dislocation_dynamics_base)** 
    * **struct [DislocationFieldBase](structmodel_1_1_dislocation_field_base)** 
    * **struct [DislocationGlideSolverBase](structmodel_1_1_dislocation_glide_solver_base)** 
    * **struct [DislocationGlideSolverFactory](structmodel_1_1_dislocation_glide_solver_factory)** 
    * **class [DislocationInjector](classmodel_1_1_dislocation_injector)** 
    * **class [DislocationJunctionFormation](classmodel_1_1_dislocation_junction_formation)** 
    * **class [DislocationLinkingNumber](classmodel_1_1_dislocation_linking_number)** 
    * **class [DislocationLoop](classmodel_1_1_dislocation_loop)** 
    * **struct [DislocationLoopIO](structmodel_1_1_dislocation_loop_i_o)** 
    * **class [DislocationLoopLink](classmodel_1_1_dislocation_loop_link)** 
    * **struct [DislocationLoopLinkIO](structmodel_1_1_dislocation_loop_link_i_o)** 
    * **class [DislocationLoopNode](classmodel_1_1_dislocation_loop_node)** 
    * **struct [DislocationLoopNodeIO](structmodel_1_1_dislocation_loop_node_i_o)** 
    * **struct [DislocationLoopPatches](structmodel_1_1_dislocation_loop_patches)** 
    * **struct [DislocationMobility](structmodel_1_1_dislocation_mobility)** 
    * **struct [DislocationMobilityBase](structmodel_1_1_dislocation_mobility_base)** 
    * **struct [DislocationMobilityEdgeScrew](structmodel_1_1_dislocation_mobility_edge_screw)** 
    * **struct [DislocationMobilityInterpolated](structmodel_1_1_dislocation_mobility_interpolated)** 
    * **struct [DislocationMobilityKinkPair](structmodel_1_1_dislocation_mobility_kink_pair)** 
    * **struct [DislocationMobilityPy](structmodel_1_1_dislocation_mobility_py)** 
    * **struct [DislocationMobilitySelector](structmodel_1_1_dislocation_mobility_selector)** 
    * **struct [DislocationMobilityViscousDrag](structmodel_1_1_dislocation_mobility_viscous_drag)** 
    * **class [DislocationNetwork](classmodel_1_1_dislocation_network)** 
    * **class [DislocationNetworkRemesh](classmodel_1_1_dislocation_network_remesh)** <br>Class template that handles the nodal remesh of the [DislocationNetwork](classmodel_1_1_dislocation_network). 
    * **struct [DislocationNetworkTraitsBase](structmodel_1_1_dislocation_network_traits_base)** 
    * **class [DislocationNode](classmodel_1_1_dislocation_node)** 
    * **class [DislocationNodeContraction](classmodel_1_1_dislocation_node_contraction)** 
    * **struct [DislocationNodeIO](structmodel_1_1_dislocation_node_i_o)** 
    * **struct [DislocationNucleation](structmodel_1_1_dislocation_nucleation)** 
    * **struct [DislocationQuadraturePoint](structmodel_1_1_dislocation_quadrature_point)** 
    * **class [DislocationQuadraturePointContainer](classmodel_1_1_dislocation_quadrature_point_container)** 
    * **struct [DislocationQuadraturePointIO](structmodel_1_1_dislocation_quadrature_point_i_o)** 
    * **class [DislocationSegment](classmodel_1_1_dislocation_segment)** 
    * **struct [DislocationSegmentIO](structmodel_1_1_dislocation_segment_i_o)** 
    * **struct [DislocationVelocitySolverBase](structmodel_1_1_dislocation_velocity_solver_base)** 
    * **struct [DissociateSegment](structmodel_1_1_dissociate_segment)** 
    * **struct [ElasticDeformation](structmodel_1_1_elastic_deformation)** 
    * **struct [ElasticDeformationFEM](structmodel_1_1_elastic_deformation_f_e_m)** 
    * **struct [EntireDomain](structmodel_1_1_entire_domain)** 
    * **struct [EnvVariable](structmodel_1_1_env_variable)** <br>A simple class used to extract environment variables. 
    * **struct [EqualIteratorRange](structmodel_1_1_equal_iterator_range)** 
    * **struct [EscaigCrossSlipModelHEX](structmodel_1_1_escaig_cross_slip_model_h_e_x)** 
    * **class [EshelbyInclusionBase](classmodel_1_1_eshelby_inclusion_base)** 
    * **struct [EvalExpression](structmodel_1_1_eval_expression)** 
    * **struct [EvalFunction](structmodel_1_1_eval_function)** 
    * **class [ExpressionRef](classmodel_1_1_expression_ref)** 
    * **struct [ExternalAndInternalBoundary](structmodel_1_1_external_and_internal_boundary)** 
    * **struct [ExternalBoundary](structmodel_1_1_external_boundary)** 
    * **struct [ExtrapolationMethod](structmodel_1_1_extrapolation_method)** 
    * **struct [FCClattice](structmodel_1_1_f_c_clattice)** 
    * **struct [FCClattice< 3 >](structmodel_1_1_f_c_clattice_3_013_01_4)** 
    * **struct [FEMbaseEvaluation](structmodel_1_1_f_e_mbase_evaluation)** 
    * **struct [FEMdomainEvaluation](structmodel_1_1_f_e_mdomain_evaluation)** 
    * **struct [FEMfaceEvaluation](structmodel_1_1_f_e_mface_evaluation)** 
    * **struct [FEMnodeEvaluation](structmodel_1_1_f_e_mnode_evaluation)** 
    * **struct [FieldBase](structmodel_1_1_field_base)** 
    * **struct [FieldDataPnt](structmodel_1_1_field_data_pnt)** 
    * **struct [FieldPoint](structmodel_1_1_field_point)** <br>A class template that contains the underlying FieldType data of the Derived particle. 
    * **struct [FieldPoint< Derived, _dim >](structmodel_1_1_field_point_3_01_derived_00_01__dim_01_4)** 
    * **struct [FieldPoint< Derived, _dim, FieldType, MoreFieldTypes... >](structmodel_1_1_field_point_3_01_derived_00_01__dim_00_01_field_type_00_01_more_field_types_8_8_8_01_4)** 
    * **struct [FieldPointBase](structmodel_1_1_field_point_base)** <br>A class template that contains the underlying FieldType data of the Derived particle. 
    * **struct [FillC2H0](structmodel_1_1_fill_c2_h0)** 
    * **struct [FillC2H0< P, 0, 0 >](structmodel_1_1_fill_c2_h0_3_01_p_00_010_00_010_01_4)** 
    * **struct [FillC2H0< P, i, 0 >](structmodel_1_1_fill_c2_h0_3_01_p_00_01i_00_010_01_4)** 
    * **struct [FillC2H0< P, i, i >](structmodel_1_1_fill_c2_h0_3_01_p_00_01i_00_01i_01_4)** 
    * **struct [FillC2H1](structmodel_1_1_fill_c2_h1)** 
    * **struct [FillC2H1< P, 0, 0 >](structmodel_1_1_fill_c2_h1_3_01_p_00_010_00_010_01_4)** 
    * **struct [FillC2H1< P, i, 0 >](structmodel_1_1_fill_c2_h1_3_01_p_00_01i_00_010_01_4)** 
    * **class [FiniteElement](classmodel_1_1_finite_element)** 
    * **struct [FiniteLineSegment](structmodel_1_1_finite_line_segment)** 
    * **struct [Fix](structmodel_1_1_fix)** 
    * **class [FixedDirichletSolver](classmodel_1_1_fixed_dirichlet_solver)** 
    * **struct [FluxMatrix](structmodel_1_1_flux_matrix)** 
    * **struct [FourierInterpolant](structmodel_1_1_fourier_interpolant)** 
    * **struct [FrankLoopsDensitySpecification](structmodel_1_1_frank_loops_density_specification)** 
    * **class [FrankLoopsGenerator](classmodel_1_1_frank_loops_generator)** 
    * **struct [FrankLoopsIndividualSpecification](structmodel_1_1_frank_loops_individual_specification)** 
    * **class [GalerkinClimbSolver](classmodel_1_1_galerkin_climb_solver)** 
    * **class [GalerkinGlideSolver](classmodel_1_1_galerkin_glide_solver)** 
    * **struct [GammaSurface](structmodel_1_1_gamma_surface)** 
    * **struct [GaussLegendre](structmodel_1_1_gauss_legendre)** <br>Class template defining the [GaussLegendre]() rules for determination of quadrature abscissas and weights. 
    * **struct [GaussLegendre< 1, 1 >](structmodel_1_1_gauss_legendre_3_011_00_011_01_4)** 
    * **struct [GaussLegendre< 1, 10 >](structmodel_1_1_gauss_legendre_3_011_00_0110_01_4)** 
    * **struct [GaussLegendre< 1, 1024 >](structmodel_1_1_gauss_legendre_3_011_00_011024_01_4)** 
    * **struct [GaussLegendre< 1, 112 >](structmodel_1_1_gauss_legendre_3_011_00_01112_01_4)** 
    * **struct [GaussLegendre< 1, 12 >](structmodel_1_1_gauss_legendre_3_011_00_0112_01_4)** 
    * **struct [GaussLegendre< 1, 128 >](structmodel_1_1_gauss_legendre_3_011_00_01128_01_4)** 
    * **struct [GaussLegendre< 1, 1280 >](structmodel_1_1_gauss_legendre_3_011_00_011280_01_4)** 
    * **struct [GaussLegendre< 1, 14 >](structmodel_1_1_gauss_legendre_3_011_00_0114_01_4)** 
    * **struct [GaussLegendre< 1, 1536 >](structmodel_1_1_gauss_legendre_3_011_00_011536_01_4)** 
    * **struct [GaussLegendre< 1, 16 >](structmodel_1_1_gauss_legendre_3_011_00_0116_01_4)** 
    * **struct [GaussLegendre< 1, 160 >](structmodel_1_1_gauss_legendre_3_011_00_01160_01_4)** 
    * **struct [GaussLegendre< 1, 1792 >](structmodel_1_1_gauss_legendre_3_011_00_011792_01_4)** 
    * **struct [GaussLegendre< 1, 192 >](structmodel_1_1_gauss_legendre_3_011_00_01192_01_4)** 
    * **struct [GaussLegendre< 1, 2 >](structmodel_1_1_gauss_legendre_3_011_00_012_01_4)** 
    * **struct [GaussLegendre< 1, 20 >](structmodel_1_1_gauss_legendre_3_011_00_0120_01_4)** 
    * **struct [GaussLegendre< 1, 2048 >](structmodel_1_1_gauss_legendre_3_011_00_012048_01_4)** 
    * **struct [GaussLegendre< 1, 224 >](structmodel_1_1_gauss_legendre_3_011_00_01224_01_4)** 
    * **struct [GaussLegendre< 1, 24 >](structmodel_1_1_gauss_legendre_3_011_00_0124_01_4)** 
    * **struct [GaussLegendre< 1, 256 >](structmodel_1_1_gauss_legendre_3_011_00_01256_01_4)** 
    * **struct [GaussLegendre< 1, 28 >](structmodel_1_1_gauss_legendre_3_011_00_0128_01_4)** 
    * **struct [GaussLegendre< 1, 3 >](structmodel_1_1_gauss_legendre_3_011_00_013_01_4)** 
    * **struct [GaussLegendre< 1, 32 >](structmodel_1_1_gauss_legendre_3_011_00_0132_01_4)** 
    * **struct [GaussLegendre< 1, 320 >](structmodel_1_1_gauss_legendre_3_011_00_01320_01_4)** 
    * **struct [GaussLegendre< 1, 384 >](structmodel_1_1_gauss_legendre_3_011_00_01384_01_4)** 
    * **struct [GaussLegendre< 1, 4 >](structmodel_1_1_gauss_legendre_3_011_00_014_01_4)** 
    * **struct [GaussLegendre< 1, 40 >](structmodel_1_1_gauss_legendre_3_011_00_0140_01_4)** 
    * **struct [GaussLegendre< 1, 448 >](structmodel_1_1_gauss_legendre_3_011_00_01448_01_4)** 
    * **struct [GaussLegendre< 1, 48 >](structmodel_1_1_gauss_legendre_3_011_00_0148_01_4)** 
    * **struct [GaussLegendre< 1, 5 >](structmodel_1_1_gauss_legendre_3_011_00_015_01_4)** 
    * **struct [GaussLegendre< 1, 512 >](structmodel_1_1_gauss_legendre_3_011_00_01512_01_4)** 
    * **struct [GaussLegendre< 1, 56 >](structmodel_1_1_gauss_legendre_3_011_00_0156_01_4)** 
    * **struct [GaussLegendre< 1, 6 >](structmodel_1_1_gauss_legendre_3_011_00_016_01_4)** 
    * **struct [GaussLegendre< 1, 64 >](structmodel_1_1_gauss_legendre_3_011_00_0164_01_4)** 
    * **struct [GaussLegendre< 1, 640 >](structmodel_1_1_gauss_legendre_3_011_00_01640_01_4)** 
    * **struct [GaussLegendre< 1, 7 >](structmodel_1_1_gauss_legendre_3_011_00_017_01_4)** 
    * **struct [GaussLegendre< 1, 768 >](structmodel_1_1_gauss_legendre_3_011_00_01768_01_4)** 
    * **struct [GaussLegendre< 1, 8 >](structmodel_1_1_gauss_legendre_3_011_00_018_01_4)** 
    * **struct [GaussLegendre< 1, 80 >](structmodel_1_1_gauss_legendre_3_011_00_0180_01_4)** 
    * **struct [GaussLegendre< 1, 896 >](structmodel_1_1_gauss_legendre_3_011_00_01896_01_4)** 
    * **struct [GaussLegendre< 1, 96 >](structmodel_1_1_gauss_legendre_3_011_00_0196_01_4)** 
    * **struct [GaussLegendre< 1, qOrder >](structmodel_1_1_gauss_legendre_3_011_00_01q_order_01_4)** 
    * **struct [GaussLegendre< 2, 1 >](structmodel_1_1_gauss_legendre_3_012_00_011_01_4)** 
    * **struct [GaussLegendre< 2, 12 >](structmodel_1_1_gauss_legendre_3_012_00_0112_01_4)** 
    * **struct [GaussLegendre< 2, 13 >](structmodel_1_1_gauss_legendre_3_012_00_0113_01_4)** 
    * **struct [GaussLegendre< 2, 16 >](structmodel_1_1_gauss_legendre_3_012_00_0116_01_4)** 
    * **struct [GaussLegendre< 2, 19 >](structmodel_1_1_gauss_legendre_3_012_00_0119_01_4)** 
    * **struct [GaussLegendre< 2, 3 >](structmodel_1_1_gauss_legendre_3_012_00_013_01_4)** 
    * **struct [GaussLegendre< 2, 37 >](structmodel_1_1_gauss_legendre_3_012_00_0137_01_4)** 
    * **struct [GaussLegendre< 2, 4 >](structmodel_1_1_gauss_legendre_3_012_00_014_01_4)** 
    * **struct [GaussLegendre< 3, 1 >](structmodel_1_1_gauss_legendre_3_013_00_011_01_4)** 
    * **struct [GaussLegendre< 3, 4 >](structmodel_1_1_gauss_legendre_3_013_00_014_01_4)** 
    * **struct [GaussLegendre< 3, 5 >](structmodel_1_1_gauss_legendre_3_013_00_015_01_4)** 
    * **struct [GaussLegendreRecursiveRelation](structmodel_1_1_gauss_legendre_recursive_relation)** <br>The P_n(x) = (2n-1)/n * x * P_(n-1) - (n-1)/n * P_(n-2) 
    * **struct [GlidePlane](structmodel_1_1_glide_plane)** 
    * **struct [GlidePlaneActor](structmodel_1_1_glide_plane_actor)** 
    * **struct [GlidePlaneBase](structmodel_1_1_glide_plane_base)** 
    * **struct [GlidePlaneFactory](structmodel_1_1_glide_plane_factory)** 
    * **struct [GlidePlaneNoise](structmodel_1_1_glide_plane_noise)** 
    * **struct [GlidePlaneNoiseBase](structmodel_1_1_glide_plane_noise_base)** 
    * **struct [GmshElement](structmodel_1_1_gmsh_element)** 
    * **struct [GmshPhysicalName](structmodel_1_1_gmsh_physical_name)** 
    * **class [GmshReader](classmodel_1_1_gmsh_reader)** 
    * **class [Grain](classmodel_1_1_grain)** 
    * **class [GrainBoundary](classmodel_1_1_grain_boundary)** 
    * **class [GrainBoundaryDissociation](classmodel_1_1_grain_boundary_dissociation)** 
    * **struct [GrainBoundaryMobility](structmodel_1_1_grain_boundary_mobility)** 
    * **class [GrainBoundaryTransmission](classmodel_1_1_grain_boundary_transmission)** 
    * **struct [GrainBoundaryTransmissionEnergyModel](structmodel_1_1_grain_boundary_transmission_energy_model)** 
    * **struct [GrainBoundaryTransmissionEnergyModel< 1 >](structmodel_1_1_grain_boundary_transmission_energy_model_3_011_01_4)** 
    * **class [GramMatrix](classmodel_1_1_gram_matrix)** 
    * **struct [GramSchmidt](structmodel_1_1_gram_schmidt)** 
    * **struct [HEXlattice](structmodel_1_1_h_e_xlattice)** 
    * **struct [HEXlattice< 3 >](structmodel_1_1_h_e_xlattice_3_013_01_4)** 
    * **struct [Hermite](structmodel_1_1_hermite)** 
    * **struct [HullPoint](structmodel_1_1_hull_point)** 
    * **class [IDreader](classmodel_1_1_i_dreader)** <br>A class template. 
    * **struct [IDreaderKeySelector](structmodel_1_1_i_dreader_key_selector)** 
    * **struct [IDreaderKeySelector< 1 >](structmodel_1_1_i_dreader_key_selector_3_011_01_4)** 
    * **struct [InclusionActor](structmodel_1_1_inclusion_actor)** 
    * **struct [InclusionMicrostructure](structmodel_1_1_inclusion_microstructure)** 
    * **struct [InclusionMicrostructureBase](structmodel_1_1_inclusion_microstructure_base)** 
    * **class [InstanceCount](classmodel_1_1_instance_count)** <br>A class template that implements a counter of the number of instances of Derived type that are created at runtime. It also provides a unique increasing static identifier (sID) for each instance. 
    * **struct [IntegerMath](structmodel_1_1_integer_math)** 
    * **struct [IntegrationDomain](structmodel_1_1_integration_domain)** 
    * **struct [IntegrationDomain< FiniteElementType, 0, qOrder, QuadratureRule >](structmodel_1_1_integration_domain_3_01_finite_element_type_00_010_00_01q_order_00_01_quadrature_rule_01_4)** 
    * **struct [IntegrationDomain< FiniteElementType, 1, qOrder, QuadratureRule >](structmodel_1_1_integration_domain_3_01_finite_element_type_00_011_00_01q_order_00_01_quadrature_rule_01_4)** 
    * **struct [IntegrationList](structmodel_1_1_integration_list)** 
    * **struct [IntegrationList< 0, PointType >](structmodel_1_1_integration_list_3_010_00_01_point_type_01_4)** 
    * **struct [IntegrationList< 1, PointType >](structmodel_1_1_integration_list_3_011_00_01_point_type_01_4)** 
    * **struct [IntegrationList< 2, PointType >](structmodel_1_1_integration_list_3_012_00_01_point_type_01_4)** 
    * **class [InterpolantBase](classmodel_1_1_interpolant_base)** 
    * **struct [InvDscaling](structmodel_1_1_inv_dscaling)** 
    * **class [IsoparametricMapping](classmodel_1_1_isoparametric_mapping)** <br>Class template that defines the isoparametric coordinate transformation between actual and standared domain. 
    * **class [Isotropic](classmodel_1_1_isotropic)** 
    * **struct [JGNselector](structmodel_1_1_j_g_nselector)** 
    * **struct [JGNselector< 1 >](structmodel_1_1_j_g_nselector_3_011_01_4)** 
    * **struct [KeyConstructableSharedPtrFactory](structmodel_1_1_key_constructable_shared_ptr_factory)** 
    * **struct [KeyConstructableWeakPtrFactory](structmodel_1_1_key_constructable_weak_ptr_factory)** 
    * **class [LLL](classmodel_1_1_l_l_l)** 
    * **class [LPTpartitioner](classmodel_1_1_l_p_tpartitioner)** <br>Template implementation of the Longest Processing Time (LPT) algorithm for task partiotioning. 
    * **class [LagrangeElement](classmodel_1_1_lagrange_element)** <br>Class template for a Lagrange finite element of degree p on a d-dimensional [Simplex](). 
    * **class [LagrangeInterpolant](classmodel_1_1_lagrange_interpolant)** 
    * **struct [LagrangeNode](structmodel_1_1_lagrange_node)** 
    * **class [Lattice](classmodel_1_1_lattice)** 
    * **struct [LatticeCore](structmodel_1_1_lattice_core)** 
    * **struct [LatticeDirection](structmodel_1_1_lattice_direction)** 
    * **struct [LatticeGCD](structmodel_1_1_lattice_g_c_d)** 
    * **struct [LatticeLine](structmodel_1_1_lattice_line)** 
    * **struct [LatticePlane](structmodel_1_1_lattice_plane)** 
    * **struct [LatticePlaneBase](structmodel_1_1_lattice_plane_base)** 
    * **struct [LatticePlaneKey](structmodel_1_1_lattice_plane_key)** 
    * **struct [LatticeTransitionMatrix](structmodel_1_1_lattice_transition_matrix)** 
    * **class [LatticeVector](classmodel_1_1_lattice_vector)** 
    * **class [LatticeVector< 3 >](classmodel_1_1_lattice_vector_3_013_01_4)** 
    * **class [LatticeVectorBase](classmodel_1_1_lattice_vector_base)** 
    * **struct [Line](structmodel_1_1_line)** 
    * **class [LineLineIntersection](classmodel_1_1_line_line_intersection)** 
    * **class [LineSegmentIntersection](classmodel_1_1_line_segment_intersection)** 
    * **class [LineSimplexIntersection](classmodel_1_1_line_simplex_intersection)** 
    * **struct [LinearConstraint](structmodel_1_1_linear_constraint)** 
    * **struct [LinearForm](structmodel_1_1_linear_form)** 
    * **class [LinearInterpolant](classmodel_1_1_linear_interpolant)** 
    * **struct [LinearWeakAssembler](structmodel_1_1_linear_weak_assembler)** 
    * **struct [LinearWeakAssembler< LinearWeakFormType, 0 >](structmodel_1_1_linear_weak_assembler_3_01_linear_weak_form_type_00_010_01_4)** 
    * **struct [LinearWeakAssembler< LinearWeakFormType, 1 >](structmodel_1_1_linear_weak_assembler_3_01_linear_weak_form_type_00_011_01_4)** 
    * **struct [LinearWeakDiff](structmodel_1_1_linear_weak_diff)** <br>A class template that performs the sum of two [TrialExpressionBase](). 
    * **struct [LinearWeakExpression](structmodel_1_1_linear_weak_expression)** 
    * **struct [LinearWeakForm](structmodel_1_1_linear_weak_form)** 
    * **class [LinearWeakList](classmodel_1_1_linear_weak_list)** 
    * **struct [LinearWeakSum](structmodel_1_1_linear_weak_sum)** <br>A class template that performs the sum of two [TrialExpressionBase](). 
    * **struct [LinkingNumber](structmodel_1_1_linking_number)** 
    * **struct [LocalToGlobal](structmodel_1_1_local_to_global)** 
    * **struct [LocalToGlobal< 1 >](structmodel_1_1_local_to_global_3_011_01_4)** 
    * **struct [LocalToGlobal< 2 >](structmodel_1_1_local_to_global_3_012_01_4)** 
    * **struct [LocalToGlobal< 3 >](structmodel_1_1_local_to_global_3_013_01_4)** 
    * **class [Loop](classmodel_1_1_loop)** 
    * **class [LoopLink](classmodel_1_1_loop_link)** 
    * **class [LoopNetwork](classmodel_1_1_loop_network)** 
    * **class [LoopNode](classmodel_1_1_loop_node)** 
    * **class [LowerCorner](classmodel_1_1_lower_corner)** 
    * **struct [MDSolidSolutionNoise](structmodel_1_1_m_d_solid_solution_noise)** 
    * **struct [MDStackingFaultNoise](structmodel_1_1_m_d_stacking_fault_noise)** 
    * **struct [MPIcout](structmodel_1_1_m_p_icout)** 
    * **class [MatrixCompanion](classmodel_1_1_matrix_companion)** 
    * **class [MatrixCompanion< 1 >](classmodel_1_1_matrix_companion_3_011_01_4)** 
    * **class [MeshBoundarySegment](classmodel_1_1_mesh_boundary_segment)** <br>Class template representing a straight line at the intersection of PlanarMeshFaces. 
    * **struct [MeshLine](structmodel_1_1_mesh_line)** 
    * **struct [MeshNodeIO](structmodel_1_1_mesh_node_i_o)** 
    * **struct [MeshPlane](structmodel_1_1_mesh_plane)** 
    * **struct [MeshRegion](structmodel_1_1_mesh_region)** 
    * **struct [MeshRegionBoundary](structmodel_1_1_mesh_region_boundary)** 
    * **struct [MeshRegionObserver](structmodel_1_1_mesh_region_observer)** 
    * **struct [MeshedDislocationLoop](structmodel_1_1_meshed_dislocation_loop)** 
    * **struct [MicrostructureBase](structmodel_1_1_microstructure_base)** 
    * **struct [MicrostructureContainer](structmodel_1_1_microstructure_container)** 
    * **class [MicrostructureGenerator](classmodel_1_1_microstructure_generator)** 
    * **struct [MicrostructureSpecificationBase](structmodel_1_1_microstructure_specification_base)** 
    * **class [MidPlane](classmodel_1_1_mid_plane)** 
    * **class [ModelMPIbase](classmodel_1_1_model_m_p_ibase)** 
    * **struct [MulticomponentExpander](structmodel_1_1_multicomponent_expander)** 
    * **struct [MulticomponentExpander< 1 >](structmodel_1_1_multicomponent_expander_3_011_01_4)** 
    * **class [NetworkBase](classmodel_1_1_network_base)** 
    * **class [NetworkLink](classmodel_1_1_network_link)** 
    * **struct [NetworkLinkActor](structmodel_1_1_network_link_actor)** 
    * **struct [NetworkLoopActor](structmodel_1_1_network_loop_actor)** 
    * **class [NetworkNode](classmodel_1_1_network_node)** 
    * **struct [NetworkNodeActor](structmodel_1_1_network_node_actor)** 
    * **struct [NodalConnectivity](structmodel_1_1_nodal_connectivity)** 
    * **struct [NoiseTraits](structmodel_1_1_noise_traits)** 
    * **struct [NoiseTraits< 1 >](structmodel_1_1_noise_traits_3_011_01_4)** 
    * **struct [NoiseTraitsBase](structmodel_1_1_noise_traits_base)** 
    * **struct [NonUniformOpen](structmodel_1_1_non_uniform_open)** <br>Class template defining the quadrature rules for determination of quadrature abscissas and weights implemented specifically for discretization of segments with QPs. 
    * **struct [NonUniformOpen< 1, qOrder >](structmodel_1_1_non_uniform_open_3_011_00_01q_order_01_4)** <br>NonUniformOpen<1,N> places quadrature points at the segments such that their density is high near the end points low away from the end points. 
    * **struct [NullFlow](structmodel_1_1_null_flow)** 
    * **class [NullSpaceSolver](classmodel_1_1_null_space_solver)** 
    * **struct [NumericPrecision](structmodel_1_1_numeric_precision)** 
    * **struct [NumericPrecision< double >](structmodel_1_1_numeric_precision_3_01double_01_4)** 
    * **struct [NumericPrecision< float >](structmodel_1_1_numeric_precision_3_01float_01_4)** 
    * **class [OnMaxAxis](classmodel_1_1_on_max_axis)** 
    * **class [ParametricCurve](classmodel_1_1_parametric_curve)** <br>Class template that computes tangent, curvature and torsion of a parametric curve \(\mathbf{r}(u)\) in arbitrary dimension. 
    * **struct [ParticleSystem](structmodel_1_1_particle_system)** <br>Class template that stores _ParticleType objects organized in SpatialCell(s) and computes nearest-neighbor and far-field interactions among them. 
    * **class [ParticleSystemBase](classmodel_1_1_particle_system_base)** 
    * **class [ParticleSystemParallel](classmodel_1_1_particle_system_parallel)** <br>Parallel Version (openMPI + openMP) 
    * **class [ParticleSystemSerial](classmodel_1_1_particle_system_serial)** <br>Serial Version (openMP only) 
    * **struct [PeriodicDipoleDensitySpecification](structmodel_1_1_periodic_dipole_density_specification)** 
    * **class [PeriodicDipoleGenerator](classmodel_1_1_periodic_dipole_generator)** 
    * **struct [PeriodicDipoleIndividualSpecification](structmodel_1_1_periodic_dipole_individual_specification)** 
    * **class [PeriodicGlidePlane](classmodel_1_1_periodic_glide_plane)** 
    * **struct [PeriodicGlidePlaneFactory](structmodel_1_1_periodic_glide_plane_factory)** 
    * **struct [PeriodicLatticeInterpolant](structmodel_1_1_periodic_lattice_interpolant)** 
    * **struct [PeriodicPatchBoundary](structmodel_1_1_periodic_patch_boundary)** 
    * **struct [PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge)** 
    * **class [PeriodicPlaneNode](classmodel_1_1_periodic_plane_node)** 
    * **struct [PeriodicPlanePatch](structmodel_1_1_periodic_plane_patch)** 
    * **struct [PeriodicPlanePatchIO](structmodel_1_1_periodic_plane_patch_i_o)** 
    * **struct [PermutationWithRepetition](structmodel_1_1_permutation_with_repetition)** 
    * **struct [PermutationWithRepetition< 1 >](structmodel_1_1_permutation_with_repetition_3_011_01_4)** 
    * **struct [PermutationWithoutRepetition](structmodel_1_1_permutation_without_repetition)** 
    * **struct [PermutationWithoutRepetition< 1 >](structmodel_1_1_permutation_without_repetition_3_011_01_4)** 
    * **class [PlanarLoopGenerator](classmodel_1_1_planar_loop_generator)** 
    * **struct [PlanarLoopIndividualSpecification](structmodel_1_1_planar_loop_individual_specification)** 
    * **struct [PlanarMeshFace](structmodel_1_1_planar_mesh_face)** 
    * **class [PlanarSplineImplicitization](classmodel_1_1_planar_spline_implicitization)** <br>Class template that determines the implicit equation det \(\left(\mathbf{M}_xX+\mathbf{M}_yY+\mathbf{M}_c\right)=0\) of a planar spline of arbitrary degree and computes intersections with other splines of also arbitrary degree. 
    * **struct [Plane](structmodel_1_1_plane)** 
    * **struct [PlaneLineIntersection](structmodel_1_1_plane_line_intersection)** 
    * **struct [PlanePlaneIntersection](structmodel_1_1_plane_plane_intersection)** 
    * **struct [PlaneSegmentIntersection](structmodel_1_1_plane_segment_intersection)** 
    * **struct [PlanesIntersection](structmodel_1_1_planes_intersection)** 
    * **struct [PointSource](structmodel_1_1_point_source)** <br>A class template that... 
    * **struct [PointSource< Derived, _dim >](structmodel_1_1_point_source_3_01_derived_00_01__dim_01_4)** 
    * **struct [PointSource< Derived, _dim, FieldType, MoreFieldTypes... >](structmodel_1_1_point_source_3_01_derived_00_01__dim_00_01_field_type_00_01_more_field_types_8_8_8_01_4)** 
    * **struct [PolyPoint](structmodel_1_1_poly_point)** 
    * **class [Polycrystal](classmodel_1_1_polycrystal)** 
    * **struct [PolycrystallineMaterialBase](structmodel_1_1_polycrystalline_material_base)** 
    * **struct [Polygon2D](structmodel_1_1_polygon2_d)** 
    * **class [PolyhedronInclusion](classmodel_1_1_polyhedron_inclusion)** 
    * **struct [PolyhedronInclusionEdgeIO](structmodel_1_1_polyhedron_inclusion_edge_i_o)** 
    * **struct [PolyhedronInclusionIO](structmodel_1_1_polyhedron_inclusion_i_o)** 
    * **struct [PolyhedronInclusionIndividualSpecification](structmodel_1_1_polyhedron_inclusion_individual_specification)** 
    * **struct [PolyhedronInclusionNodeIO](structmodel_1_1_polyhedron_inclusion_node_i_o)** 
    * **class [PolyhedronInclusionsGenerator](classmodel_1_1_polyhedron_inclusions_generator)** 
    * **struct [PrismaticLoopDensitySpecification](structmodel_1_1_prismatic_loop_density_specification)** 
    * **class [PrismaticLoopGenerator](classmodel_1_1_prismatic_loop_generator)** 
    * **struct [PrismaticLoopIndividualSpecification](structmodel_1_1_prismatic_loop_individual_specification)** 
    * **struct [Psi_I1](structmodel_1_1_psi___i1)** 
    * **class [PyGlideSolver](classmodel_1_1_py_glide_solver)** 
    * **class [QuadPow](classmodel_1_1_quad_pow)** 
    * **struct [QuadPowDynamic](structmodel_1_1_quad_pow_dynamic)** 
    * **struct [QuadPowDynamic< pOrder, QuadratureRule, qOrder >](structmodel_1_1_quad_pow_dynamic_3_01p_order_00_01_quadrature_rule_00_01q_order_01_4)** 
    * **struct [QuadPowDynamic< pOrder, QuadratureRule, qOrder, otherOrders... >](structmodel_1_1_quad_pow_dynamic_3_01p_order_00_01_quadrature_rule_00_01q_order_00_01other_orders_8_8_8_01_4)** 
    * **struct [Quadrature](structmodel_1_1_quadrature)** <br>A static class template for generating quadrature abcsissas and weights for arbitrary-order and QuadratureRule and dimension. 
    * **struct [QuadratureActor](structmodel_1_1_quadrature_actor)** 
    * **struct [QuadratureDynamic](structmodel_1_1_quadrature_dynamic)** 
    * **struct [QuadratureDynamic< dim, QuadratureRule, order >](structmodel_1_1_quadrature_dynamic_3_01dim_00_01_quadrature_rule_00_01order_01_4)** 
    * **struct [QuadratureDynamic< dim, QuadratureRule, order, otherOrders... >](structmodel_1_1_quadrature_dynamic_3_01dim_00_01_quadrature_rule_00_01order_00_01other_orders_8_8_8_01_4)** 
    * **struct [QuadratureRecursiveRelation](structmodel_1_1_quadrature_recursive_relation)** <br>A static class template for generating quadrature abcsissas and weights for arbitrary-order and rule in dimension 1. 
    * **class [RLLL](classmodel_1_1_r_l_l_l)** 
    * **struct [Rational](classmodel_1_1_rational)** 
    * **struct [RationalLatticeDirection](structmodel_1_1_rational_lattice_direction)** 
    * **class [RationalMatrix](classmodel_1_1_rational_matrix)** 
    * **class [RationalOrthogonalApproximation](classmodel_1_1_rational_orthogonal_approximation)** 
    * **struct [ReciprocalLatticeDirection](structmodel_1_1_reciprocal_lattice_direction)** 
    * **class [ReciprocalLatticeVector](classmodel_1_1_reciprocal_lattice_vector)** 
    * **class [ReciprocalLatticeVector< 3 >](classmodel_1_1_reciprocal_lattice_vector_3_013_01_4)** 
    * **class [ReciprocalLatticeVectorBase](classmodel_1_1_reciprocal_lattice_vector_base)** 
    * **class [SchurComplementSolver](classmodel_1_1_schur_complement_solver)** <br>Solves the system of equations in block-form: 
    * **struct [SecondOrderReaction](structmodel_1_1_second_order_reaction)** 
    * **struct [SecondPhase](structmodel_1_1_second_phase)** 
    * **struct [SegmentSegmentDistance](structmodel_1_1_segment_segment_distance)** 
    * **struct [ShearLoopDensitySpecification](structmodel_1_1_shear_loop_density_specification)** 
    * **class [ShearLoopGenerator](classmodel_1_1_shear_loop_generator)** 
    * **struct [ShearLoopIndividualSpecification](structmodel_1_1_shear_loop_individual_specification)** 
    * **class [Simplex](classmodel_1_1_simplex)** 
    * **class [Simplex< dim, 0 >](classmodel_1_1_simplex_3_01dim_00_010_01_4)** 
    * **class [Simplex< dim, dim >](classmodel_1_1_simplex_3_01dim_00_01dim_01_4)** 
    * **struct [SimplexBase](structmodel_1_1_simplex_base)** 
    * **class [SimplexBndNormal](classmodel_1_1_simplex_bnd_normal)** 
    * **class [SimplexChild](classmodel_1_1_simplex_child)** 
    * **struct [SimplexID](structmodel_1_1_simplex_i_d)** 
    * **struct [SimplexObserver](structmodel_1_1_simplex_observer)** 
    * **struct [SimplexObserverBase](structmodel_1_1_simplex_observer_base)** 
    * **struct [SimplexObserverRecursion](structmodel_1_1_simplex_observer_recursion)** 
    * **struct [SimplexObserverRecursion< dim, 0 >](structmodel_1_1_simplex_observer_recursion_3_01dim_00_010_01_4)** 
    * **struct [SimplexParent](structmodel_1_1_simplex_parent)** 
    * **struct [SimplexReader](structmodel_1_1_simplex_reader)** 
    * **struct [SimplexReader< 3 >](structmodel_1_1_simplex_reader_3_013_01_4)** 
    * **struct [SimplexReaderBase](structmodel_1_1_simplex_reader_base)** 
    * **struct [SimplexTraits](structmodel_1_1_simplex_traits)** 
    * **struct [SimplexTraits< dim, 0 >](structmodel_1_1_simplex_traits_3_01dim_00_010_01_4)** 
    * **struct [SimplexVolume](structmodel_1_1_simplex_volume)** 
    * **struct [SimplexVolume< dim, 0 >](structmodel_1_1_simplex_volume_3_01dim_00_010_01_4)** 
    * **class [SimplicialMesh](classmodel_1_1_simplicial_mesh)** 
    * **struct [SimplicialMeshActor](structmodel_1_1_simplicial_mesh_actor)** 
    * **struct [SingleCrystalBase](structmodel_1_1_single_crystal_base)** 
    * **struct [SingleCrystalSelector](structmodel_1_1_single_crystal_selector)** 
    * **struct [SingleFieldPoint](structmodel_1_1_single_field_point)** 
    * **struct [SingleGlidePlaneActor](structmodel_1_1_single_glide_plane_actor)** 
    * **struct [SingleSourcePoint](structmodel_1_1_single_source_point)** 
    * **struct [SlipSystem](structmodel_1_1_slip_system)** 
    * **class [SlipSystemButton](classmodel_1_1_slip_system_button)** 
    * **struct [SlipSystemTab](structmodel_1_1_slip_system_tab)** 
    * **class [SmithDecomposition](classmodel_1_1_smith_decomposition)** 
    * **class [SmithDecomposition< 1 >](classmodel_1_1_smith_decomposition_3_011_01_4)** 
    * **class [SparseNullSpace](classmodel_1_1_sparse_null_space)** 
    * **class [SphericalInclusion](classmodel_1_1_spherical_inclusion)** 
    * **struct [SphericalInclusionDensitySpecification](structmodel_1_1_spherical_inclusion_density_specification)** 
    * **struct [SphericalInclusionIO](structmodel_1_1_spherical_inclusion_i_o)** 
    * **struct [SphericalInclusionIndividualSpecification](structmodel_1_1_spherical_inclusion_individual_specification)** 
    * **class [SphericalInclusionsGenerator](classmodel_1_1_spherical_inclusions_generator)** 
    * **struct [SplineBase](structmodel_1_1_spline_base)** 
    * **class [SplineNode](classmodel_1_1_spline_node)** 
    * **class [SplineNode< Derived, dim, 0, Hermite >](classmodel_1_1_spline_node_3_01_derived_00_01dim_00_010_00_01_hermite_01_4)** 
    * **class [SplineSegment](classmodel_1_1_spline_segment)** 
    * **class [SplineSegmentBase](classmodel_1_1_spline_segment_base)** 
    * **struct [SplineSegmentBase< dim, 0 >](structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4)** 
    * **struct [SplineSegmentBase< dim, 1 >](structmodel_1_1_spline_segment_base_3_01dim_00_011_01_4)** 
    * **struct [StackingFaultTetrahedraDensitySpecification](structmodel_1_1_stacking_fault_tetrahedra_density_specification)** 
    * **class [StackingFaultTetrahedraGenerator](classmodel_1_1_stacking_fault_tetrahedra_generator)** 
    * **struct [StackingFaultTetrahedraIndividualSpecification](structmodel_1_1_stacking_fault_tetrahedra_individual_specification)** 
    * **struct [StarsAndBars](structmodel_1_1_stars_and_bars)** 
    * **struct [StarsAndBars< 1, 0, 0 >](structmodel_1_1_stars_and_bars_3_011_00_010_00_010_01_4)** 
    * **struct [StarsAndBars< 1, k, j >](structmodel_1_1_stars_and_bars_3_011_00_01k_00_01j_01_4)** 
    * **struct [StarsAndBars< 1, k, k >](structmodel_1_1_stars_and_bars_3_011_00_01k_00_01k_01_4)** 
    * **struct [StarsAndBars< N, 0, 0 >](structmodel_1_1_stars_and_bars_3_01_n_00_010_00_010_01_4)** 
    * **struct [StarsAndBars< N, k, k >](structmodel_1_1_stars_and_bars_3_01_n_00_01k_00_01k_01_4)** 
    * **class [StaticID](classmodel_1_1_static_i_d)** <br>A class template that implements a counter of the number of instances of Derived type that are created at runtime. It also provides a unique increasing static identifier (sID) for each instance. 
    * **struct [StochasticForceGenerator](structmodel_1_1_stochastic_force_generator)** 
    * **struct [StrUtilities](structmodel_1_1_str_utilities)** 
    * **class [StraightDislocationSegment](classmodel_1_1_straight_dislocation_segment)** 
    * **class [StressStraight](classmodel_1_1_stress_straight)** 
    * **struct [StringToScalar](structmodel_1_1_string_to_scalar)** 
    * **struct [StringToScalar< double >](structmodel_1_1_string_to_scalar_3_01double_01_4)** 
    * **struct [StringToScalar< float >](structmodel_1_1_string_to_scalar_3_01float_01_4)** 
    * **struct [StringToScalar< int >](structmodel_1_1_string_to_scalar_3_01int_01_4)** 
    * **struct [StringToScalar< long >](structmodel_1_1_string_to_scalar_3_01long_01_4)** 
    * **struct [StringToScalar< long double >](structmodel_1_1_string_to_scalar_3_01long_01double_01_4)** 
    * **struct [StringToScalar< long long >](structmodel_1_1_string_to_scalar_3_01long_01long_01_4)** 
    * **struct [StringToScalar< unsigned long >](structmodel_1_1_string_to_scalar_3_01unsigned_01long_01_4)** 
    * **struct [StringToScalar< unsigned long long >](structmodel_1_1_string_to_scalar_3_01unsigned_01long_01long_01_4)** 
    * **struct [SubDomain](structmodel_1_1_sub_domain)** 
    * **struct [SubDomain< FiniteElementType, 0 >](structmodel_1_1_sub_domain_3_01_finite_element_type_00_010_01_4)** 
    * **struct [SubDomain< FiniteElementType, 1 >](structmodel_1_1_sub_domain_3_01_finite_element_type_00_011_01_4)** 
    * **class [SutherlandHodgman](classmodel_1_1_sutherland_hodgman)** 
    * **struct [SweepPlane](structmodel_1_1_sweep_plane)** 
    * **struct [SymTensorToVoigt](structmodel_1_1_sym_tensor_to_voigt)** 
    * **struct [SymmetricVoigtTraits](structmodel_1_1_symmetric_voigt_traits)** 
    * **struct [TensorToVoigt](structmodel_1_1_tensor_to_voigt)** 
    * **struct [TestExpression](structmodel_1_1_test_expression)** 
    * **class [TextFileParser](classmodel_1_1_text_file_parser)** 
    * **struct [TransmitSegment](structmodel_1_1_transmit_segment)** 
    * **class [TrialBase](classmodel_1_1_trial_base)** <br>A class template that provides the base for all the expressions involving a [TrialFunction](). The expression-template mechanism is based on the [CRTP]() pattern. 
    * **struct [TrialDef](structmodel_1_1_trial_def)** 
    * **struct [TrialDomainView](structmodel_1_1_trial_domain_view)** 
    * **struct [TrialExpressionBase](structmodel_1_1_trial_expression_base)** <br>A class template that provides the base for all the expressions involving a [TrialFunction](). The expression-template mechanism is based on the [CRTP]() pattern. 
    * **class [TrialFunction](classmodel_1_1_trial_function)** 
    * **class [TrialGrad](classmodel_1_1_trial_grad)** 
    * **struct [TrialProd](structmodel_1_1_trial_prod)** 
    * **struct [TrialProdRows](structmodel_1_1_trial_prod_rows)** 
    * **struct [TrialProdRows< 1, 1, 1 >](structmodel_1_1_trial_prod_rows_3_011_00_011_00_011_01_4)** 
    * **struct [TrialProdRows< 1, 1, rows2 >](structmodel_1_1_trial_prod_rows_3_011_00_011_00_01rows2_01_4)** 
    * **class [TrialSum](classmodel_1_1_trial_sum)** <br>A class template that performs the sum of two [TrialExpressionBase](structmodel_1_1_trial_expression_base). 
    * **class [TriangularMesh](classmodel_1_1_triangular_mesh)** 
    * **struct [TypeTraits](structmodel_1_1_type_traits)** 
    * **struct [TypeTraits< DislocationLoop< dim > >](structmodel_1_1_type_traits_3_01_dislocation_loop_3_01dim_01_4_01_4)** 
    * **struct [TypeTraits< DislocationLoopLink< dim > >](structmodel_1_1_type_traits_3_01_dislocation_loop_link_3_01dim_01_4_01_4)** 
    * **struct [TypeTraits< DislocationLoopNode< dim > >](structmodel_1_1_type_traits_3_01_dislocation_loop_node_3_01dim_01_4_01_4)** 
    * **struct [TypeTraits< DislocationNetwork< dim > >](structmodel_1_1_type_traits_3_01_dislocation_network_3_01dim_01_4_01_4)** 
    * **struct [TypeTraits< DislocationNode< dim > >](structmodel_1_1_type_traits_3_01_dislocation_node_3_01dim_01_4_01_4)** 
    * **struct [TypeTraits< DislocationSegment< dim > >](structmodel_1_1_type_traits_3_01_dislocation_segment_3_01dim_01_4_01_4)** 
    * **struct [TypeTraits< SingleCrystalBase< dim > >](structmodel_1_1_type_traits_3_01_single_crystal_base_3_01dim_01_4_01_4)** 
    * **struct [TypeTraits< TrialFunction< _name, _nComponents, _FiniteElementType > >](structmodel_1_1_type_traits_3_01_trial_function_3_01__name_00_01__n_components_00_01___finite_element_type_01_4_01_4)** 
    * **struct [UniformController](structmodel_1_1_uniform_controller)** 
    * **struct [UniformOpen](structmodel_1_1_uniform_open)** <br>Class template defining the [GaussLegendre](structmodel_1_1_gauss_legendre) rules for determination of quadrature abscissas and weights. 
    * **struct [UniformOpen< 1, qOrder >](structmodel_1_1_uniform_open_3_011_00_01q_order_01_4)** <br>UniformOpen<1,N> places quadrature points at the barycenter of equal subdivisions of size 1/N of the unit interval, that is q_i = 0.5/N + i/N (1=0...N-1) 
    * **struct [UniformOpen< 2, qOrder >](structmodel_1_1_uniform_open_3_012_00_01q_order_01_4)** <br>UniformOpen<2,N> places quadrature points at the barycenter N^2 self-similar subdivisions of the unit triangle. 
    * **struct [UniformPeriodicGrid](structmodel_1_1_uniform_periodic_grid)** 
    * **class [VTKGenerator](classmodel_1_1_v_t_k_generator)** 
    * **class [VTKsegments](classmodel_1_1_v_t_ksegments)** 
    * **struct [Vector2Color](structmodel_1_1_vector2_color)** 
    * **struct [VectorDimTypeSelector](structmodel_1_1_vector_dim_type_selector)** 
    * **struct [VectorDimTypeSelector< 1, qOrder >](structmodel_1_1_vector_dim_type_selector_3_011_00_01q_order_01_4)** 
    * **struct [VoigtTraits](structmodel_1_1_voigt_traits)** 
    * **class [WeakProblem](classmodel_1_1_weak_problem)** 
    * **struct [WeakPtrFactory](structmodel_1_1_weak_ptr_factory)** 
    * **class [reverse_range](classmodel_1_1reverse__range)** 
* **namespace [modelibPy11](namespacemodelib_py11)** 
* **namespace [modlibUtils](namespacemodlib_utils)** 
    * **class [AUX](classmodlib_utils_1_1_a_u_x)** 
    * **class [EVL](classmodlib_utils_1_1_e_v_l)** 
    * **class [PolyCrystalFile](classmodlib_utils_1_1_poly_crystal_file)** 
* **namespace [nn](namespacenn)** 
* **struct [osub](structosub)** 
* **struct [otri](structotri)** 
* **namespace [plotLoops](namespaceplot_loops)** 
* **struct [splaynode](structsplaynode)** 
* **namespace [std](namespacestd)** <br>STL namespace. 
* **namespace [test](namespacetest)** 
* **struct [triangulateio](structtriangulateio)** 



-------------------------------

Updated on 2026-08-04 at 19:38:14 +0000

</details>

<details>
<summary>Files</summary>





* **file [DD_converter.dox](_d_d__converter_8dox#file-dd-converter.dox)** 
* **file [DD_dipoleGenerator.dox](_d_d__dipole_generator_8dox#file-dd-dipolegenerator.dox)** 
* **file [DD_edge.dox](_d_d__edge_8dox#file-dd-edge.dox)** 
* **file [DD_input.dox](_d_d__input_8dox#file-dd-input.dox)** 
* **file [DD_intro.dox](_d_d__intro_8dox#file-dd-intro.dox)** 
* **file [DD_vertex.dox](_d_d__vertex_8dox#file-dd-vertex.dox)** 
* **file [DD_visualization.dox](_d_d__visualization_8dox#file-dd-visualization.dox)** 
* **file [FEM_intro.dox](_f_e_m__intro_8dox#file-fem-intro.dox)** 
* **file [Home.dox](_home_8dox#file-home.dox)** 
* **file [Installation.dox](_installation_8dox#file-installation.dox)** 
* **file [Mesh_intro.dox](_mesh__intro_8dox#file-mesh-intro.dox)** 
* **file [PIL.dox](_p_i_l_8dox#file-pil.dox)** 
* **file [Quadrature_intro.dox](_quadrature__intro_8dox#file-quadrature-intro.dox)** 
* **file [Tools.dox](_tools_8dox#file-tools.dox)** 
* **file [analyticalSolidSolutionCorrelations.dox](analytical_solid_solution_correlations_8dox#file-analyticalsolidsolutioncorrelations.dox)** 
* **file [dislocationMobility.dox](dislocation_mobility_8dox#file-dislocationmobility.dox)** 
* **dir [dir_e9a19c5726ee244f0e94a5a6566e63c3](dir_e9a19c5726ee244f0e94a5a6566e63c3#dir-dox)** 
    * **dir [DD](dir_aff3464de579804a29578d6208532997#dir-dd)** 
    * **dir [FEM](dir_9979b4129249ce11fc2c99b83354e4cd#dir-fem)** 
    * **dir [Installation](dir_752c2856a7b57cde83852f513a4b2406#dir-installation)** 
    * **dir [Mesh](dir_ec87cf412d8ccea1eeb3627eb4fa01c6#dir-mesh)** 
    * **dir [PIL](dir_f9a0c3f01fe9851b37159c14231554d6#dir-pil)** 
    * **dir [Quadrature](dir_b634d0fe501cae15bdcb744b638085a9#dir-quadrature)** 
    * **dir [Tools](dir_853e9cc866ada37d4aaa8e7e66319459#dir-tools)** 
    * **dir [dir_9f4cddc909819601728af6cdccdeb177](dir_9f4cddc909819601728af6cdccdeb177#dir-external)** 
* **file [gammaSurface.dox](gamma_surface_8dox#file-gammasurface.dox)** 
* **file [generateInputFiles.dox](generate_input_files_8dox#file-generateinputfiles.dox)** 
* **file [hoffman2.dox](hoffman2_8dox#file-hoffman2.dox)** 
* **dir [dir_d44c64559bbebec7f509842c48db8b23](dir_d44c64559bbebec7f509842c48db8b23#dir-include)** 
    * **dir [ClusterDynamics](dir_f9e6aa92fd828bd2581511d30f52999c#dir-clusterdynamics)** 
        * **file [_cluster_dynamics_8h](_cluster_dynamics_8h#file-clusterdynamics.h)** 
        * **file [_cluster_dynamics_f_e_m_8h](_cluster_dynamics_f_e_m_8h#file-clusterdynamicsfem.h)** 
        * **file [_fixed_dirichlet_solver_8h](_fixed_dirichlet_solver_8h#file-fixeddirichletsolver.h)** 
        * **file [_second_order_reaction_8h](_second_order_reaction_8h#file-secondorderreaction.h)** 
    * **dir [DDvtk](dir_4e101f5f163a381dec802d46d34f4054#dir-ddvtk)** 
        * **file [_v_t_ksegments_8h](_v_t_ksegments_8h#file-vtksegments.h)** 
    * **dir [DiscreteCrackMechanics](dir_137ffa05d8fe041c0e71a4ff53351e77#dir-discretecrackmechanics)** 
        * **file [_crack_system_8h](_crack_system_8h#file-cracksystem.h)** 
    * **dir [DislocationDynamics](dir_f066f4a74ef0e57ccfdc9164ec62e237#dir-dislocationdynamics)** 
        * **file [_cross_slip_models_8h](_cross_slip_models_8h#file-crossslipmodels.h)** 
        * **file [_d_dtime_stepper_8h](_d_dtime_stepper_8h#file-ddtimestepper.h)** 
        * **file [_defective_crystal_8h](_defective_crystal_8h#file-defectivecrystal.h)** 
        * **file [_dislocation_climb_solver_factory_8h](_dislocation_climb_solver_factory_8h#file-dislocationclimbsolverfactory.h)** 
        * **file [_dislocation_cross_slip_8h](_dislocation_cross_slip_8h#file-dislocationcrossslip.h)** 
        * **file [_dislocation_dynamics_module_8h](_dislocation_dynamics_module_8h#file-dislocationdynamicsmodule.h)** 
        * **file [_dislocation_glide_solver_factory_8h](_dislocation_glide_solver_factory_8h#file-dislocationglidesolverfactory.h)** 
        * **file [_dislocation_junction_formation_8h](_dislocation_junction_formation_8h#file-dislocationjunctionformation.h)** 
        * **file [_dislocation_loop_8h](_dislocation_loop_8h#file-dislocationloop.h)** 
        * **file [_dislocation_loop_link_8h](_dislocation_loop_link_8h#file-dislocationlooplink.h)** 
        * **file [_dislocation_loop_node_8h](_dislocation_loop_node_8h#file-dislocationloopnode.h)** 
        * **file [_dislocation_network_8h](_dislocation_network_8h#file-dislocationnetwork.h)** 
        * **file [_dislocation_network_remesh_8h](_dislocation_network_remesh_8h#file-dislocationnetworkremesh.h)** 
        * **file [_dislocation_network_traits_8h](_dislocation_network_traits_8h#file-dislocationnetworktraits.h)** 
        * **file [_dislocation_node_8h](_dislocation_node_8h#file-dislocationnode.h)** 
        * **file [_dislocation_node_contraction_8h](_dislocation_node_contraction_8h#file-dislocationnodecontraction.h)** 
        * **file [_dislocation_nucleation_8h](_dislocation_nucleation_8h#file-dislocationnucleation.h)** 
        * **file [_dislocation_quadrature_point_8h](_dislocation_quadrature_point_8h#file-dislocationquadraturepoint.h)** 
        * **file [_dislocation_segment_8h](_dislocation_segment_8h#file-dislocationsegment.h)** 
        * **file [_dislocation_velocity_solver_base_8h](_dislocation_velocity_solver_base_8h#file-dislocationvelocitysolverbase.h)** 
        * **file [_galerkin_climb_solver_8h](_galerkin_climb_solver_8h#file-galerkinclimbsolver.h)** 
        * **file [_galerkin_glide_solver_8h](_galerkin_glide_solver_8h#file-galerkinglidesolver.h)** 
        * **file [_meshed_dislocation_loop_8h](_meshed_dislocation_loop_8h#file-mesheddislocationloop.h)** 
        * **dir [Polycrystals](dir_03e11bc750b2a71cffbebce4111868ea#dir-polycrystals)** 
            * **file [_dissociate_segment_8h](_dissociate_segment_8h#file-dissociatesegment.h)** 
            * **file [_grain_boundary_dissociation_8h](_grain_boundary_dissociation_8h#file-grainboundarydissociation.h)** 
            * **file [_grain_boundary_transmission_8h](_grain_boundary_transmission_8h#file-grainboundarytransmission.h)** 
            * **file [_transmit_segment_8h](_transmit_segment_8h#file-transmitsegment.h)** 
        * **file [_py_glide_solver_8h](_py_glide_solver_8h#file-pyglidesolver.h)** 
        * **file [_simplex_bnd_normal_8h](_simplex_bnd_normal_8h#file-simplexbndnormal.h)** 
    * **dir [DislocationDynamicsBase](dir_91ee6c111b71d95cdac4528cef19ccbc#dir-dislocationdynamicsbase)** 
        * **file [_cluster_dynamics_parameters_8h](_cluster_dynamics_parameters_8h#file-clusterdynamicsparameters.h)** 
        * **file [_dislocation_dynamics_base_8h](_dislocation_dynamics_base_8h#file-dislocationdynamicsbase.h)** 
        * **file [_dislocation_field_base_8h](_dislocation_field_base_8h#file-dislocationfieldbase.h)** 
        * **file [_dislocation_loop_patches_8h](_dislocation_loop_patches_8h#file-dislocationlooppatches.h)** 
        * **file [_elastic_deformation_f_e_m_8h](_elastic_deformation_f_e_m_8h#file-elasticdeformationfem.h)** 
        * **file [_eshelby_inclusion_base_8h](_eshelby_inclusion_base_8h#file-eshelbyinclusionbase.h)** 
        * **file [_inclusion_microstructure_base_8h](_inclusion_microstructure_base_8h#file-inclusionmicrostructurebase.h)** 
        * **file [_microstructure_base_8h](_microstructure_base_8h#file-microstructurebase.h)** 
        * **file [_microstructure_container_8h](_microstructure_container_8h#file-microstructurecontainer.h)** 
        * **file [_polyhedron_inclusion_8h](_polyhedron_inclusion_8h#file-polyhedroninclusion.h)** 
        * **file [_polyhedron_inclusion__yang_8h](_polyhedron_inclusion__yang_8h#file-polyhedroninclusion-yang.h)** 
        * **file [_spherical_inclusion_8h](_spherical_inclusion_8h#file-sphericalinclusion.h)** 
        * **file [_straight_dislocation_segment_8h](_straight_dislocation_segment_8h#file-straightdislocationsegment.h)** 
        * **file [_stress_straight_8h](_stress_straight_8h#file-stressstraight.h)** 
        * **file [_uniform_controller_8h](_uniform_controller_8h#file-uniformcontroller.h)** 
        * **file [_voigt_traits_8h](_voigt_traits_8h#file-voigttraits.h)** 
    * **dir [DislocationDynamicsIO](dir_9e0a4b592f3bef3c82410b93b48d4eed#dir-dislocationdynamicsio)** 
        * **file [_d_daux_i_o_8h](_d_daux_i_o_8h#file-ddauxio.h)** 
        * **file [_d_dbase_i_o_8h](_d_dbase_i_o_8h#file-ddbaseio.h)** 
        * **file [_d_dconfig_i_o_8h](_d_dconfig_i_o_8h#file-ddconfigio.h)** 
        * **file [_d_dtraits_i_o_8h](_d_dtraits_i_o_8h#file-ddtraitsio.h)** 
        * **file [_defective_crystal_parameters_8h](_defective_crystal_parameters_8h#file-defectivecrystalparameters.h)** 
        * **file [_dislocation_injector_8h](_dislocation_injector_8h#file-dislocationinjector.h)** 
        * **file [_dislocation_linking_number_8h](_dislocation_linking_number_8h#file-dislocationlinkingnumber.h)** 
        * **file [_dislocation_loop_i_o_8h](_dislocation_loop_i_o_8h#file-dislocationloopio.h)** 
        * **file [_dislocation_loop_link_i_o_8h](_dislocation_loop_link_i_o_8h#file-dislocationlooplinkio.h)** 
        * **file [_dislocation_loop_node_i_o_8h](_dislocation_loop_node_i_o_8h#file-dislocationloopnodeio.h)** 
        * **file [_dislocation_node_i_o_8h](_dislocation_node_i_o_8h#file-dislocationnodeio.h)** 
        * **file [_dislocation_quadrature_point_i_o_8h](_dislocation_quadrature_point_i_o_8h#file-dislocationquadraturepointio.h)** 
        * **file [_dislocation_segment_i_o_8h](_dislocation_segment_i_o_8h#file-dislocationsegmentio.h)** 
        * **file [_mesh_node_i_o_8h](_mesh_node_i_o_8h#file-meshnodeio.h)** 
        * **file [_polyhedron_inclusion_edge_i_o_8h](_polyhedron_inclusion_edge_i_o_8h#file-polyhedroninclusionedgeio.h)** 
        * **file [_polyhedron_inclusion_i_o_8h](_polyhedron_inclusion_i_o_8h#file-polyhedroninclusionio.h)** 
        * **file [_polyhedron_inclusion_node_i_o_8h](_polyhedron_inclusion_node_i_o_8h#file-polyhedroninclusionnodeio.h)** 
        * **file [_spherical_inclusion_i_o_8h](_spherical_inclusion_i_o_8h#file-sphericalinclusionio.h)** 
    * **dir [DislocationMobilities](dir_1d015dfad8db7448511f9ffd36c8488c#dir-dislocationmobilities)** 
        * **file [_dislocation_mobility_8h](_dislocation_mobility_8h#file-dislocationmobility.h)** 
        * **file [_dislocation_mobility_base_8h](_dislocation_mobility_base_8h#file-dislocationmobilitybase.h)** 
        * **file [_dislocation_mobility_edge_screw_8h](_dislocation_mobility_edge_screw_8h#file-dislocationmobilityedgescrew.h)** 
        * **file [_dislocation_mobility_interpolated_8h](_dislocation_mobility_interpolated_8h#file-dislocationmobilityinterpolated.h)** 
        * **file [_dislocation_mobility_kink_pair_8h](_dislocation_mobility_kink_pair_8h#file-dislocationmobilitykinkpair.h)** 
        * **file [_dislocation_mobility_py_8h](_dislocation_mobility_py_8h#file-dislocationmobilitypy.h)** 
        * **file [_dislocation_mobility_selector_8h](_dislocation_mobility_selector_8h#file-dislocationmobilityselector.h)** 
        * **file [_dislocation_mobility_viscous_drag_8h](_dislocation_mobility_viscous_drag_8h#file-dislocationmobilityviscousdrag.h)** 
        * **file [_grain_boundary_mobility_8h](_grain_boundary_mobility_8h#file-grainboundarymobility.h)** 
    * **dir [ElasticDeformation](dir_dd23265911aca03ceb776e5b4611a87b#dir-elasticdeformation)** 
        * **file [_elastic_deformation_8h](_elastic_deformation_8h#file-elasticdeformation.h)** 
    * **dir [FEM](dir_7eb4ac807cc754d18b1586ab73c0097d#dir-fem)** 
        * **file [_at_point_8h](_at_point_8h#file-atpoint.h)** 
        * **file [_at_xmax_8h](_at_xmax_8h#file-atxmax.h)** 
        * **file [_at_xmin_8h](_at_xmin_8h#file-atxmin.h)** 
        * **file [_axis_rotation_8h](_axis_rotation_8h#file-axisrotation.h)** 
        * **file [_bilinear_form_8h](_bilinear_form_8h#file-bilinearform.h)** 
        * **file [_bilinear_weak_expression_8h](_bilinear_weak_expression_8h#file-bilinearweakexpression.h)** 
        * **file [_bilinear_weak_form_8h](_bilinear_weak_form_8h#file-bilinearweakform.h)** 
        * **file [_bilinear_weak_sum_8h](_bilinear_weak_sum_8h#file-bilinearweaksum.h)** 
        * **file [_boundary_intersection_8h](_boundary_intersection_8h#file-boundaryintersection.h)** 
        * **file [_constant_8h](_constant_8h#file-constant.h)** 
        * **file [_dirichlet_condition_8h](_dirichlet_condition_8h#file-dirichletcondition.h)** 
        * **file [_discontinuous_lagrange_element_8h](_discontinuous_lagrange_element_8h#file-discontinuouslagrangeelement.h)** 
        * **file [_entire_domain_8h](_entire_domain_8h#file-entiredomain.h)** 
        * **file [_eval_expression_8h](_eval_expression_8h#file-evalexpression.h)** 
        * **file [_eval_function_8h](_eval_function_8h#file-evalfunction.h)** 
        * **file [_expression_ref_8h](_expression_ref_8h#file-expressionref.h)** 
        * **file [_external_and_internal_boundary_8h](_external_and_internal_boundary_8h#file-externalandinternalboundary.h)** 
        * **file [_external_boundary_8h](_external_boundary_8h#file-externalboundary.h)** 
        * **file [_f_e_mbase_evaluation_8h](_f_e_mbase_evaluation_8h#file-fembaseevaluation.h)** 
        * **file [_f_e_mdomain_evaluation_8h](_f_e_mdomain_evaluation_8h#file-femdomainevaluation.h)** 
        * **file [_f_e_mface_evaluation_8h](_f_e_mface_evaluation_8h#file-femfaceevaluation.h)** 
        * **file [_f_e_mnode_evaluation_8h](_f_e_mnode_evaluation_8h#file-femnodeevaluation.h)** 
        * **file [_finite_element_8h](_finite_element_8h#file-finiteelement.h)** 
        * **file [_fix_8h](_fix_8h#file-fix.h)** 
        * **file [_integration_domain_8h](_integration_domain_8h#file-integrationdomain.h)** 
        * **file [_integration_list_8h](_integration_list_8h#file-integrationlist.h)** 
        * **file [_isoparametric_mapping_8h](_isoparametric_mapping_8h#file-isoparametricmapping.h)** 
        * **file [_j_g_nselector_8h](_j_g_nselector_8h#file-jgnselector.h)** 
        * **file [_lagrange_element_8h](_lagrange_element_8h#file-lagrangeelement.h)** 
        * **file [_lagrange_node_8h](_lagrange_node_8h#file-lagrangenode.h)** 
        * **file [_linear_constraint___f_i_x_m_e_8h](_linear_constraint___f_i_x_m_e_8h#file-linearconstraint-fixme.h)** 
        * **file [_linear_form_8h](_linear_form_8h#file-linearform.h)** 
        * **file [_linear_weak_assembler_8h](_linear_weak_assembler_8h#file-linearweakassembler.h)** 
        * **file [_linear_weak_diff_8h](_linear_weak_diff_8h#file-linearweakdiff.h)** 
        * **file [_linear_weak_expression_8h](_linear_weak_expression_8h#file-linearweakexpression.h)** 
        * **file [_linear_weak_form_8h](_linear_weak_form_8h#file-linearweakform.h)** 
        * **file [_linear_weak_list_8h](_linear_weak_list_8h#file-linearweaklist.h)** 
        * **file [_linear_weak_sum_8h](_linear_weak_sum_8h#file-linearweaksum.h)** 
        * **file [_lower_corner_8h](_lower_corner_8h#file-lowercorner.h)** 
        * **file [_mid_plane_8h](_mid_plane_8h#file-midplane.h)** 
        * **file [_multicomponent_expander_8h](_multicomponent_expander_8h#file-multicomponentexpander.h)** 
        * **file [_on_max_axis_8h](_on_max_axis_8h#file-onmaxaxis.h)** 
        * **file [_sub_domain_8h](_sub_domain_8h#file-subdomain.h)** 
        * **file [_sym_tensor_to_voigt_8h](_sym_tensor_to_voigt_8h#file-symtensortovoigt.h)** 
        * **file [_tensor_to_voigt_8h](_tensor_to_voigt_8h#file-tensortovoigt.h)** 
        * **file [_test_expression_8h](_test_expression_8h#file-testexpression.h)** 
        * **file [_trial_base_8h](_trial_base_8h#file-trialbase.h)** 
        * **file [_trial_def_8h](_trial_def_8h#file-trialdef.h)** 
        * **file [_trial_domain_view_8h](_trial_domain_view_8h#file-trialdomainview.h)** 
        * **file [_trial_expression_base_8h](_trial_expression_base_8h#file-trialexpressionbase.h)** 
        * **file [_trial_function_8h](_trial_function_8h#file-trialfunction.h)** 
        * **file [_trial_function_traits_8h](_trial_function_traits_8h#file-trialfunctiontraits.h)** 
        * **file [_trial_grad_8h](_trial_grad_8h#file-trialgrad.h)** 
        * **file [_trial_prod_8h](_trial_prod_8h#file-trialprod.h)** 
        * **file [_trial_sum_8h](_trial_sum_8h#file-trialsum.h)** 
        * **file [_weak_problem_8h](_weak_problem_8h#file-weakproblem.h)** 
    * **dir [Geometry](dir_e5d471f994553c4d62f75de3eec3a008#dir-geometry)** 
        * **file [_catmull_rom_8h](_catmull_rom_8h#file-catmullrom.h)** 
        * **file [_catmull_rom_spline_segment_8h](_catmull_rom_spline_segment_8h#file-catmullromsplinesegment.h)** 
        * **file [_coeff2_hermite_8h](_coeff2_hermite_8h#file-coeff2hermite.h)** 
        * **file [_convex_hull_8h](_convex_hull_8h#file-convexhull.h)** 
        * **file [_finite_line_segment_8h](_finite_line_segment_8h#file-finitelinesegment.h)** 
        * **file [_hermite_8h](_hermite_8h#file-hermite.h)** 
        * **file [_line_8h](_line_8h#file-line.h)** 
        * **file [_line_line_intersection_8h](_line_line_intersection_8h#file-linelineintersection.h)** 
        * **file [_line_segment_intersection_8h](_line_segment_intersection_8h#file-linesegmentintersection.h)** 
        * **file [_line_simplex_intersection_8h](_line_simplex_intersection_8h#file-linesimplexintersection.h)** 
        * **file [_parametric_curve_8h](_parametric_curve_8h#file-parametriccurve.h)** 
        * **file [_planar_spline_implicitization_8h](_planar_spline_implicitization_8h#file-planarsplineimplicitization.h)** 
        * **file [_plane_8h](_plane_8h#file-plane.h)** 
        * **file [_plane_line_intersection_8h](_plane_line_intersection_8h#file-planelineintersection.h)** 
        * **file [_plane_plane_intersection_8h](_plane_plane_intersection_8h#file-planeplaneintersection.h)** 
        * **file [_plane_segment_intersection_8h](_plane_segment_intersection_8h#file-planesegmentintersection.h)** 
        * **file [_planes_intersection_8h](_planes_intersection_8h#file-planesintersection.h)** 
        * **file [_polygon2_d_8h](_polygon2_d_8h#file-polygon2d.h)** 
        * **file [_segment_segment_distance_8h](_segment_segment_distance_8h#file-segmentsegmentdistance.h)** 
        * **file [_spline_base_8h](_spline_base_8h#file-splinebase.h)** 
        * **file [_spline_node_8h](_spline_node_8h#file-splinenode.h)** 
        * **file [_spline_segment_8h](_spline_segment_8h#file-splinesegment.h)** 
        * **file [_spline_segment_base_8h](_spline_segment_base_8h#file-splinesegmentbase.h)** 
        * **file [_sutherland_hodgman_8h](_sutherland_hodgman_8h#file-sutherlandhodgman.h)** 
        * **file [_sweep_plane_8h](_sweep_plane_8h#file-sweepplane.h)** 
    * **dir [GlidePlanes](dir_7f2d424a0be9ec7b7f8c1b862e8bad4e#dir-glideplanes)** 
        * **file [_analytical_solid_solution_noise_8h](_analytical_solid_solution_noise_8h#file-analyticalsolidsolutionnoise.h)** 
        * **file [_glide_plane_8h](_glide_plane_8h#file-glideplane.h)** 
        * **file [_glide_plane_base_8h](_glide_plane_base_8h#file-glideplanebase.h)** 
        * **file [_glide_plane_factory_8h](_glide_plane_factory_8h#file-glideplanefactory.h)** 
        * **file [_glide_plane_key_8h](_glide_plane_key_8h#file-glideplanekey.h)** 
        * **file [_glide_plane_module_8h](_glide_plane_module_8h#file-glideplanemodule.h)** 
        * **file [_glide_plane_noise_8h](_glide_plane_noise_8h#file-glideplanenoise.h)** 
        * **file [_glide_plane_noise_base_8h](_glide_plane_noise_base_8h#file-glideplanenoisebase.h)** 
        * **file [_m_d_solid_solution_noise_8h](_m_d_solid_solution_noise_8h#file-mdsolidsolutionnoise.h)** 
        * **file [_m_d_stacking_fault_noise_8h](_m_d_stacking_fault_noise_8h#file-mdstackingfaultnoise.h)** 
        * **file [_noise_traits_8h](_noise_traits_8h#file-noisetraits.h)** 
        * **file [_periodic_glide_plane_8h](_periodic_glide_plane_8h#file-periodicglideplane.h)** 
        * **file [_periodic_glide_plane_factory_8h](_periodic_glide_plane_factory_8h#file-periodicglideplanefactory.h)** 
        * **file [_periodic_glide_plane___n_e_w_8h](_periodic_glide_plane___n_e_w_8h#file-periodicglideplane-new.h)** 
    * **dir [IO](dir_cab52edb0a880aba27eada31817ee90d#dir-io)** 
        * **file [_binary_file_reader_8h](_binary_file_reader_8h#file-binaryfilereader.h)** 
        * **file [_i_dreader_8h](_i_dreader_8h#file-idreader.h)** 
        * **file [_str_utilities_8h](_str_utilities_8h#file-strutilities.h)** 
        * **file [_text_file_parser_8h](_text_file_parser_8h#file-textfileparser.h)** 
    * **dir [InclusionMicrostructure](dir_92c9d2f182d0690d72e5d40acc252c1a#dir-inclusionmicrostructure)** 
        * **file [_inclusion_microstructure_8h](_inclusion_microstructure_8h#file-inclusionmicrostructure.h)** 
    * **dir [Lattices](dir_89e5397bdce17fdc5442f582c343c5dc#dir-lattices)** 
        * **file [_c_s_l_8h](_c_s_l_8h#file-csl.h)** 
        * **file [_d_s_c_l_8h](_d_s_c_l_8h#file-dscl.h)** 
        * **file [_lattice_g_c_d_8h](_lattice_g_c_d_8h#file-latticegcd.h)** 
        * **file [_lattice_line_8h](_lattice_line_8h#file-latticeline.h)** 
        * **file [_lattice_transition_matrix_8h](_lattice_transition_matrix_8h#file-latticetransitionmatrix.h)** 
        * **file [_lattices_2_l_l_l_8h](_lattices_2_l_l_l_8h#file-lattices/lll.h)** 
        * **file [_lattices_2_lattice_8h](_lattices_2_lattice_8h#file-lattices/lattice.h)** 
        * **file [_lattices_2_lattice_direction_8h](_lattices_2_lattice_direction_8h#file-lattices/latticedirection.h)** 
        * **file [_lattices_2_lattice_module_8h](_lattices_2_lattice_module_8h#file-lattices/latticemodule.h)** 
        * **file [_lattices_2_lattice_plane_8h](_lattices_2_lattice_plane_8h#file-lattices/latticeplane.h)** 
        * **file [_lattices_2_lattice_vector_8h](_lattices_2_lattice_vector_8h#file-lattices/latticevector.h)** 
        * **file [_lattices_2_periodic_lattice_interpolant_8h](_lattices_2_periodic_lattice_interpolant_8h#file-lattices/periodiclatticeinterpolant.h)** 
        * **file [_lattices_2_r_l_l_l_8h](_lattices_2_r_l_l_l_8h#file-lattices/rlll.h)** 
        * **file [_lattices_2_rational_lattice_direction_8h](_lattices_2_rational_lattice_direction_8h#file-lattices/rationallatticedirection.h)** 
        * **file [_lattices_2_rational_matrix_8h](_lattices_2_rational_matrix_8h#file-lattices/rationalmatrix.h)** 
        * **file [_lattices_2_reciprocal_lattice_direction_8h](_lattices_2_reciprocal_lattice_direction_8h#file-lattices/reciprocallatticedirection.h)** 
        * **file [_lattices_2_reciprocal_lattice_vector_8h](_lattices_2_reciprocal_lattice_vector_8h#file-lattices/reciprocallatticevector.h)** 
        * **file [_rational_orthogonal_approximation_8h](_rational_orthogonal_approximation_8h#file-rationalorthogonalapproximation.h)** 
    * **dir [Lattices_NEW](dir_8826a0873beb7f34dea89e61cd92addf#dir-lattices-new)** 
        * **file [_bi_crystal_8h](_bi_crystal_8h#file-bicrystal.h)** 
        * **file [_lattice_core_8h](_lattice_core_8h#file-latticecore.h)** 
        * **file [_lattice_plane_base_8h](_lattice_plane_base_8h#file-latticeplanebase.h)** 
        * **file [_lattices___n_e_w_2_l_l_l_8h](_lattices___n_e_w_2_l_l_l_8h#file-lattices-new/lll.h)** 
        * **file [_lattices___n_e_w_2_lattice_8h](_lattices___n_e_w_2_lattice_8h#file-lattices-new/lattice.h)** 
        * **file [_lattices___n_e_w_2_lattice_direction_8h](_lattices___n_e_w_2_lattice_direction_8h#file-lattices-new/latticedirection.h)** 
        * **file [_lattices___n_e_w_2_lattice_module_8h](_lattices___n_e_w_2_lattice_module_8h#file-lattices-new/latticemodule.h)** 
        * **file [_lattices___n_e_w_2_lattice_plane_8h](_lattices___n_e_w_2_lattice_plane_8h#file-lattices-new/latticeplane.h)** 
        * **file [_lattices___n_e_w_2_lattice_vector_8h](_lattices___n_e_w_2_lattice_vector_8h#file-lattices-new/latticevector.h)** 
        * **file [_lattices___n_e_w_2_periodic_lattice_interpolant_8h](_lattices___n_e_w_2_periodic_lattice_interpolant_8h#file-lattices-new/periodiclatticeinterpolant.h)** 
        * **file [_lattices___n_e_w_2_r_l_l_l_8h](_lattices___n_e_w_2_r_l_l_l_8h#file-lattices-new/rlll.h)** 
        * **file [_lattices___n_e_w_2_rational_lattice_direction_8h](_lattices___n_e_w_2_rational_lattice_direction_8h#file-lattices-new/rationallatticedirection.h)** 
        * **file [_lattices___n_e_w_2_rational_matrix_8h](_lattices___n_e_w_2_rational_matrix_8h#file-lattices-new/rationalmatrix.h)** 
        * **file [_lattices___n_e_w_2_reciprocal_lattice_direction_8h](_lattices___n_e_w_2_reciprocal_lattice_direction_8h#file-lattices-new/reciprocallatticedirection.h)** 
        * **file [_lattices___n_e_w_2_reciprocal_lattice_vector_8h](_lattices___n_e_w_2_reciprocal_lattice_vector_8h#file-lattices-new/reciprocallatticevector.h)** 
    * **dir [LoopNetwork](dir_13e572dcb7c96e523af1c6c1c278e76f#dir-loopnetwork)** 
        * **file [_loop_8h](_loop_8h#file-loop.h)** 
        * **file [_loop_link_8h](_loop_link_8h#file-looplink.h)** 
        * **file [_loop_network_8h](_loop_network_8h#file-loopnetwork.h)** 
        * **file [_loop_node_8h](_loop_node_8h#file-loopnode.h)** 
        * **file [_network_base_8h](_network_base_8h#file-networkbase.h)** 
        * **file [_network_link_8h](_network_link_8h#file-networklink.h)** 
        * **file [_network_node_8h](_network_node_8h#file-networknode.h)** 
    * **dir [MPI](dir_d922a0326d36da6f7bdf838ef7740658#dir-mpi)** 
        * **file [_l_p_tpartitioner_8h](_l_p_tpartitioner_8h#file-lptpartitioner.h)** 
        * **file [_m_p_icout_8h](_m_p_icout_8h#file-mpicout.h)** 
        * **file [_model_m_p_ibase_8h](_model_m_p_ibase_8h#file-modelmpibase.h)** 
    * **dir [Math](dir_6169d17290d9404be5262c21e04fa2c7#dir-math)** 
        * **file [_best_rational_approximation_8h](_best_rational_approximation_8h#file-bestrationalapproximation.h)** 
        * **file [_c_t_m_8h](_c_t_m_8h#file-ctm.h)** 
        * **file [_combination_with_repetition_8h](_combination_with_repetition_8h#file-combinationwithrepetition.h)** 
        * **file [_combination_without_repetition_8h](_combination_without_repetition_8h#file-combinationwithoutrepetition.h)** 
        * **file [_diophantine_solver_8h](_diophantine_solver_8h#file-diophantinesolver.h)** 
        * **file [_fourier_interpolant_8h](_fourier_interpolant_8h#file-fourierinterpolant.h)** 
        * **file [_gram_matrix_8h](_gram_matrix_8h#file-grammatrix.h)** 
        * **file [_gram_schmidt_8h](_gram_schmidt_8h#file-gramschmidt.h)** 
        * **file [_integer_math_8h](_integer_math_8h#file-integermath.h)** 
        * **file [_interpolant_base_8h](_interpolant_base_8h#file-interpolantbase.h)** 
        * **file [_lagrange_interpolant_8h](_lagrange_interpolant_8h#file-lagrangeinterpolant.h)** 
        * **file [_linear_interpolant_8h](_linear_interpolant_8h#file-linearinterpolant.h)** 
        * **file [_matrix_companion_8h](_matrix_companion_8h#file-matrixcompanion.h)** 
        * **file [_null_space_solver_8h](_null_space_solver_8h#file-nullspacesolver.h)** 
        * **file [_permutation_with_repetition_8h](_permutation_with_repetition_8h#file-permutationwithrepetition.h)** 
        * **file [_permutation_without_repetition_8h](_permutation_without_repetition_8h#file-permutationwithoutrepetition.h)** 
        * **file [_rational_8h](_rational_8h#file-rational.h)** 
        * **file [_rational___n_e_w_8h](_rational___n_e_w_8h#file-rational-new.h)** 
        * **file [_schur_complement_solver_8h](_schur_complement_solver_8h#file-schurcomplementsolver.h)** 
        * **file [_smith_decomposition_8h](_smith_decomposition_8h#file-smithdecomposition.h)** 
        * **file [_sparse_null_space_8h](_sparse_null_space_8h#file-sparsenullspace.h)** 
        * **file [_stars_and_bars_8h](_stars_and_bars_8h#file-starsandbars.h)** 
        * **file [_uniform_periodic_grid_8h](_uniform_periodic_grid_8h#file-uniformperiodicgrid.h)** 
    * **dir [Mesh](dir_ef2efa1e01876b45d04ebcf83b12b00e#dir-mesh)** 
        * **file [_barycentric_traits_8h](_barycentric_traits_8h#file-barycentrictraits.h)** 
        * **file [_boundary_simplex_8h](_boundary_simplex_8h#file-boundarysimplex.h)** 
        * **file [_gmsh_reader_8h](_gmsh_reader_8h#file-gmshreader.h)** 
        * **file [_mesh_boundary_segment_8h](_mesh_boundary_segment_8h#file-meshboundarysegment.h)** 
        * **file [_mesh_line_8h](_mesh_line_8h#file-meshline.h)** 
        * **file [_mesh_module_8h](_mesh_module_8h#file-meshmodule.h)** 
        * **file [_mesh_plane_8h](_mesh_plane_8h#file-meshplane.h)** 
        * **file [_mesh_region_8h](_mesh_region_8h#file-meshregion.h)** 
        * **file [_mesh_region_boundary_8h](_mesh_region_boundary_8h#file-meshregionboundary.h)** 
        * **file [_mesh_region_observer_8h](_mesh_region_observer_8h#file-meshregionobserver.h)** 
        * **file [_planar_mesh_face_8h](_planar_mesh_face_8h#file-planarmeshface.h)** 
        * **file [_simplex_8h](_simplex_8h#file-simplex.h)** 
        * **file [_simplex_base_8h](_simplex_base_8h#file-simplexbase.h)** 
        * **file [_simplex_child_8h](_simplex_child_8h#file-simplexchild.h)** 
        * **file [_simplex_observer_8h](_simplex_observer_8h#file-simplexobserver.h)** 
        * **file [_simplex_parent_8h](_simplex_parent_8h#file-simplexparent.h)** 
        * **file [_simplex_reader_8h](_simplex_reader_8h#file-simplexreader.h)** 
        * **file [_simplex_traits_8h](_simplex_traits_8h#file-simplextraits.h)** 
        * **file [_simplex_volume_8h](_simplex_volume_8h#file-simplexvolume.h)** 
        * **file [_simplicial_mesh_8h](_simplicial_mesh_8h#file-simplicialmesh.h)** 
        * **file [_triangular_mesh_8h](_triangular_mesh_8h#file-triangularmesh.h)** 
        * **file [triangle_8h](triangle_8h#file-triangle.h)** 
    * **dir [MicrostructureGeneration](dir_5111a85f9106ed7d8c1a64b0d9e87b4f#dir-microstructuregeneration)** 
        * **file [_circular_crack_generator_8h](_circular_crack_generator_8h#file-circularcrackgenerator.h)** 
        * **file [_circular_crack_individual_specification_8h](_circular_crack_individual_specification_8h#file-circularcrackindividualspecification.h)** 
        * **file [_crack_mesh_generator_8h](_crack_mesh_generator_8h#file-crackmeshgenerator.h)** 
        * **file [_crack_mesh_individual_specification_8h](_crack_mesh_individual_specification_8h#file-crackmeshindividualspecification.h)** 
        * **file [_frank_loops_density_specification_8h](_frank_loops_density_specification_8h#file-frankloopsdensityspecification.h)** 
        * **file [_frank_loops_generator_8h](_frank_loops_generator_8h#file-frankloopsgenerator.h)** 
        * **file [_frank_loops_individual_specification_8h](_frank_loops_individual_specification_8h#file-frankloopsindividualspecification.h)** 
        * **file [_microstructure_generator_8h](_microstructure_generator_8h#file-microstructuregenerator.h)** 
        * **file [_microstructure_specification_base_8h](_microstructure_specification_base_8h#file-microstructurespecificationbase.h)** 
        * **file [_periodic_dipole_density_specification_8h](_periodic_dipole_density_specification_8h#file-periodicdipoledensityspecification.h)** 
        * **file [_periodic_dipole_generator_8h](_periodic_dipole_generator_8h#file-periodicdipolegenerator.h)** 
        * **file [_periodic_dipole_individual_specification_8h](_periodic_dipole_individual_specification_8h#file-periodicdipoleindividualspecification.h)** 
        * **file [_planar_loop_generator_8h](_planar_loop_generator_8h#file-planarloopgenerator.h)** 
        * **file [_planar_loop_individual_specification_8h](_planar_loop_individual_specification_8h#file-planarloopindividualspecification.h)** 
        * **file [_polyhedron_inclusion_individual_specification_8h](_polyhedron_inclusion_individual_specification_8h#file-polyhedroninclusionindividualspecification.h)** 
        * **file [_polyhedron_inclusions_generator_8h](_polyhedron_inclusions_generator_8h#file-polyhedroninclusionsgenerator.h)** 
        * **file [_prismatic_loop_density_specification_8h](_prismatic_loop_density_specification_8h#file-prismaticloopdensityspecification.h)** 
        * **file [_prismatic_loop_generator_8h](_prismatic_loop_generator_8h#file-prismaticloopgenerator.h)** 
        * **file [_prismatic_loop_individual_specification_8h](_prismatic_loop_individual_specification_8h#file-prismaticloopindividualspecification.h)** 
        * **file [_shear_loop_density_specification_8h](_shear_loop_density_specification_8h#file-shearloopdensityspecification.h)** 
        * **file [_shear_loop_generator_8h](_shear_loop_generator_8h#file-shearloopgenerator.h)** 
        * **file [_shear_loop_individual_specification_8h](_shear_loop_individual_specification_8h#file-shearloopindividualspecification.h)** 
        * **file [_spherical_inclusion_density_specification_8h](_spherical_inclusion_density_specification_8h#file-sphericalinclusiondensityspecification.h)** 
        * **file [_spherical_inclusion_individual_specification_8h](_spherical_inclusion_individual_specification_8h#file-sphericalinclusionindividualspecification.h)** 
        * **file [_spherical_inclusions_generator_8h](_spherical_inclusions_generator_8h#file-sphericalinclusionsgenerator.h)** 
        * **file [_stacking_fault_tetrahedra_density_specification_8h](_stacking_fault_tetrahedra_density_specification_8h#file-stackingfaulttetrahedradensityspecification.h)** 
        * **file [_stacking_fault_tetrahedra_generator_8h](_stacking_fault_tetrahedra_generator_8h#file-stackingfaulttetrahedragenerator.h)** 
        * **file [_stacking_fault_tetrahedra_individual_specification_8h](_stacking_fault_tetrahedra_individual_specification_8h#file-stackingfaulttetrahedraindividualspecification.h)** 
        * **file [_v_t_k_generator_8h](_v_t_k_generator_8h#file-vtkgenerator.h)** 
    * **dir [ParticleInteraction](dir_1f1bf77067deae649d6486d025ff88b0#dir-particleinteraction)** 
        * **file [_field_base_8h](_field_base_8h#file-fieldbase.h)** 
        * **file [_field_point_8h](_field_point_8h#file-fieldpoint.h)** 
        * **file [_field_point_base_8h](_field_point_base_8h#file-fieldpointbase.h)** 
        * **file [_particle_system_8h](_particle_system_8h#file-particlesystem.h)** 
        * **file [_particle_system_base_8h](_particle_system_base_8h#file-particlesystembase.h)** 
        * **file [_particle_system_parallel_8h](_particle_system_parallel_8h#file-particlesystemparallel.h)** 
        * **file [_particle_system_serial_8h](_particle_system_serial_8h#file-particlesystemserial.h)** 
        * **file [_point_source_8h](_point_source_8h#file-pointsource.h)** 
        * **file [_single_field_point_8h](_single_field_point_8h#file-singlefieldpoint.h)** 
        * **file [_single_source_point_8h](_single_source_point_8h#file-singlesourcepoint.h)** 
    * **dir [PolycrystallineMaterials](dir_0328bd47ac5468b1ca7bb7d086440048#dir-polycrystallinematerials)** 
        * **file [_b_c_clattice_8h](_b_c_clattice_8h#file-bcclattice.h)** 
        * **file [_cubic_fluorite_crystal_8h](_cubic_fluorite_crystal_8h#file-cubicfluoritecrystal.h)** 
        * **file [_f_c_clattice_8h](_f_c_clattice_8h#file-fcclattice.h)** 
        * **file [_gamma_surface_8h](_gamma_surface_8h#file-gammasurface.h)** 
        * **file [_grain_8h](_grain_8h#file-grain.h)** 
        * **file [_grain_boundary_8h](_grain_boundary_8h#file-grainboundary.h)** 
        * **file [_h_e_xlattice_8h](_h_e_xlattice_8h#file-hexlattice.h)** 
        * **file [_material_symmetry_8h](_material_symmetry_8h#file-materialsymmetry.h)** 
        * **file [_polycrystal_8h](_polycrystal_8h#file-polycrystal.h)** 
        * **file [_polycrystalline_material_base_8h](_polycrystalline_material_base_8h#file-polycrystallinematerialbase.h)** 
        * **file [_second_phase_8h](_second_phase_8h#file-secondphase.h)** 
        * **file [_single_crystal_base_8h](_single_crystal_base_8h#file-singlecrystalbase.h)** 
        * **file [_single_crystal_traits_8h](_single_crystal_traits_8h#file-singlecrystaltraits.h)** 
        * **file [_slip_system_8h](_slip_system_8h#file-slipsystem.h)** 
    * **dir [Quadrature](dir_ce2341c84c7724826b3fdc2aa08cd2fe#dir-quadrature)** 
        * **file [_gauss_legendre_8h](_gauss_legendre_8h#file-gausslegendre.h)** 
        * **file [_gauss_legendre_recursive_relation_8h](_gauss_legendre_recursive_relation_8h#file-gausslegendrerecursiverelation.h)** 
        * **file [_gauss_legendre__1__1_8h](_gauss_legendre__1__1_8h#file-gausslegendre-1-1.h)** 
        * **file [_gauss_legendre__1__10_8h](_gauss_legendre__1__10_8h#file-gausslegendre-1-10.h)** 
        * **file [_gauss_legendre__1__1024_8h](_gauss_legendre__1__1024_8h#file-gausslegendre-1-1024.h)** 
        * **file [_gauss_legendre__1__112_8h](_gauss_legendre__1__112_8h#file-gausslegendre-1-112.h)** 
        * **file [_gauss_legendre__1__12_8h](_gauss_legendre__1__12_8h#file-gausslegendre-1-12.h)** 
        * **file [_gauss_legendre__1__128_8h](_gauss_legendre__1__128_8h#file-gausslegendre-1-128.h)** 
        * **file [_gauss_legendre__1__1280_8h](_gauss_legendre__1__1280_8h#file-gausslegendre-1-1280.h)** 
        * **file [_gauss_legendre__1__14_8h](_gauss_legendre__1__14_8h#file-gausslegendre-1-14.h)** 
        * **file [_gauss_legendre__1__1536_8h](_gauss_legendre__1__1536_8h#file-gausslegendre-1-1536.h)** 
        * **file [_gauss_legendre__1__16_8h](_gauss_legendre__1__16_8h#file-gausslegendre-1-16.h)** 
        * **file [_gauss_legendre__1__160_8h](_gauss_legendre__1__160_8h#file-gausslegendre-1-160.h)** 
        * **file [_gauss_legendre__1__1792_8h](_gauss_legendre__1__1792_8h#file-gausslegendre-1-1792.h)** 
        * **file [_gauss_legendre__1__192_8h](_gauss_legendre__1__192_8h#file-gausslegendre-1-192.h)** 
        * **file [_gauss_legendre__1__2_8h](_gauss_legendre__1__2_8h#file-gausslegendre-1-2.h)** 
        * **file [_gauss_legendre__1__20_8h](_gauss_legendre__1__20_8h#file-gausslegendre-1-20.h)** 
        * **file [_gauss_legendre__1__2048_8h](_gauss_legendre__1__2048_8h#file-gausslegendre-1-2048.h)** 
        * **file [_gauss_legendre__1__224_8h](_gauss_legendre__1__224_8h#file-gausslegendre-1-224.h)** 
        * **file [_gauss_legendre__1__24_8h](_gauss_legendre__1__24_8h#file-gausslegendre-1-24.h)** 
        * **file [_gauss_legendre__1__256_8h](_gauss_legendre__1__256_8h#file-gausslegendre-1-256.h)** 
        * **file [_gauss_legendre__1__28_8h](_gauss_legendre__1__28_8h#file-gausslegendre-1-28.h)** 
        * **file [_gauss_legendre__1__3_8h](_gauss_legendre__1__3_8h#file-gausslegendre-1-3.h)** 
        * **file [_gauss_legendre__1__32_8h](_gauss_legendre__1__32_8h#file-gausslegendre-1-32.h)** 
        * **file [_gauss_legendre__1__320_8h](_gauss_legendre__1__320_8h#file-gausslegendre-1-320.h)** 
        * **file [_gauss_legendre__1__384_8h](_gauss_legendre__1__384_8h#file-gausslegendre-1-384.h)** 
        * **file [_gauss_legendre__1__4_8h](_gauss_legendre__1__4_8h#file-gausslegendre-1-4.h)** 
        * **file [_gauss_legendre__1__40_8h](_gauss_legendre__1__40_8h#file-gausslegendre-1-40.h)** 
        * **file [_gauss_legendre__1__448_8h](_gauss_legendre__1__448_8h#file-gausslegendre-1-448.h)** 
        * **file [_gauss_legendre__1__48_8h](_gauss_legendre__1__48_8h#file-gausslegendre-1-48.h)** 
        * **file [_gauss_legendre__1__5_8h](_gauss_legendre__1__5_8h#file-gausslegendre-1-5.h)** 
        * **file [_gauss_legendre__1__512_8h](_gauss_legendre__1__512_8h#file-gausslegendre-1-512.h)** 
        * **file [_gauss_legendre__1__56_8h](_gauss_legendre__1__56_8h#file-gausslegendre-1-56.h)** 
        * **file [_gauss_legendre__1__6_8h](_gauss_legendre__1__6_8h#file-gausslegendre-1-6.h)** 
        * **file [_gauss_legendre__1__64_8h](_gauss_legendre__1__64_8h#file-gausslegendre-1-64.h)** 
        * **file [_gauss_legendre__1__640_8h](_gauss_legendre__1__640_8h#file-gausslegendre-1-640.h)** 
        * **file [_gauss_legendre__1__7_8h](_gauss_legendre__1__7_8h#file-gausslegendre-1-7.h)** 
        * **file [_gauss_legendre__1__768_8h](_gauss_legendre__1__768_8h#file-gausslegendre-1-768.h)** 
        * **file [_gauss_legendre__1__8_8h](_gauss_legendre__1__8_8h#file-gausslegendre-1-8.h)** 
        * **file [_gauss_legendre__1__80_8h](_gauss_legendre__1__80_8h#file-gausslegendre-1-80.h)** 
        * **file [_gauss_legendre__1__896_8h](_gauss_legendre__1__896_8h#file-gausslegendre-1-896.h)** 
        * **file [_gauss_legendre__1__96_8h](_gauss_legendre__1__96_8h#file-gausslegendre-1-96.h)** 
        * **file [_gauss_legendre__2__1_8h](_gauss_legendre__2__1_8h#file-gausslegendre-2-1.h)** 
        * **file [_gauss_legendre__2__12_8h](_gauss_legendre__2__12_8h#file-gausslegendre-2-12.h)** 
        * **file [_gauss_legendre__2__13_8h](_gauss_legendre__2__13_8h#file-gausslegendre-2-13.h)** 
        * **file [_gauss_legendre__2__16_8h](_gauss_legendre__2__16_8h#file-gausslegendre-2-16.h)** 
        * **file [_gauss_legendre__2__19_8h](_gauss_legendre__2__19_8h#file-gausslegendre-2-19.h)** 
        * **file [_gauss_legendre__2__3_8h](_gauss_legendre__2__3_8h#file-gausslegendre-2-3.h)** 
        * **file [_gauss_legendre__2__37_8h](_gauss_legendre__2__37_8h#file-gausslegendre-2-37.h)** 
        * **file [_gauss_legendre__2__4_8h](_gauss_legendre__2__4_8h#file-gausslegendre-2-4.h)** 
        * **file [_gauss_legendre__3__1_8h](_gauss_legendre__3__1_8h#file-gausslegendre-3-1.h)** 
        * **file [_gauss_legendre__3__4_8h](_gauss_legendre__3__4_8h#file-gausslegendre-3-4.h)** 
        * **file [_gauss_legendre__3__5_8h](_gauss_legendre__3__5_8h#file-gausslegendre-3-5.h)** 
        * **file [_non_uniform_open_8h](_non_uniform_open_8h#file-nonuniformopen.h)** 
        * **file [_quad_pow_8h](_quad_pow_8h#file-quadpow.h)** 
        * **file [_quad_pow_dynamic_8h](_quad_pow_dynamic_8h#file-quadpowdynamic.h)** 
        * **file [_quadrature_8h](_quadrature_8h#file-quadrature.h)** 
        * **file [_quadrature_dynamic_8h](_quadrature_dynamic_8h#file-quadraturedynamic.h)** 
        * **file [_quadrature_recursive_relation_8h](_quadrature_recursive_relation_8h#file-quadraturerecursiverelation.h)** 
        * **file [_uniform_open_8h](_uniform_open_8h#file-uniformopen.h)** 
        * **file [include_gauss_legendre1_d_8h](include_gauss_legendre1_d_8h#file-includegausslegendre1d.h)** 
        * **file [include_gauss_legendre2_d_8h](include_gauss_legendre2_d_8h#file-includegausslegendre2d.h)** 
        * **file [include_gauss_legendre3_d_8h](include_gauss_legendre3_d_8h#file-includegausslegendre3d.h)** 
    * **dir [Utilities](dir_cc3f469176eff71c86d2985cf9e9c60c#dir-utilities)** 
        * **file [_c_r_t_p_8h](_c_r_t_p_8h#file-crtp.h)** 
        * **file [_compare_vectors_by_component_8h](_compare_vectors_by_component_8h#file-comparevectorsbycomponent.h)** 
        * **file [_env_variable_8h](_env_variable_8h#file-envvariable.h)** 
        * **file [_equal_iterator_range_8h](_equal_iterator_range_8h#file-equaliteratorrange.h)** 
        * **file [_instance_count_8h](_instance_count_8h#file-instancecount.h)** 
        * **file [_numeric_precision_8h](_numeric_precision_8h#file-numericprecision.h)** 
        * **file [_shared_ptr_factories_8h](_shared_ptr_factories_8h#file-sharedptrfactories.h)** 
        * **file [_static_i_d_8h](_static_i_d_8h#file-staticid.h)** 
        * **file [_terminal_colors_8h](_terminal_colors_8h#file-terminalcolors.h)** 
        * **file [_type_traits_8h](_type_traits_8h#file-typetraits.h)** 
        * **file [_weak_ptr_factories_8h](_weak_ptr_factories_8h#file-weakptrfactories.h)** 
* **file [macosx.dox](macosx_8dox#file-macosx.dox)** 
* **file [mainPage.dox](main_page_8dox#file-mainpage.dox)** 
* **dir [manual_beta](dir_e62bd160e04e1c5dd49b96b88f8bdcbd#dir-manual-beta)** 
    * **file [infinite_displacement_8m](infinite_displacement_8m#file-infinitedisplacement.m)** 
    * **file [int___r_8m](int___r_8m#file-int-r.m)** 
    * **file [test_straight_exp_8m](test_straight_exp_8m#file-teststraightexp.m)** 
* **file [mdSolidSolutionsCorrelations.dox](md_solid_solutions_correlations_8dox#file-mdsolidsolutionscorrelations.dox)** 
* **file [mdSolidSolutionsNoiseSample.dox](md_solid_solutions_noise_sample_8dox#file-mdsolidsolutionsnoisesample.dox)** 
* **file [mdStackingFaultCorrelations.dox](md_stacking_fault_correlations_8dox#file-mdstackingfaultcorrelations.dox)** 
* **file [mdStackingFaultNoiseSample.dox](md_stacking_fault_noise_sample_8dox#file-mdstackingfaultnoisesample.dox)** 
* **file [metis.dox](metis_8dox#file-metis.dox)** 
* **file [openmpi.dox](openmpi_8dox#file-openmpi.dox)** 
* **file [periodicFields.dox](periodic_fields_8dox#file-periodicfields.dox)** 
* **dir [dir_7837fde3ab9c1fb2fc5be7b717af8d79](dir_7837fde3ab9c1fb2fc5be7b717af8d79#dir-python)** 
    * **file [_d_d_mobility_py_8py](_d_d_mobility_py_8py#file-ddmobilitypy.py)** 
    * **file [_m_lglide_solver_8py](_m_lglide_solver_8py#file-mlglidesolver.py)** 
    * **file [defect_fields_8py](defect_fields_8py#file-defectfields.py)** 
    * **file [modelib_py11_8py](modelib_py11_8py#file-modelibpy11.py)** 
    * **file [modlib_utils_8py](modlib_utils_8py#file-modlibutils.py)** 
* **dir [dir_68267d1309a1af8e8297ef4c3efbcdba](dir_68267d1309a1af8e8297ef4c3efbcdba#dir-src)** 
    * **dir [ClusterDynamics](dir_6360800bf64f90c737216a10ce8c92aa#dir-clusterdynamics)** 
        * **file [_cluster_dynamics_8cpp](_cluster_dynamics_8cpp#file-clusterdynamics.cpp)** 
        * **file [_cluster_dynamics_f_e_m_8cpp](_cluster_dynamics_f_e_m_8cpp#file-clusterdynamicsfem.cpp)** 
    * **dir [DDvtk](dir_f9f357d4f58a9e01462ee934f37ec11b#dir-ddvtk)** 
        * **file [_v_t_ksegments_8cpp](_v_t_ksegments_8cpp#file-vtksegments.cpp)** 
    * **dir [DislocationDynamics](dir_95c6ecc9e94adeb9891c344ad23bc5a1#dir-dislocationdynamics)** 
        * **file [_cross_slip_models_8cpp](_cross_slip_models_8cpp#file-crossslipmodels.cpp)** 
        * **file [_d_dtime_stepper_8cpp](_d_dtime_stepper_8cpp#file-ddtimestepper.cpp)** 
        * **file [_defective_crystal_8cpp](_defective_crystal_8cpp#file-defectivecrystal.cpp)** 
        * **file [_dislocation_climb_solver_factory_8cpp](_dislocation_climb_solver_factory_8cpp#file-dislocationclimbsolverfactory.cpp)** 
        * **file [_dislocation_cross_slip_8cpp](_dislocation_cross_slip_8cpp#file-dislocationcrossslip.cpp)** 
        * **file [_dislocation_glide_solver_factory_8cpp](_dislocation_glide_solver_factory_8cpp#file-dislocationglidesolverfactory.cpp)** 
        * **file [_dislocation_junction_formation_8cpp](_dislocation_junction_formation_8cpp#file-dislocationjunctionformation.cpp)** 
        * **file [_dislocation_loop_8cpp](_dislocation_loop_8cpp#file-dislocationloop.cpp)** 
        * **file [_dislocation_loop_link_8cpp](_dislocation_loop_link_8cpp#file-dislocationlooplink.cpp)** 
        * **file [_dislocation_loop_node_8cpp](_dislocation_loop_node_8cpp#file-dislocationloopnode.cpp)** 
        * **file [_dislocation_network_8cpp](_dislocation_network_8cpp#file-dislocationnetwork.cpp)** 
        * **file [_dislocation_network_remesh_8cpp](_dislocation_network_remesh_8cpp#file-dislocationnetworkremesh.cpp)** 
        * **file [_dislocation_node_8cpp](_dislocation_node_8cpp#file-dislocationnode.cpp)** 
        * **file [_dislocation_node_contraction_8cpp](_dislocation_node_contraction_8cpp#file-dislocationnodecontraction.cpp)** 
        * **file [_dislocation_nucleation_8cpp](_dislocation_nucleation_8cpp#file-dislocationnucleation.cpp)** 
        * **file [_dislocation_quadrature_point_8cpp](_dislocation_quadrature_point_8cpp#file-dislocationquadraturepoint.cpp)** 
        * **file [_dislocation_segment_8cpp](_dislocation_segment_8cpp#file-dislocationsegment.cpp)** 
        * **file [_dislocation_velocity_solver_base_8cpp](_dislocation_velocity_solver_base_8cpp#file-dislocationvelocitysolverbase.cpp)** 
        * **file [_galerkin_climb_solver_8cpp](_galerkin_climb_solver_8cpp#file-galerkinclimbsolver.cpp)** 
        * **file [_galerkin_glide_solver_8cpp](_galerkin_glide_solver_8cpp#file-galerkinglidesolver.cpp)** 
        * **file [_galerkin_glide_solver__lumped_8cpp](_galerkin_glide_solver__lumped_8cpp#file-galerkinglidesolver-lumped.cpp)** 
        * **file [_meshed_dislocation_loop_8cpp](_meshed_dislocation_loop_8cpp#file-mesheddislocationloop.cpp)** 
        * **file [_py_glide_solver_8cpp](_py_glide_solver_8cpp#file-pyglidesolver.cpp)** 
        * **file [_simplex_bnd_normal_8cpp](_simplex_bnd_normal_8cpp#file-simplexbndnormal.cpp)** 
    * **dir [DislocationDynamicsBase](dir_d0bd6ee8efba05fa640cf581af4cf1ce#dir-dislocationdynamicsbase)** 
        * **file [_cluster_dynamics_parameters_8cpp](_cluster_dynamics_parameters_8cpp#file-clusterdynamicsparameters.cpp)** 
        * **file [_dislocation_dynamics_base_8cpp](_dislocation_dynamics_base_8cpp#file-dislocationdynamicsbase.cpp)** 
        * **file [_dislocation_field_base_8cpp](_dislocation_field_base_8cpp#file-dislocationfieldbase.cpp)** 
        * **file [_dislocation_loop_patches_8cpp](_dislocation_loop_patches_8cpp#file-dislocationlooppatches.cpp)** 
        * **file [_elastic_deformation_f_e_m_8cpp](_elastic_deformation_f_e_m_8cpp#file-elasticdeformationfem.cpp)** 
        * **file [_eshelby_inclusion_base_8cpp](_eshelby_inclusion_base_8cpp#file-eshelbyinclusionbase.cpp)** 
        * **file [_inclusion_microstructure_base_8cpp](_inclusion_microstructure_base_8cpp#file-inclusionmicrostructurebase.cpp)** 
        * **file [_microstructure_base_8cpp](_microstructure_base_8cpp#file-microstructurebase.cpp)** 
        * **file [_microstructure_container_8cpp](_microstructure_container_8cpp#file-microstructurecontainer.cpp)** 
        * **file [_polyhedron_inclusion_8cpp](_polyhedron_inclusion_8cpp#file-polyhedroninclusion.cpp)** 
        * **file [_polyhedron_inclusion__yang_8cpp](_polyhedron_inclusion__yang_8cpp#file-polyhedroninclusion-yang.cpp)** 
        * **file [_spherical_inclusion_8cpp](_spherical_inclusion_8cpp#file-sphericalinclusion.cpp)** 
        * **file [_straight_dislocation_segment_8cpp](_straight_dislocation_segment_8cpp#file-straightdislocationsegment.cpp)** 
        * **file [_stress_straight_8cpp](_stress_straight_8cpp#file-stressstraight.cpp)** 
        * **file [_voigt_traits_8cpp](_voigt_traits_8cpp#file-voigttraits.cpp)** 
    * **dir [DislocationDynamicsIO](dir_6197e07f496ad5d6f6d064f9165f9dae#dir-dislocationdynamicsio)** 
        * **file [_d_daux_i_o_8cpp](_d_daux_i_o_8cpp#file-ddauxio.cpp)** 
        * **file [_d_dbase_i_o_8cpp](_d_dbase_i_o_8cpp#file-ddbaseio.cpp)** 
        * **file [_d_dconfig_i_o_8cpp](_d_dconfig_i_o_8cpp#file-ddconfigio.cpp)** 
        * **file [_d_dtraits_i_o_8cpp](_d_dtraits_i_o_8cpp#file-ddtraitsio.cpp)** 
        * **file [_defective_crystal_parameters_8cpp](_defective_crystal_parameters_8cpp#file-defectivecrystalparameters.cpp)** 
    * **dir [DislocationMobilities](dir_7e159bcbe7e466d5872ff1afcfe36f1a#dir-dislocationmobilities)** 
        * **file [_dislocation_mobility_8cpp](_dislocation_mobility_8cpp#file-dislocationmobility.cpp)** 
        * **file [_dislocation_mobility_base_8cpp](_dislocation_mobility_base_8cpp#file-dislocationmobilitybase.cpp)** 
        * **file [_dislocation_mobility_edge_screw_8cpp](_dislocation_mobility_edge_screw_8cpp#file-dislocationmobilityedgescrew.cpp)** 
        * **file [_dislocation_mobility_interpolated_8cpp](_dislocation_mobility_interpolated_8cpp#file-dislocationmobilityinterpolated.cpp)** 
        * **file [_dislocation_mobility_kink_pair_8cpp](_dislocation_mobility_kink_pair_8cpp#file-dislocationmobilitykinkpair.cpp)** 
        * **file [_dislocation_mobility_py_8cpp](_dislocation_mobility_py_8cpp#file-dislocationmobilitypy.cpp)** 
        * **file [_dislocation_mobility_selector_8cpp](_dislocation_mobility_selector_8cpp#file-dislocationmobilityselector.cpp)** 
        * **file [_dislocation_mobility_viscous_drag_8cpp](_dislocation_mobility_viscous_drag_8cpp#file-dislocationmobilityviscousdrag.cpp)** 
    * **dir [ElasticDeformation](dir_140ee0e8c1556aa94cdf924eec8db643#dir-elasticdeformation)** 
        * **file [_elastic_deformation_8cpp](_elastic_deformation_8cpp#file-elasticdeformation.cpp)** 
    * **dir [Geometry](dir_cae27912e177176a90175eee3a6288a5#dir-geometry)** 
        * **file [_finite_line_segment_8cpp](_finite_line_segment_8cpp#file-finitelinesegment.cpp)** 
        * **file [_line_8cpp](_line_8cpp#file-line.cpp)** 
        * **file [_line_line_intersection_8cpp](_line_line_intersection_8cpp#file-linelineintersection.cpp)** 
        * **file [_line_segment_intersection_8cpp](_line_segment_intersection_8cpp#file-linesegmentintersection.cpp)** 
        * **file [_line_simplex_intersection_8cpp](_line_simplex_intersection_8cpp#file-linesimplexintersection.cpp)** 
        * **file [_plane_8cpp](_plane_8cpp#file-plane.cpp)** 
        * **file [_plane_line_intersection_8cpp](_plane_line_intersection_8cpp#file-planelineintersection.cpp)** 
        * **file [_plane_plane_intersection_8cpp](_plane_plane_intersection_8cpp#file-planeplaneintersection.cpp)** 
        * **file [_plane_segment_intersection_8cpp](_plane_segment_intersection_8cpp#file-planesegmentintersection.cpp)** 
        * **file [_planes_intersection_8cpp](_planes_intersection_8cpp#file-planesintersection.cpp)** 
        * **file [_segment_segment_distance_8cpp](_segment_segment_distance_8cpp#file-segmentsegmentdistance.cpp)** 
    * **dir [GlidePlanes](dir_7df22bfa1d41845351157eae5e9ec28b#dir-glideplanes)** 
        * **file [_analytical_solid_solution_noise_8cpp](_analytical_solid_solution_noise_8cpp#file-analyticalsolidsolutionnoise.cpp)** 
        * **file [_glide_plane_8cpp](_glide_plane_8cpp#file-glideplane.cpp)** 
        * **file [_glide_plane_base_8cpp](_glide_plane_base_8cpp#file-glideplanebase.cpp)** 
        * **file [_glide_plane_factory_8cpp](_glide_plane_factory_8cpp#file-glideplanefactory.cpp)** 
        * **file [_glide_plane_noise_8cpp](_glide_plane_noise_8cpp#file-glideplanenoise.cpp)** 
        * **file [_glide_plane_noise_base_8cpp](_glide_plane_noise_base_8cpp#file-glideplanenoisebase.cpp)** 
        * **file [_m_d_solid_solution_noise_8cpp](_m_d_solid_solution_noise_8cpp#file-mdsolidsolutionnoise.cpp)** 
        * **file [_m_d_stacking_fault_noise_8cpp](_m_d_stacking_fault_noise_8cpp#file-mdstackingfaultnoise.cpp)** 
        * **file [_noise_traits_8cpp](_noise_traits_8cpp#file-noisetraits.cpp)** 
        * **file [_periodic_glide_plane_8cpp](_periodic_glide_plane_8cpp#file-periodicglideplane.cpp)** 
        * **file [_periodic_glide_plane_factory_8cpp](_periodic_glide_plane_factory_8cpp#file-periodicglideplanefactory.cpp)** 
        * **file [_periodic_glide_plane___n_e_w_8cpp](_periodic_glide_plane___n_e_w_8cpp#file-periodicglideplane-new.cpp)** 
    * **dir [InclusionMicrostructure](dir_df3ed219a4e0c0bb56c49b9054c3925c#dir-inclusionmicrostructure)** 
        * **file [_inclusion_microstructure_8cpp](_inclusion_microstructure_8cpp#file-inclusionmicrostructure.cpp)** 
    * **dir [Lattices](dir_e21595181eff28c1274d843115a885f7#dir-lattices)** 
        * **file [_c_s_l_8cpp](_c_s_l_8cpp#file-csl.cpp)** 
        * **file [_d_s_c_l_8cpp](_d_s_c_l_8cpp#file-dscl.cpp)** 
        * **file [_lattice_g_c_d_8cpp](_lattice_g_c_d_8cpp#file-latticegcd.cpp)** 
        * **file [_lattice_line_8cpp](_lattice_line_8cpp#file-latticeline.cpp)** 
        * **file [_lattice_transition_matrix_8cpp](_lattice_transition_matrix_8cpp#file-latticetransitionmatrix.cpp)** 
        * **file [_lattices_2_l_l_l_8cpp](_lattices_2_l_l_l_8cpp#file-lattices/lll.cpp)** 
        * **file [_lattices_2_lattice_8cpp](_lattices_2_lattice_8cpp#file-lattices/lattice.cpp)** 
        * **file [_lattices_2_lattice_direction_8cpp](_lattices_2_lattice_direction_8cpp#file-lattices/latticedirection.cpp)** 
        * **file [_lattices_2_lattice_plane_8cpp](_lattices_2_lattice_plane_8cpp#file-lattices/latticeplane.cpp)** 
        * **file [_lattices_2_lattice_vector_8cpp](_lattices_2_lattice_vector_8cpp#file-lattices/latticevector.cpp)** 
        * **file [_lattices_2_periodic_lattice_interpolant_8cpp](_lattices_2_periodic_lattice_interpolant_8cpp#file-lattices/periodiclatticeinterpolant.cpp)** 
        * **file [_lattices_2_r_l_l_l_8cpp](_lattices_2_r_l_l_l_8cpp#file-lattices/rlll.cpp)** 
        * **file [_lattices_2_rational_lattice_direction_8cpp](_lattices_2_rational_lattice_direction_8cpp#file-lattices/rationallatticedirection.cpp)** 
        * **file [_lattices_2_rational_matrix_8cpp](_lattices_2_rational_matrix_8cpp#file-lattices/rationalmatrix.cpp)** 
        * **file [_lattices_2_reciprocal_lattice_direction_8cpp](_lattices_2_reciprocal_lattice_direction_8cpp#file-lattices/reciprocallatticedirection.cpp)** 
        * **file [_lattices_2_reciprocal_lattice_vector_8cpp](_lattices_2_reciprocal_lattice_vector_8cpp#file-lattices/reciprocallatticevector.cpp)** 
        * **file [_rational_orthogonal_approximation_8cpp](_rational_orthogonal_approximation_8cpp#file-rationalorthogonalapproximation.cpp)** 
    * **dir [Lattices_NEW](dir_9b093b71519034be2b611e4fa4afb4dc#dir-lattices-new)** 
        * **file [_bi_crystal_8cpp](_bi_crystal_8cpp#file-bicrystal.cpp)** 
        * **file [_lattice_core_8cpp](_lattice_core_8cpp#file-latticecore.cpp)** 
        * **file [_lattice_plane_base_8cpp](_lattice_plane_base_8cpp#file-latticeplanebase.cpp)** 
        * **file [_lattices___n_e_w_2_l_l_l_8cpp](_lattices___n_e_w_2_l_l_l_8cpp#file-lattices-new/lll.cpp)** 
        * **file [_lattices___n_e_w_2_lattice_8cpp](_lattices___n_e_w_2_lattice_8cpp#file-lattices-new/lattice.cpp)** 
        * **file [_lattices___n_e_w_2_lattice_direction_8cpp](_lattices___n_e_w_2_lattice_direction_8cpp#file-lattices-new/latticedirection.cpp)** 
        * **file [_lattices___n_e_w_2_lattice_plane_8cpp](_lattices___n_e_w_2_lattice_plane_8cpp#file-lattices-new/latticeplane.cpp)** 
        * **file [_lattices___n_e_w_2_lattice_vector_8cpp](_lattices___n_e_w_2_lattice_vector_8cpp#file-lattices-new/latticevector.cpp)** 
        * **file [_lattices___n_e_w_2_periodic_lattice_interpolant_8cpp](_lattices___n_e_w_2_periodic_lattice_interpolant_8cpp#file-lattices-new/periodiclatticeinterpolant.cpp)** 
        * **file [_lattices___n_e_w_2_r_l_l_l_8cpp](_lattices___n_e_w_2_r_l_l_l_8cpp#file-lattices-new/rlll.cpp)** 
        * **file [_lattices___n_e_w_2_rational_lattice_direction_8cpp](_lattices___n_e_w_2_rational_lattice_direction_8cpp#file-lattices-new/rationallatticedirection.cpp)** 
        * **file [_lattices___n_e_w_2_rational_matrix_8cpp](_lattices___n_e_w_2_rational_matrix_8cpp#file-lattices-new/rationalmatrix.cpp)** 
        * **file [_lattices___n_e_w_2_reciprocal_lattice_direction_8cpp](_lattices___n_e_w_2_reciprocal_lattice_direction_8cpp#file-lattices-new/reciprocallatticedirection.cpp)** 
        * **file [_lattices___n_e_w_2_reciprocal_lattice_vector_8cpp](_lattices___n_e_w_2_reciprocal_lattice_vector_8cpp#file-lattices-new/reciprocallatticevector.cpp)** 
    * **dir [Math](dir_3813464283bee2267f39dcf080a84d74#dir-math)** 
        * **file [_interpolant_base_8cpp](_interpolant_base_8cpp#file-interpolantbase.cpp)** 
        * **file [_lagrange_interpolant_8cpp](_lagrange_interpolant_8cpp#file-lagrangeinterpolant.cpp)** 
        * **file [_linear_interpolant_8cpp](_linear_interpolant_8cpp#file-linearinterpolant.cpp)** 
        * **file [_uniform_periodic_grid_8cpp](_uniform_periodic_grid_8cpp#file-uniformperiodicgrid.cpp)** 
    * **dir [Mesh](dir_3e32a96ce5cfcb0c73109361e7fa459f#dir-mesh)** 
        * **file [_barycentric_traits_8cpp](_barycentric_traits_8cpp#file-barycentrictraits.cpp)** 
        * **file [_gmsh_reader_8cpp](_gmsh_reader_8cpp#file-gmshreader.cpp)** 
        * **file [_mesh_boundary_segment_8cpp](_mesh_boundary_segment_8cpp#file-meshboundarysegment.cpp)** 
        * **file [_mesh_line_8cpp](_mesh_line_8cpp#file-meshline.cpp)** 
        * **file [_mesh_plane_8cpp](_mesh_plane_8cpp#file-meshplane.cpp)** 
        * **file [_mesh_region_8cpp](_mesh_region_8cpp#file-meshregion.cpp)** 
        * **file [_mesh_region_boundary_8cpp](_mesh_region_boundary_8cpp#file-meshregionboundary.cpp)** 
        * **file [_planar_mesh_face_8cpp](_planar_mesh_face_8cpp#file-planarmeshface.cpp)** 
        * **file [_simplex_8cpp](_simplex_8cpp#file-simplex.cpp)** 
        * **file [_simplicial_mesh_8cpp](_simplicial_mesh_8cpp#file-simplicialmesh.cpp)** 
        * **file [_triangular_mesh_8cpp](_triangular_mesh_8cpp#file-triangularmesh.cpp)** 
        * **file [triangle_8cpp](triangle_8cpp#file-triangle.cpp)** 
    * **dir [MicrostructureGeneration](dir_cb11682627b8b6ab27a396734e43248c#dir-microstructuregeneration)** 
        * **file [_circular_crack_generator_8cpp](_circular_crack_generator_8cpp#file-circularcrackgenerator.cpp)** 
        * **file [_circular_crack_individual_specification_8cpp](_circular_crack_individual_specification_8cpp#file-circularcrackindividualspecification.cpp)** 
        * **file [_crack_mesh_generator_8cpp](_crack_mesh_generator_8cpp#file-crackmeshgenerator.cpp)** 
        * **file [_crack_mesh_individual_specification_8cpp](_crack_mesh_individual_specification_8cpp#file-crackmeshindividualspecification.cpp)** 
        * **file [_frank_loops_density_specification_8cpp](_frank_loops_density_specification_8cpp#file-frankloopsdensityspecification.cpp)** 
        * **file [_frank_loops_generator_8cpp](_frank_loops_generator_8cpp#file-frankloopsgenerator.cpp)** 
        * **file [_frank_loops_individual_specification_8cpp](_frank_loops_individual_specification_8cpp#file-frankloopsindividualspecification.cpp)** 
        * **file [_microstructure_specification_base_8cpp](_microstructure_specification_base_8cpp#file-microstructurespecificationbase.cpp)** 
        * **file [_periodic_dipole_density_specification_8cpp](_periodic_dipole_density_specification_8cpp#file-periodicdipoledensityspecification.cpp)** 
        * **file [_periodic_dipole_generator_8cpp](_periodic_dipole_generator_8cpp#file-periodicdipolegenerator.cpp)** 
        * **file [_periodic_dipole_individual_specification_8cpp](_periodic_dipole_individual_specification_8cpp#file-periodicdipoleindividualspecification.cpp)** 
        * **file [_planar_loop_generator_8cpp](_planar_loop_generator_8cpp#file-planarloopgenerator.cpp)** 
        * **file [_planar_loop_individual_specification_8cpp](_planar_loop_individual_specification_8cpp#file-planarloopindividualspecification.cpp)** 
        * **file [_polyhedron_inclusion_individual_specification_8cpp](_polyhedron_inclusion_individual_specification_8cpp#file-polyhedroninclusionindividualspecification.cpp)** 
        * **file [_polyhedron_inclusions_generator_8cpp](_polyhedron_inclusions_generator_8cpp#file-polyhedroninclusionsgenerator.cpp)** 
        * **file [_prismatic_loop_density_specification_8cpp](_prismatic_loop_density_specification_8cpp#file-prismaticloopdensityspecification.cpp)** 
        * **file [_prismatic_loop_generator_8cpp](_prismatic_loop_generator_8cpp#file-prismaticloopgenerator.cpp)** 
        * **file [_prismatic_loop_individual_specification_8cpp](_prismatic_loop_individual_specification_8cpp#file-prismaticloopindividualspecification.cpp)** 
        * **file [_shear_loop_density_specification_8cpp](_shear_loop_density_specification_8cpp#file-shearloopdensityspecification.cpp)** 
        * **file [_shear_loop_generator_8cpp](_shear_loop_generator_8cpp#file-shearloopgenerator.cpp)** 
        * **file [_shear_loop_individual_specification_8cpp](_shear_loop_individual_specification_8cpp#file-shearloopindividualspecification.cpp)** 
        * **file [_spherical_inclusion_density_specification_8cpp](_spherical_inclusion_density_specification_8cpp#file-sphericalinclusiondensityspecification.cpp)** 
        * **file [_spherical_inclusion_individual_specification_8cpp](_spherical_inclusion_individual_specification_8cpp#file-sphericalinclusionindividualspecification.cpp)** 
        * **file [_spherical_inclusions_generator_8cpp](_spherical_inclusions_generator_8cpp#file-sphericalinclusionsgenerator.cpp)** 
        * **file [_stacking_fault_tetrahedra_density_specification_8cpp](_stacking_fault_tetrahedra_density_specification_8cpp#file-stackingfaulttetrahedradensityspecification.cpp)** 
        * **file [_stacking_fault_tetrahedra_generator_8cpp](_stacking_fault_tetrahedra_generator_8cpp#file-stackingfaulttetrahedragenerator.cpp)** 
        * **file [_stacking_fault_tetrahedra_individual_specification_8cpp](_stacking_fault_tetrahedra_individual_specification_8cpp#file-stackingfaulttetrahedraindividualspecification.cpp)** 
        * **file [_v_t_k_generator_8cpp](_v_t_k_generator_8cpp#file-vtkgenerator.cpp)** 
        * **file [src_2_microstructure_generation_2_microstructure_generator_8cpp](src_2_microstructure_generation_2_microstructure_generator_8cpp#file-src/microstructuregeneration/microstructuregenerator.cpp)** 
    * **dir [PolycrystallineMaterials](dir_1f4283eb8cdeb18c9a0db461575b9993#dir-polycrystallinematerials)** 
        * **file [_b_c_clattice_8cpp](_b_c_clattice_8cpp#file-bcclattice.cpp)** 
        * **file [_cubic_fluorite_crystal_8cpp](_cubic_fluorite_crystal_8cpp#file-cubicfluoritecrystal.cpp)** 
        * **file [_f_c_clattice_8cpp](_f_c_clattice_8cpp#file-fcclattice.cpp)** 
        * **file [_gamma_surface_8cpp](_gamma_surface_8cpp#file-gammasurface.cpp)** 
        * **file [_grain_8cpp](_grain_8cpp#file-grain.cpp)** 
        * **file [_grain_boundary_8cpp](_grain_boundary_8cpp#file-grainboundary.cpp)** 
        * **file [_h_e_xlattice_8cpp](_h_e_xlattice_8cpp#file-hexlattice.cpp)** 
        * **file [_polycrystal_8cpp](_polycrystal_8cpp#file-polycrystal.cpp)** 
        * **file [_polycrystalline_material_base_8cpp](_polycrystalline_material_base_8cpp#file-polycrystallinematerialbase.cpp)** 
        * **file [_second_phase_8cpp](_second_phase_8cpp#file-secondphase.cpp)** 
        * **file [_single_crystal_base_8cpp](_single_crystal_base_8cpp#file-singlecrystalbase.cpp)** 
        * **file [_slip_system_8cpp](_slip_system_8cpp#file-slipsystem.cpp)** 
* **dir [testsPy](dir_3c451fb21bc0c6fbb8211b1f02760cd5#dir-testspy)** 
    * **dir [analyticalSolidSolutionCorrelations](dir_901fa3f81390e5c51d1a8e7fb6b9a138#dir-analyticalsolidsolutioncorrelations)** 
        * **file [analytical_solid_solution_correlations_2main_8py](analytical_solid_solution_correlations_2main_8py#file-analyticalsolidsolutioncorrelations/main.py)** 
    * **dir [dislocationMobility](dir_437ced80af9cc49cf25ac3e0b2cdffc9#dir-dislocationmobility)** 
        * **file [dislocation_mobility_2test_8py](dislocation_mobility_2test_8py#file-dislocationmobility/test.py)** 
    * **dir [gammaSurface](dir_58529d39f8749e31e59f067013787bae#dir-gammasurface)** 
        * **file [gamma_surface_2test_8py](gamma_surface_2test_8py#file-gammasurface/test.py)** 
    * **dir [interpolation1D](dir_bb57d2d5ce8d6b9bae43a1ef88bba0ef#dir-interpolation1d)** 
        * **file [interpolation1_d_2test_8py](interpolation1_d_2test_8py#file-interpolation1d/test.py)** 
    * **dir [mdSolidSolutionCorrelations](dir_82de6e81ce325337b3825022248eb31b#dir-mdsolidsolutioncorrelations)** 
        * **file [md_solid_solution_correlations_2main_8py](md_solid_solution_correlations_2main_8py#file-mdsolidsolutioncorrelations/main.py)** 
    * **dir [mdSolidSolutionNoiseSample](dir_a31c1b793f4e27f04adadb6966decfa5#dir-mdsolidsolutionnoisesample)** 
        * **file [md_solid_solution_noise_sample_2main_8py](md_solid_solution_noise_sample_2main_8py#file-mdsolidsolutionnoisesample/main.py)** 
    * **dir [mdStackingFaultCorrelations](dir_5400c3080ec5e7e8ed51e199f579f2d8#dir-mdstackingfaultcorrelations)** 
        * **file [md_stacking_fault_correlations_2main_8py](md_stacking_fault_correlations_2main_8py#file-mdstackingfaultcorrelations/main.py)** 
    * **dir [mdStackingFaultNoiseSample](dir_aeb36d62f65ff6f20d7f1d9ba32e3dd6#dir-mdstackingfaultnoisesample)** 
        * **file [md_stacking_fault_noise_sample_2main_8py](md_stacking_fault_noise_sample_2main_8py#file-mdstackingfaultnoisesample/main.py)** 
    * **dir [periodicEnergy](dir_475b2621c7f39913894b0d50093e4f91#dir-periodicenergy)** 
        * **file [periodic_energy_2test_8py](periodic_energy_2test_8py#file-periodicenergy/test.py)** 
        * **file [tests_py_2periodic_energy_2generate_input_files_8py](tests_py_2periodic_energy_2generate_input_files_8py#file-testspy/periodicenergy/generateinputfiles.py)** 
    * **dir [periodicFields](dir_4a56c2da7d50435fb40e847b8518fcd4#dir-periodicfields)** 
        * **file [periodic_fields_2test_8py](periodic_fields_2test_8py#file-periodicfields/test.py)** 
    * **dir [stressStraight](dir_d847bf567d749606e84b31060115866f#dir-stressstraight)** 
        * **file [stress_straight_2test_8py](stress_straight_2test_8py#file-stressstraight/test.py)** 
* **file [tetgen.dox](tetgen_8dox#file-tetgen.dox)** 
* **dir [dir_4eeb864c4eec08c7d6b9d3b0352cfdde](dir_4eeb864c4eec08c7d6b9d3b0352cfdde#dir-tools)** 
    * **dir [DDconverter](dir_1d92911f733ee79f4c64f4269e90f05f#dir-ddconverter)** 
        * **file [_d_dconverter_8cpp](_d_dconverter_8cpp#file-ddconverter.cpp)** 
    * **dir [DDomp](dir_95dfc629b1cd4359c7c5b9ae0717a050#dir-ddomp)** 
        * **file [_d_domp_8cpp](_d_domp_8cpp#file-ddomp.cpp)** 
    * **dir [DDqt](dir_ae424c126970a8be9c3f466be9f8c904#dir-ddqt)** 
        * **file [_d_dqt_8cxx](_d_dqt_8cxx#file-ddqt.cxx)** 
        * **dir [dir_e3d1a5d22d12a6f7d4b9343543bd1e45](dir_e3d1a5d22d12a6f7d4b9343543bd1e45#dir-include)** 
            * **file [_chart_actor_8h](_chart_actor_8h#file-chartactor.h)** 
            * **file [_d_d_field_widget_8h](_d_d_field_widget_8h#file-ddfieldwidget.h)** 
            * **file [_d_dqt_main_window_8h](_d_dqt_main_window_8h#file-ddqtmainwindow.h)** 
            * **file [_d_dqt_v_t_kwidget_8h](_d_dqt_v_t_kwidget_8h#file-ddqtvtkwidget.h)** 
            * **file [_defective_crystal_actor_8h](_defective_crystal_actor_8h#file-defectivecrystalactor.h)** 
            * **file [_glide_plane_actor_8h](_glide_plane_actor_8h#file-glideplaneactor.h)** 
            * **file [_inclusion_actor_8h](_inclusion_actor_8h#file-inclusionactor.h)** 
            * **file [_network_link_actor_8h](_network_link_actor_8h#file-networklinkactor.h)** 
            * **file [_network_loop_actor_8h](_network_loop_actor_8h#file-networkloopactor.h)** 
            * **file [_network_node_actor_8h](_network_node_actor_8h#file-networknodeactor.h)** 
            * **file [_quadrature_actor_8h](_quadrature_actor_8h#file-quadratureactor.h)** 
            * **file [_simplicial_mesh_actor_8h](_simplicial_mesh_actor_8h#file-simplicialmeshactor.h)** 
            * **file [_slip_system_tab_8h](_slip_system_tab_8h#file-slipsystemtab.h)** 
            * **file [_vector2_color_8h](_vector2_color_8h#file-vector2color.h)** 
        * **dir [dir_f1875862bf7f9136932776be324bb0ea](dir_f1875862bf7f9136932776be324bb0ea#dir-src)** 
            * **file [_chart_actor_8cpp](_chart_actor_8cpp#file-chartactor.cpp)** 
            * **file [_d_d_field_widget_8cpp](_d_d_field_widget_8cpp#file-ddfieldwidget.cpp)** 
            * **file [_d_dqt_main_window_8cpp](_d_dqt_main_window_8cpp#file-ddqtmainwindow.cpp)** 
            * **file [_d_dqt_v_t_kwidget_8cpp](_d_dqt_v_t_kwidget_8cpp#file-ddqtvtkwidget.cpp)** 
            * **file [_defective_crystal_actor_8cpp](_defective_crystal_actor_8cpp#file-defectivecrystalactor.cpp)** 
            * **file [_glide_plane_actor_8cpp](_glide_plane_actor_8cpp#file-glideplaneactor.cpp)** 
            * **file [_inclusion_actor_8cpp](_inclusion_actor_8cpp#file-inclusionactor.cpp)** 
            * **file [_network_link_actor_8cpp](_network_link_actor_8cpp#file-networklinkactor.cpp)** 
            * **file [_network_loop_actor_8cpp](_network_loop_actor_8cpp#file-networkloopactor.cpp)** 
            * **file [_network_node_actor_8cpp](_network_node_actor_8cpp#file-networknodeactor.cpp)** 
            * **file [_quadrature_actor_8cpp](_quadrature_actor_8cpp#file-quadratureactor.cpp)** 
            * **file [_simplicial_mesh_actor_8cpp](_simplicial_mesh_actor_8cpp#file-simplicialmeshactor.cpp)** 
            * **file [_slip_system_tab_8cpp](_slip_system_tab_8cpp#file-slipsystemtab.cpp)** 
    * **dir [DDsegments](dir_d72b4a9de6a278f59b96bc0b4b88286c#dir-ddsegments)** 
        * **file [_d_dsegments_8cpp](_d_dsegments_8cpp#file-ddsegments.cpp)** 
    * **dir [MicrostructureGenerator](dir_d6b99a7bc8997095578b71d178cf98b5#dir-microstructuregenerator)** 
        * **file [tools_2_microstructure_generator_2_microstructure_generator_8cpp](tools_2_microstructure_generator_2_microstructure_generator_8cpp#file-tools/microstructuregenerator/microstructuregenerator.cpp)** 
    * **dir [QuadratureGeneration](dir_71338ddea12528d671563eb21244faf0#dir-quadraturegeneration)** 
        * **file [generate_gauss_legendre_8cpp](generate_gauss_legendre_8cpp#file-generategausslegendre.cpp)** 
    * **dir [pyMoDELib](dir_4532fc95d684a48a831eb633fbc3fd86#dir-pymodelib)** 
        * **file [py_mo_d_e_lib_8cxx](py_mo_d_e_lib_8cxx#file-pymodelib.cxx)** 
* **dir [dir_0d353d24d0afa59909efab6593124f6d](dir_0d353d24d0afa59909efab6593124f6d#dir-tutorials)** 
    * **dir [dir_e06a26c203ac0fc2e984752eede203a9](dir_e06a26c203ac0fc2e984752eede203a9#dir-annealing)** 
        * **file [plot_loops_8py](plot_loops_8py#file-plotloops.py)** 
        * **file [tutorials_2annealing_2generate_input_files_8py](tutorials_2annealing_2generate_input_files_8py#file-tutorials/annealing/generateinputfiles.py)** 
    * **dir [dipoleNoise](dir_3b30ba4fbf0efe19f2d8c3ee73b15570#dir-dipolenoise)** 
        * **file [tutorials_2dipole_noise_2generate_input_files_8py](tutorials_2dipole_noise_2generate_input_files_8py#file-tutorials/dipolenoise/generateinputfiles.py)** 
    * **dir [dir_a36b971ff5e6fa4e86833a139eaba797](dir_a36b971ff5e6fa4e86833a139eaba797#dir-dipoles)** 
        * **file [tutorials_2dipoles_2generate_input_files_8py](tutorials_2dipoles_2generate_input_files_8py#file-tutorials/dipoles/generateinputfiles.py)** 
    * **dir [uniformLoadController](dir_f56e62439c3518467a783f960dffb0c8#dir-uniformloadcontroller)** 
        * **file [tutorials_2uniform_load_controller_2generate_input_files_8py](tutorials_2uniform_load_controller_2generate_input_files_8py#file-tutorials/uniformloadcontroller/generateinputfiles.py)** 



-------------------------------

Updated on 2026-08-04 at 19:38:14 +0000

</details>
