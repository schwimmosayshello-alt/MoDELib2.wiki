---
title: model::ClusterDynamicsFEM

---

# model::ClusterDynamicsFEM



 [More...](#detailed-description)


`#include <ClusterDynamicsFEM.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [MicrostructureBase](Classes/structmodel_1_1_microstructure_base.md)< dim >::[MatrixDim](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-matrixdim) | **[MatrixDim](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-matrixdim)**  |
| typedef [MicrostructureBase](Classes/structmodel_1_1_microstructure_base.md)< dim >::[VectorDim](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-vectordim) | **[VectorDim](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-vectordim)**  |
| typedef [MicrostructureBase](Classes/structmodel_1_1_microstructure_base.md)< dim >::[ElementType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-elementtype) | **[ElementType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-elementtype)**  |
| typedef [MicrostructureBase](Classes/structmodel_1_1_microstructure_base.md)< dim >::[SimplexDim](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-simplexdim) | **[SimplexDim](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-simplexdim)**  |
| typedef [MicrostructureBase](Classes/structmodel_1_1_microstructure_base.md)< dim >::[NodeType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-nodetype) | **[NodeType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-nodetype)**  |
| typedef [MicrostructureBase](Classes/structmodel_1_1_microstructure_base.md)< dim >::[VectorMSize](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-vectormsize) | **[VectorMSize](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-vectormsize)**  |
| typedef [FiniteElement](Classes/classmodel_1_1_finite_element.md)< [ElementType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-elementtype) > | **[FiniteElementType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-finiteelementtype)**  |
| typedef [IntegrationDomain](Classes/structmodel_1_1_integration_domain.md)< [FiniteElementType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-finiteelementtype), 0, [dVorder](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#variable-dvorder), [GaussLegendre](Classes/structmodel_1_1_gauss_legendre.md) > | **[VolumeIntegrationDomainType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-volumeintegrationdomaintype)**  |
| typedef [TrialFunction](Classes/classmodel_1_1_trial_function.md)< '[m](Files/triangle_8cpp.md#function-m)', [mSize](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#variable-msize), [FiniteElementType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-finiteelementtype) > | **[MobileTrialType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-mobiletrialtype)**  |
| typedef [TrialFunction](Classes/classmodel_1_1_trial_function.md)< '[i](Files/triangle_8cpp.md#variable-i)', [iSize](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#variable-isize), [FiniteElementType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-finiteelementtype) > | **[ImmobileTrialType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-immobiletrialtype)**  |
| typedef [TrialGrad](Classes/classmodel_1_1_trial_grad.md)< [MobileTrialType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-mobiletrialtype) > | **[MobileGradType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-mobilegradtype)**  |
| typedef [TrialProd](Classes/structmodel_1_1_trial_prod.md)< [FluxMatrix](Classes/structmodel_1_1_flux_matrix.md)< dim >, [MobileGradType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-mobilegradtype) > | **[MobileFluxType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-mobilefluxtype)**  |
| typedef [TrialProd](Classes/structmodel_1_1_trial_prod.md)< [InvDscaling](Classes/structmodel_1_1_inv_dscaling.md)< dim >, [MobileTrialType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-mobiletrialtype) > | **[MobileTestType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-mobiletesttype)**  |
| typedef [TrialGrad](Classes/classmodel_1_1_trial_grad.md)< [MobileTestType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-mobiletesttype) > | **[MobileTestGradType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-mobiletestgradtype)**  |
| typedef [BilinearForm](Classes/structmodel_1_1_bilinear_form.md)< [MobileTestGradType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-mobiletestgradtype), [TrialProd](Classes/structmodel_1_1_trial_prod.md)< [Constant](Classes/structmodel_1_1_constant.md)< double, 1, 1 >, [MobileFluxType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-mobilefluxtype) > > | **[MobileBilinearFormType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-mobilebilinearformtype)**  |
| typedef [BilinearWeakForm](Classes/structmodel_1_1_bilinear_weak_form.md)< [MobileBilinearFormType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-mobilebilinearformtype), [VolumeIntegrationDomainType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-volumeintegrationdomaintype) > | **[MobileBilinearWeakFormType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-mobilebilinearweakformtype)**  |
| typedef [TrialFunction](Classes/classmodel_1_1_trial_function.md)< 'd', [mSize](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#variable-msize), [FiniteElementType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-finiteelementtype) > | **[MobileIncrementTrialType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-mobileincrementtrialtype)**  |
| typedef [TrialProd](Classes/structmodel_1_1_trial_prod.md)< [InvDscaling](Classes/structmodel_1_1_inv_dscaling.md)< dim >, [MobileIncrementTrialType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-mobileincrementtrialtype) > | **[MobileIncrementTestType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-mobileincrementtesttype)**  |
| typedef [TrialGrad](Classes/classmodel_1_1_trial_grad.md)< [MobileIncrementTestType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-mobileincrementtesttype) > | **[MobileIncrementTestGradType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-mobileincrementtestgradtype)**  |
| typedef [TrialGrad](Classes/classmodel_1_1_trial_grad.md)< [MobileIncrementTrialType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-mobileincrementtrialtype) > | **[MobileIncrementGradType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-mobileincrementgradtype)**  |
| typedef [TrialProd](Classes/structmodel_1_1_trial_prod.md)< [FluxMatrix](Classes/structmodel_1_1_flux_matrix.md)< dim >, [MobileIncrementGradType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-mobileincrementgradtype) > | **[MobileIncrementFluxType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-mobileincrementfluxtype)**  |
| typedef [BilinearForm](Classes/structmodel_1_1_bilinear_form.md)< [MobileIncrementTestGradType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-mobileincrementtestgradtype), [TrialProd](Classes/structmodel_1_1_trial_prod.md)< [Constant](Classes/structmodel_1_1_constant.md)< double, 1, 1 >, [MobileIncrementFluxType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-mobileincrementfluxtype) > > | **[MobileIncrementBilinearFormType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-mobileincrementbilinearformtype)**  |
| typedef [BilinearWeakForm](Classes/structmodel_1_1_bilinear_weak_form.md)< [MobileIncrementBilinearFormType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-mobileincrementbilinearformtype), [VolumeIntegrationDomainType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-volumeintegrationdomaintype) > | **[MobileIncrementBilinearWeakFormType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-mobileincrementbilinearweakformtype)**  |
| typedef Eigen::SparseMatrix< double, Eigen::RowMajor > | **[SparseMatrixType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-sparsematrixtype)**  |
| typedef Eigen::CholmodSupernodalLLT< [SparseMatrixType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-sparsematrixtype) > | **[LltSolverType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-lltsolvertype)**  |
| typedef Eigen::SimplicialLLT< [SparseMatrixType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-sparsematrixtype) > | **[LltSolverType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-lltsolvertype)**  |
| typedef Eigen::UmfPackLU< [SparseMatrixType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-sparsematrixtype) > | **[LuSolverType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-lusolvertype)**  |
| typedef Eigen::SparseLU< [SparseMatrixType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-sparsematrixtype) > | **[LuSolverType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-lusolvertype)**  |
| typedef [FixedDirichletSolver](Classes/classmodel_1_1_fixed_dirichlet_solver.md)< [LltSolverType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-lltsolvertype), Eigen::ConjugateGradient< [SparseMatrixType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-sparsematrixtype) > > | **[MobileSolverType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-mobilesolvertype)**  |
| typedef [FixedDirichletSolver](Classes/classmodel_1_1_fixed_dirichlet_solver.md)< [LuSolverType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-lusolvertype), Eigen::BiCGSTAB< [SparseMatrixType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-sparsematrixtype) > > | **[MobileReactionSolverType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-mobilereactionsolvertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[ClusterDynamicsFEM](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#function-clusterdynamicsfem)**(const [DislocationDynamicsBase](Classes/structmodel_1_1_dislocation_dynamics_base.md)< dim > & ddBase_in, const [ClusterDynamicsParameters](Classes/structmodel_1_1_cluster_dynamics_parameters.md)< dim > & cdp_in) |
| void | **[solveMobileClusters](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#function-solvemobileclusters)**() |
| void | **[solveImmobileClusters](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#function-solveimmobileclusters)**() |
| void | **[solve](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#function-solve)**() |
| void | **[initializeConfiguration](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#function-initializeconfiguration)**(const [DDconfigIO](Classes/classmodel_1_1_d_dconfig_i_o.md)< dim > & configIO, const std::ofstream & f_file, const std::ofstream & F_labels) |
| void | **[initializeSolver](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#function-initializesolver)**() |
| [VectorDim](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-vectordim) | **[inelasticDisplacementRate](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#function-inelasticdisplacementrate)**(const [VectorDim](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-vectordim) & x, const [NodeType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-nodetype) * const node, const [ElementType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-elementtype) * const ele, const [SimplexDim](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-simplexdim) * const guess) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dVorder](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#variable-dvorder)**  |
| constexpr int | **[mSize](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#variable-msize)**  |
| constexpr int | **[iSize](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#variable-isize)**  |
| const [DislocationDynamicsBase](Classes/structmodel_1_1_dislocation_dynamics_base.md)< dim > & | **[ddBase](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#variable-ddbase)**  |
| const [ClusterDynamicsParameters](Classes/structmodel_1_1_cluster_dynamics_parameters.md)< dim > & | **[cdp](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#variable-cdp)**  |
| const [InvDscaling](Classes/structmodel_1_1_inv_dscaling.md)< dim > | **[iDs](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#variable-ids)**  |
| const Eigen::Matrix< double, [mSize](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#variable-msize), [mSize](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#variable-msize) > | **[invTrD](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#variable-invtrd)**  |
| [MobileTrialType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-mobiletrialtype) | **[mobileClusters](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#variable-mobileclusters)**  |
| [MobileGradType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-mobilegradtype) | **[mobileGrad](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#variable-mobilegrad)**  |
| [MobileFluxType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-mobilefluxtype) | **[mobileFlux](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#variable-mobileflux)**  |
| [ImmobileTrialType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-immobiletrialtype) | **[immobileClusters](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#variable-immobileclusters)**  |
| const int | **[nodeListInternalExternal](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#variable-nodelistinternalexternal)**  |
| [MobileIncrementTrialType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-mobileincrementtrialtype) | **[mobileClustersIncrement](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#variable-mobileclustersincrement)**  |
| [VolumeIntegrationDomainType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-volumeintegrationdomaintype) | **[dV](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#variable-dv)**  |
| [MobileBilinearWeakFormType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-mobilebilinearweakformtype) | **[mBWF](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#variable-mbwf)**  |
| [MobileIncrementBilinearWeakFormType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-mobileincrementbilinearweakformtype) | **[dmBWF](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#variable-dmbwf)**  |
| [MobileSolverType](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#typedef-mobilesolvertype) | **[mSolver](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#variable-msolver)**  |
| bool | **[solverInitialized](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#variable-solverinitialized)**  |
| const Eigen::VectorXd | **[cascadeGlobalProduction](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md#variable-cascadeglobalproduction)**  |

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

Updated on 2026-07-21 at 19:11:20 +0000