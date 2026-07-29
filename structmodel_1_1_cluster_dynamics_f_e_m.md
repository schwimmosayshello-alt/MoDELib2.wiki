---

![Diagram](images/structmodel_1_1_cluster_dynamics_f_e_m__coll__graph.jpg)
title: model::ClusterDynamicsFEM

---

# model::ClusterDynamicsFEM



 [More...](#detailed-description)


`#include <ClusterDynamicsFEM.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [MicrostructureBase](structmodel_1_1_microstructure_base)< dim >::[MatrixDim](structmodel_1_1_cluster_dynamics_f_e_m#typedef-matrixdim) | **[MatrixDim](structmodel_1_1_cluster_dynamics_f_e_m#typedef-matrixdim)**  |
| typedef [MicrostructureBase](structmodel_1_1_microstructure_base)< dim >::[VectorDim](structmodel_1_1_cluster_dynamics_f_e_m#typedef-vectordim) | **[VectorDim](structmodel_1_1_cluster_dynamics_f_e_m#typedef-vectordim)**  |
| typedef [MicrostructureBase](structmodel_1_1_microstructure_base)< dim >::[ElementType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-elementtype) | **[ElementType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-elementtype)**  |
| typedef [MicrostructureBase](structmodel_1_1_microstructure_base)< dim >::[SimplexDim](structmodel_1_1_cluster_dynamics_f_e_m#typedef-simplexdim) | **[SimplexDim](structmodel_1_1_cluster_dynamics_f_e_m#typedef-simplexdim)**  |
| typedef [MicrostructureBase](structmodel_1_1_microstructure_base)< dim >::[NodeType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-nodetype) | **[NodeType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-nodetype)**  |
| typedef [MicrostructureBase](structmodel_1_1_microstructure_base)< dim >::[VectorMSize](structmodel_1_1_cluster_dynamics_f_e_m#typedef-vectormsize) | **[VectorMSize](structmodel_1_1_cluster_dynamics_f_e_m#typedef-vectormsize)**  |
| typedef [FiniteElement](classmodel_1_1_finite_element)< [ElementType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-elementtype) > | **[FiniteElementType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-finiteelementtype)**  |
| typedef [IntegrationDomain](structmodel_1_1_integration_domain)< [FiniteElementType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-finiteelementtype), 0, [dVorder](structmodel_1_1_cluster_dynamics_f_e_m#variable-dvorder), [GaussLegendre](structmodel_1_1_gauss_legendre) > | **[VolumeIntegrationDomainType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-volumeintegrationdomaintype)**  |
| typedef [TrialFunction](classmodel_1_1_trial_function)< '[m](triangle_8cpp#function-m)', [mSize](structmodel_1_1_cluster_dynamics_f_e_m#variable-msize), [FiniteElementType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-finiteelementtype) > | **[MobileTrialType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-mobiletrialtype)**  |
| typedef [TrialFunction](classmodel_1_1_trial_function)< '[i](triangle_8cpp#variable-i)', [iSize](structmodel_1_1_cluster_dynamics_f_e_m#variable-isize), [FiniteElementType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-finiteelementtype) > | **[ImmobileTrialType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-immobiletrialtype)**  |
| typedef [TrialGrad](classmodel_1_1_trial_grad)< [MobileTrialType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-mobiletrialtype) > | **[MobileGradType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-mobilegradtype)**  |
| typedef [TrialProd](structmodel_1_1_trial_prod)< [FluxMatrix](structmodel_1_1_flux_matrix)< dim >, [MobileGradType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-mobilegradtype) > | **[MobileFluxType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-mobilefluxtype)**  |
| typedef [TrialProd](structmodel_1_1_trial_prod)< [InvDscaling](structmodel_1_1_inv_dscaling)< dim >, [MobileTrialType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-mobiletrialtype) > | **[MobileTestType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-mobiletesttype)**  |
| typedef [TrialGrad](classmodel_1_1_trial_grad)< [MobileTestType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-mobiletesttype) > | **[MobileTestGradType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-mobiletestgradtype)**  |
| typedef [BilinearForm](structmodel_1_1_bilinear_form)< [MobileTestGradType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-mobiletestgradtype), [TrialProd](structmodel_1_1_trial_prod)< [Constant](structmodel_1_1_constant)< double, 1, 1 >, [MobileFluxType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-mobilefluxtype) > > | **[MobileBilinearFormType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-mobilebilinearformtype)**  |
| typedef [BilinearWeakForm](structmodel_1_1_bilinear_weak_form)< [MobileBilinearFormType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-mobilebilinearformtype), [VolumeIntegrationDomainType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-volumeintegrationdomaintype) > | **[MobileBilinearWeakFormType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-mobilebilinearweakformtype)**  |
| typedef [TrialFunction](classmodel_1_1_trial_function)< 'd', [mSize](structmodel_1_1_cluster_dynamics_f_e_m#variable-msize), [FiniteElementType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-finiteelementtype) > | **[MobileIncrementTrialType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-mobileincrementtrialtype)**  |
| typedef [TrialProd](structmodel_1_1_trial_prod)< [InvDscaling](structmodel_1_1_inv_dscaling)< dim >, [MobileIncrementTrialType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-mobileincrementtrialtype) > | **[MobileIncrementTestType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-mobileincrementtesttype)**  |
| typedef [TrialGrad](classmodel_1_1_trial_grad)< [MobileIncrementTestType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-mobileincrementtesttype) > | **[MobileIncrementTestGradType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-mobileincrementtestgradtype)**  |
| typedef [TrialGrad](classmodel_1_1_trial_grad)< [MobileIncrementTrialType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-mobileincrementtrialtype) > | **[MobileIncrementGradType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-mobileincrementgradtype)**  |
| typedef [TrialProd](structmodel_1_1_trial_prod)< [FluxMatrix](structmodel_1_1_flux_matrix)< dim >, [MobileIncrementGradType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-mobileincrementgradtype) > | **[MobileIncrementFluxType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-mobileincrementfluxtype)**  |
| typedef [BilinearForm](structmodel_1_1_bilinear_form)< [MobileIncrementTestGradType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-mobileincrementtestgradtype), [TrialProd](structmodel_1_1_trial_prod)< [Constant](structmodel_1_1_constant)< double, 1, 1 >, [MobileIncrementFluxType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-mobileincrementfluxtype) > > | **[MobileIncrementBilinearFormType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-mobileincrementbilinearformtype)**  |
| typedef [BilinearWeakForm](structmodel_1_1_bilinear_weak_form)< [MobileIncrementBilinearFormType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-mobileincrementbilinearformtype), [VolumeIntegrationDomainType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-volumeintegrationdomaintype) > | **[MobileIncrementBilinearWeakFormType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-mobileincrementbilinearweakformtype)**  |
| typedef Eigen::SparseMatrix< double, Eigen::RowMajor > | **[SparseMatrixType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-sparsematrixtype)**  |
| typedef Eigen::CholmodSupernodalLLT< [SparseMatrixType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-sparsematrixtype) > | **[LltSolverType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-lltsolvertype)**  |
| typedef Eigen::SimplicialLLT< [SparseMatrixType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-sparsematrixtype) > | **[LltSolverType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-lltsolvertype)**  |
| typedef Eigen::UmfPackLU< [SparseMatrixType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-sparsematrixtype) > | **[LuSolverType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-lusolvertype)**  |
| typedef Eigen::SparseLU< [SparseMatrixType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-sparsematrixtype) > | **[LuSolverType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-lusolvertype)**  |
| typedef [FixedDirichletSolver](classmodel_1_1_fixed_dirichlet_solver)< [LltSolverType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-lltsolvertype), Eigen::ConjugateGradient< [SparseMatrixType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-sparsematrixtype) > > | **[MobileSolverType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-mobilesolvertype)**  |
| typedef [FixedDirichletSolver](classmodel_1_1_fixed_dirichlet_solver)< [LuSolverType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-lusolvertype), Eigen::BiCGSTAB< [SparseMatrixType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-sparsematrixtype) > > | **[MobileReactionSolverType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-mobilereactionsolvertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[ClusterDynamicsFEM](structmodel_1_1_cluster_dynamics_f_e_m#function-clusterdynamicsfem)**(const [DislocationDynamicsBase](structmodel_1_1_dislocation_dynamics_base)< dim > & ddBase_in, const [ClusterDynamicsParameters](structmodel_1_1_cluster_dynamics_parameters)< dim > & cdp_in) |
| void | **[solveMobileClusters](structmodel_1_1_cluster_dynamics_f_e_m#function-solvemobileclusters)**() |
| void | **[solveImmobileClusters](structmodel_1_1_cluster_dynamics_f_e_m#function-solveimmobileclusters)**() |
| void | **[solve](structmodel_1_1_cluster_dynamics_f_e_m#function-solve)**() |
| void | **[initializeConfiguration](structmodel_1_1_cluster_dynamics_f_e_m#function-initializeconfiguration)**(const [DDconfigIO](classmodel_1_1_d_dconfig_i_o)< dim > & configIO, const std::ofstream & f_file, const std::ofstream & F_labels) |
| void | **[initializeSolver](structmodel_1_1_cluster_dynamics_f_e_m#function-initializesolver)**() |
| [VectorDim](structmodel_1_1_cluster_dynamics_f_e_m#typedef-vectordim) | **[inelasticDisplacementRate](structmodel_1_1_cluster_dynamics_f_e_m#function-inelasticdisplacementrate)**(const [VectorDim](structmodel_1_1_cluster_dynamics_f_e_m#typedef-vectordim) & x, const [NodeType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-nodetype) * const node, const [ElementType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-elementtype) * const ele, const [SimplexDim](structmodel_1_1_cluster_dynamics_f_e_m#typedef-simplexdim) * const guess) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dVorder](structmodel_1_1_cluster_dynamics_f_e_m#variable-dvorder)**  |
| constexpr int | **[mSize](structmodel_1_1_cluster_dynamics_f_e_m#variable-msize)**  |
| constexpr int | **[iSize](structmodel_1_1_cluster_dynamics_f_e_m#variable-isize)**  |
| const [DislocationDynamicsBase](structmodel_1_1_dislocation_dynamics_base)< dim > & | **[ddBase](structmodel_1_1_cluster_dynamics_f_e_m#variable-ddbase)**  |
| const [ClusterDynamicsParameters](structmodel_1_1_cluster_dynamics_parameters)< dim > & | **[cdp](structmodel_1_1_cluster_dynamics_f_e_m#variable-cdp)**  |
| const [InvDscaling](structmodel_1_1_inv_dscaling)< dim > | **[iDs](structmodel_1_1_cluster_dynamics_f_e_m#variable-ids)**  |
| const Eigen::Matrix< double, [mSize](structmodel_1_1_cluster_dynamics_f_e_m#variable-msize), [mSize](structmodel_1_1_cluster_dynamics_f_e_m#variable-msize) > | **[invTrD](structmodel_1_1_cluster_dynamics_f_e_m#variable-invtrd)**  |
| [MobileTrialType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-mobiletrialtype) | **[mobileClusters](structmodel_1_1_cluster_dynamics_f_e_m#variable-mobileclusters)**  |
| [MobileGradType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-mobilegradtype) | **[mobileGrad](structmodel_1_1_cluster_dynamics_f_e_m#variable-mobilegrad)**  |
| [MobileFluxType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-mobilefluxtype) | **[mobileFlux](structmodel_1_1_cluster_dynamics_f_e_m#variable-mobileflux)**  |
| [ImmobileTrialType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-immobiletrialtype) | **[immobileClusters](structmodel_1_1_cluster_dynamics_f_e_m#variable-immobileclusters)**  |
| const int | **[nodeListInternalExternal](structmodel_1_1_cluster_dynamics_f_e_m#variable-nodelistinternalexternal)**  |
| [MobileIncrementTrialType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-mobileincrementtrialtype) | **[mobileClustersIncrement](structmodel_1_1_cluster_dynamics_f_e_m#variable-mobileclustersincrement)**  |
| [VolumeIntegrationDomainType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-volumeintegrationdomaintype) | **[dV](structmodel_1_1_cluster_dynamics_f_e_m#variable-dv)**  |
| [MobileBilinearWeakFormType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-mobilebilinearweakformtype) | **[mBWF](structmodel_1_1_cluster_dynamics_f_e_m#variable-mbwf)**  |
| [MobileIncrementBilinearWeakFormType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-mobileincrementbilinearweakformtype) | **[dmBWF](structmodel_1_1_cluster_dynamics_f_e_m#variable-dmbwf)**  |
| [MobileSolverType](structmodel_1_1_cluster_dynamics_f_e_m#typedef-mobilesolvertype) | **[mSolver](structmodel_1_1_cluster_dynamics_f_e_m#variable-msolver)**  |
| bool | **[solverInitialized](structmodel_1_1_cluster_dynamics_f_e_m#variable-solverinitialized)**  |
| const Eigen::VectorXd | **[cascadeGlobalProduction](structmodel_1_1_cluster_dynamics_f_e_m#variable-cascadeglobalproduction)**  |

## Detailed Description

```cpp
template <int dim>
struct model::ClusterDynamicsFEM;
```

## Public Types Documentation

### typedef MatrixDim

```cpp
typedef MicrostructureBase<dim>::MatrixDim model::ClusterDynamicsFEM< dim >::MatrixDim;
```


### typedef VectorDim

```cpp
typedef MicrostructureBase<dim>::VectorDim model::ClusterDynamicsFEM< dim >::VectorDim;
```


### typedef ElementType

```cpp
typedef MicrostructureBase<dim>::ElementType model::ClusterDynamicsFEM< dim >::ElementType;
```


### typedef SimplexDim

```cpp
typedef MicrostructureBase<dim>::SimplexDim model::ClusterDynamicsFEM< dim >::SimplexDim;
```


### typedef NodeType

```cpp
typedef MicrostructureBase<dim>::NodeType model::ClusterDynamicsFEM< dim >::NodeType;
```


### typedef VectorMSize

```cpp
typedef MicrostructureBase<dim>::VectorMSize model::ClusterDynamicsFEM< dim >::VectorMSize;
```


### typedef FiniteElementType

```cpp
typedef FiniteElement<ElementType> model::ClusterDynamicsFEM< dim >::FiniteElementType;
```


### typedef VolumeIntegrationDomainType

```cpp
typedef IntegrationDomain<FiniteElementType,0,dVorder,GaussLegendre> model::ClusterDynamicsFEM< dim >::VolumeIntegrationDomainType;
```


### typedef MobileTrialType

```cpp
typedef TrialFunction<'m',mSize,FiniteElementType> model::ClusterDynamicsFEM< dim >::MobileTrialType;
```


### typedef ImmobileTrialType

```cpp
typedef TrialFunction<'i',iSize,FiniteElementType> model::ClusterDynamicsFEM< dim >::ImmobileTrialType;
```


### typedef MobileGradType

```cpp
typedef TrialGrad<MobileTrialType> model::ClusterDynamicsFEM< dim >::MobileGradType;
```


### typedef MobileFluxType

```cpp
typedef TrialProd<FluxMatrix<dim>,MobileGradType> model::ClusterDynamicsFEM< dim >::MobileFluxType;
```


### typedef MobileTestType

```cpp
typedef TrialProd<InvDscaling<dim>,MobileTrialType> model::ClusterDynamicsFEM< dim >::MobileTestType;
```


### typedef MobileTestGradType

```cpp
typedef TrialGrad<MobileTestType> model::ClusterDynamicsFEM< dim >::MobileTestGradType;
```


### typedef MobileBilinearFormType

```cpp
typedef BilinearForm<MobileTestGradType,TrialProd<Constant<double,1,1>,MobileFluxType> > model::ClusterDynamicsFEM< dim >::MobileBilinearFormType;
```


### typedef MobileBilinearWeakFormType

```cpp
typedef BilinearWeakForm<MobileBilinearFormType,VolumeIntegrationDomainType> model::ClusterDynamicsFEM< dim >::MobileBilinearWeakFormType;
```


### typedef MobileIncrementTrialType

```cpp
typedef TrialFunction<'d',mSize,FiniteElementType> model::ClusterDynamicsFEM< dim >::MobileIncrementTrialType;
```


### typedef MobileIncrementTestType

```cpp
typedef TrialProd<InvDscaling<dim>,MobileIncrementTrialType> model::ClusterDynamicsFEM< dim >::MobileIncrementTestType;
```


### typedef MobileIncrementTestGradType

```cpp
typedef TrialGrad<MobileIncrementTestType> model::ClusterDynamicsFEM< dim >::MobileIncrementTestGradType;
```


### typedef MobileIncrementGradType

```cpp
typedef TrialGrad<MobileIncrementTrialType> model::ClusterDynamicsFEM< dim >::MobileIncrementGradType;
```


### typedef MobileIncrementFluxType

```cpp
typedef TrialProd<FluxMatrix<dim>,MobileIncrementGradType> model::ClusterDynamicsFEM< dim >::MobileIncrementFluxType;
```


### typedef MobileIncrementBilinearFormType

```cpp
typedef BilinearForm<MobileIncrementTestGradType,TrialProd<Constant<double,1,1>,MobileIncrementFluxType> > model::ClusterDynamicsFEM< dim >::MobileIncrementBilinearFormType;
```


### typedef MobileIncrementBilinearWeakFormType

```cpp
typedef BilinearWeakForm<MobileIncrementBilinearFormType,VolumeIntegrationDomainType> model::ClusterDynamicsFEM< dim >::MobileIncrementBilinearWeakFormType;
```


### typedef SparseMatrixType

```cpp
typedef Eigen::SparseMatrix<double,Eigen::RowMajor> model::ClusterDynamicsFEM< dim >::SparseMatrixType;
```


### typedef LltSolverType

```cpp
typedef Eigen::CholmodSupernodalLLT<SparseMatrixType> model::ClusterDynamicsFEM< dim >::LltSolverType;
```


### typedef LltSolverType

```cpp
typedef Eigen::SimplicialLLT<SparseMatrixType> model::ClusterDynamicsFEM< dim >::LltSolverType;
```


### typedef LuSolverType

```cpp
typedef Eigen::UmfPackLU<SparseMatrixType> model::ClusterDynamicsFEM< dim >::LuSolverType;
```


### typedef LuSolverType

```cpp
typedef Eigen::SparseLU<SparseMatrixType> model::ClusterDynamicsFEM< dim >::LuSolverType;
```


### typedef MobileSolverType

```cpp
typedef FixedDirichletSolver<LltSolverType,Eigen::ConjugateGradient<SparseMatrixType> > model::ClusterDynamicsFEM< dim >::MobileSolverType;
```


### typedef MobileReactionSolverType

```cpp
typedef FixedDirichletSolver<LuSolverType,Eigen::BiCGSTAB<SparseMatrixType> > model::ClusterDynamicsFEM< dim >::MobileReactionSolverType;
```


## Public Functions Documentation

### function ClusterDynamicsFEM

```cpp
ClusterDynamicsFEM(
    const DislocationDynamicsBase< dim > & ddBase_in,
    const ClusterDynamicsParameters< dim > & cdp_in
)
```


### function solveMobileClusters

```cpp
void solveMobileClusters()
```


### function solveImmobileClusters

```cpp
void solveImmobileClusters()
```


### function solve

```cpp
void solve()
```


### function initializeConfiguration

```cpp
void initializeConfiguration(
    const DDconfigIO< dim > & configIO,
    const std::ofstream & f_file,
    const std::ofstream & F_labels
)
```


### function initializeSolver

```cpp
void initializeSolver()
```


### function inelasticDisplacementRate

```cpp
VectorDim inelasticDisplacementRate(
    const VectorDim & x,
    const NodeType * const node,
    const ElementType * const ele,
    const SimplexDim * const guess
) const
```


## Public Attributes Documentation

### variable dVorder

```cpp
static constexpr int dVorder =4;
```


### variable mSize

```cpp
static constexpr int mSize =ClusterDynamicsParameters<dim>::mSize;
```


### variable iSize

```cpp
static constexpr int iSize =ClusterDynamicsParameters<dim>::iSize;
```


### variable ddBase

```cpp
const DislocationDynamicsBase< dim > & ddBase;
```


### variable cdp

```cpp
const ClusterDynamicsParameters< dim > & cdp;
```


### variable iDs

```cpp
const InvDscaling< dim > iDs;
```


### variable invTrD

```cpp
const Eigen::Matrix< double, mSize, mSize > invTrD;
```


### variable mobileClusters

```cpp
MobileTrialType mobileClusters;
```


### variable mobileGrad

```cpp
MobileGradType mobileGrad;
```


### variable mobileFlux

```cpp
MobileFluxType mobileFlux;
```


### variable immobileClusters

```cpp
ImmobileTrialType immobileClusters;
```


### variable nodeListInternalExternal

```cpp
const int nodeListInternalExternal;
```


### variable mobileClustersIncrement

```cpp
MobileIncrementTrialType mobileClustersIncrement;
```


### variable dV

```cpp
VolumeIntegrationDomainType dV;
```


### variable mBWF

```cpp
MobileBilinearWeakFormType mBWF;
```


### variable dmBWF

```cpp
MobileIncrementBilinearWeakFormType dmBWF;
```


### variable mSolver

```cpp
MobileSolverType mSolver;
```


### variable solverInitialized

```cpp
bool solverInitialized;
```


### variable cascadeGlobalProduction

```cpp
const Eigen::VectorXd cascadeGlobalProduction;
```


-------------------------------

Updated on 2026-07-29 at 15:48:48 +0000
