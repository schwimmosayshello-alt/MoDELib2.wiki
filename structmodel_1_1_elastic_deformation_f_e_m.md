---

![Diagram](images/structmodel_1_1_elastic_deformation_f_e_m__coll__graph.jpg)
title: model::ElasticDeformationFEM

---

# model::ElasticDeformationFEM



 [More...](#detailed-description)


`#include <ElasticDeformationFEM.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [DislocationDynamicsBase](structmodel_1_1_dislocation_dynamics_base)< dim >::[ElementType](structmodel_1_1_elastic_deformation_f_e_m#typedef-elementtype) | **[ElementType](structmodel_1_1_elastic_deformation_f_e_m#typedef-elementtype)**  |
| typedef [DislocationDynamicsBase](structmodel_1_1_dislocation_dynamics_base)< dim >::[VectorDim](structmodel_1_1_elastic_deformation_f_e_m#typedef-vectordim) | **[VectorDim](structmodel_1_1_elastic_deformation_f_e_m#typedef-vectordim)**  |
| typedef [DislocationDynamicsBase](structmodel_1_1_dislocation_dynamics_base)< dim >::[MatrixDim](structmodel_1_1_elastic_deformation_f_e_m#typedef-matrixdim) | **[MatrixDim](structmodel_1_1_elastic_deformation_f_e_m#typedef-matrixdim)**  |
| typedef [FiniteElement](classmodel_1_1_finite_element)< [ElementType](structmodel_1_1_elastic_deformation_f_e_m#typedef-elementtype) > | **[FiniteElementType](structmodel_1_1_elastic_deformation_f_e_m#typedef-finiteelementtype)**  |
| typedef [TrialFunction](classmodel_1_1_trial_function)< '[u](structmodel_1_1_elastic_deformation_f_e_m#variable-u)', dim, [FiniteElementType](structmodel_1_1_elastic_deformation_f_e_m#typedef-finiteelementtype) > | **[TrialFunctionType](structmodel_1_1_elastic_deformation_f_e_m#typedef-trialfunctiontype)**  |
| typedef [TrialGrad](classmodel_1_1_trial_grad)< [TrialFunctionType](structmodel_1_1_elastic_deformation_f_e_m#typedef-trialfunctiontype) > | **[TrialGradType](structmodel_1_1_elastic_deformation_f_e_m#typedef-trialgradtype)**  |
| typedef [TrialDef](structmodel_1_1_trial_def)< [TrialFunctionType](structmodel_1_1_elastic_deformation_f_e_m#typedef-trialfunctiontype) > | **[TrialDefType](structmodel_1_1_elastic_deformation_f_e_m#typedef-trialdeftype)**  |
| typedef Eigen::Matrix< double, dim *(dim+1)/2, dim *(dim+1)/2 > | **[CmatrixType](structmodel_1_1_elastic_deformation_f_e_m#typedef-cmatrixtype)**  |
| typedef [Constant](structmodel_1_1_constant)< [CmatrixType](structmodel_1_1_elastic_deformation_f_e_m#typedef-cmatrixtype), dim *(dim+1)/2, dim *(dim+1)/2 > | **[CconstantType](structmodel_1_1_elastic_deformation_f_e_m#typedef-cconstanttype)**  |
| typedef [TrialProd](structmodel_1_1_trial_prod)< [CconstantType](structmodel_1_1_elastic_deformation_f_e_m#typedef-cconstanttype), [TrialDefType](structmodel_1_1_elastic_deformation_f_e_m#typedef-trialdeftype) > | **[TrialStressType](structmodel_1_1_elastic_deformation_f_e_m#typedef-trialstresstype)**  |
| typedef [BilinearForm](structmodel_1_1_bilinear_form)< [TrialDefType](structmodel_1_1_elastic_deformation_f_e_m#typedef-trialdeftype), [TrialStressType](structmodel_1_1_elastic_deformation_f_e_m#typedef-trialstresstype) > | **[BilinearFormType](structmodel_1_1_elastic_deformation_f_e_m#typedef-bilinearformtype)**  |
| typedef [IntegrationDomain](structmodel_1_1_integration_domain)< [FiniteElementType](structmodel_1_1_elastic_deformation_f_e_m#typedef-finiteelementtype), 0, 4, [GaussLegendre](structmodel_1_1_gauss_legendre) > | **[IntegrationDomainType](structmodel_1_1_elastic_deformation_f_e_m#typedef-integrationdomaintype)**  |
| typedef [BilinearWeakForm](structmodel_1_1_bilinear_weak_form)< [BilinearFormType](structmodel_1_1_elastic_deformation_f_e_m#typedef-bilinearformtype), [IntegrationDomainType](structmodel_1_1_elastic_deformation_f_e_m#typedef-integrationdomaintype) > | **[BilinearWeakFormType](structmodel_1_1_elastic_deformation_f_e_m#typedef-bilinearweakformtype)**  |
| typedef Eigen::SparseMatrix< double > | **[SparseMatrixType](structmodel_1_1_elastic_deformation_f_e_m#typedef-sparsematrixtype)**  |
| typedef [Quadrature](structmodel_1_1_quadrature)< dim, 4, [GaussLegendre](structmodel_1_1_gauss_legendre) > | **[MomentumQuadratureType](structmodel_1_1_elastic_deformation_f_e_m#typedef-momentumquadraturetype)**  |
| typedef Eigen::Matrix< double, 2 *dim, dim *ElementType::nodesPerElement > | **[MomentumMatrixType](structmodel_1_1_elastic_deformation_f_e_m#typedef-momentummatrixtype)**  |
| typedef [TrialFunction](classmodel_1_1_trial_function)< '[z](structmodel_1_1_elastic_deformation_f_e_m#variable-z)', dim, [FiniteElementType](structmodel_1_1_elastic_deformation_f_e_m#typedef-finiteelementtype) > | **[DiffusiveTrialType](structmodel_1_1_elastic_deformation_f_e_m#typedef-diffusivetrialtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [MomentumMatrixType](structmodel_1_1_elastic_deformation_f_e_m#typedef-momentummatrixtype) | **[elementMomentumKernelMatrix](structmodel_1_1_elastic_deformation_f_e_m#function-elementmomentumkernelmatrix)**(const [VectorDim](structmodel_1_1_elastic_deformation_f_e_m#typedef-vectordim) & abscissa, const [ElementType](structmodel_1_1_elastic_deformation_f_e_m#typedef-elementtype) & ele) const |
| [MomentumMatrixType](structmodel_1_1_elastic_deformation_f_e_m#typedef-momentummatrixtype) | **[elementMomentumMatrix](structmodel_1_1_elastic_deformation_f_e_m#function-elementmomentummatrix)**(const [ElementType](structmodel_1_1_elastic_deformation_f_e_m#typedef-elementtype) & ele) const |
| | **[ElasticDeformationFEM](structmodel_1_1_elastic_deformation_f_e_m#function-elasticdeformationfem)**([DislocationDynamicsBase](structmodel_1_1_dislocation_dynamics_base)< dim > & ddBase_in) |
| [CmatrixType](structmodel_1_1_elastic_deformation_f_e_m#typedef-cmatrixtype) | **[get_C](structmodel_1_1_elastic_deformation_f_e_m#function-get-c)**(const double & mu, const double & nu) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[dofPerNode](structmodel_1_1_elastic_deformation_f_e_m#variable-dofpernode)**  |
| [DislocationDynamicsBase](structmodel_1_1_dislocation_dynamics_base)< dim > & | **[ddBase](structmodel_1_1_elastic_deformation_f_e_m#variable-ddbase)**  |
| [CmatrixType](structmodel_1_1_elastic_deformation_f_e_m#typedef-cmatrixtype) | **[C](structmodel_1_1_elastic_deformation_f_e_m#variable-c)**  |
| [TrialFunctionType](structmodel_1_1_elastic_deformation_f_e_m#typedef-trialfunctiontype) | **[u](structmodel_1_1_elastic_deformation_f_e_m#variable-u)**  |
| [TrialGradType](structmodel_1_1_elastic_deformation_f_e_m#typedef-trialgradtype) | **[b](structmodel_1_1_elastic_deformation_f_e_m#variable-b)**  |
| [TrialDefType](structmodel_1_1_elastic_deformation_f_e_m#typedef-trialdeftype) | **[e](structmodel_1_1_elastic_deformation_f_e_m#variable-e)**  |
| [TrialStressType](structmodel_1_1_elastic_deformation_f_e_m#typedef-trialstresstype) | **[s](structmodel_1_1_elastic_deformation_f_e_m#variable-s)**  |
| [IntegrationDomainType](structmodel_1_1_elastic_deformation_f_e_m#typedef-integrationdomaintype) | **[dV](structmodel_1_1_elastic_deformation_f_e_m#variable-dv)**  |
| [BilinearWeakFormType](structmodel_1_1_elastic_deformation_f_e_m#typedef-bilinearweakformtype) | **[bWF](structmodel_1_1_elastic_deformation_f_e_m#variable-bwf)**  |
| [SparseMatrixType](structmodel_1_1_elastic_deformation_f_e_m#typedef-sparsematrixtype) | **[A](structmodel_1_1_elastic_deformation_f_e_m#variable-a)**  |
| [DiffusiveTrialType](structmodel_1_1_elastic_deformation_f_e_m#typedef-diffusivetrialtype) | **[z](structmodel_1_1_elastic_deformation_f_e_m#variable-z)**  |

## Detailed Description

```cpp
template <int dim>
struct model::ElasticDeformationFEM;
```

## Public Types Documentation

### typedef ElementType

```cpp
typedef DislocationDynamicsBase<dim>::ElementType model::ElasticDeformationFEM< dim >::ElementType;
```


### typedef VectorDim

```cpp
typedef DislocationDynamicsBase<dim>::VectorDim model::ElasticDeformationFEM< dim >::VectorDim;
```


### typedef MatrixDim

```cpp
typedef DislocationDynamicsBase<dim>::MatrixDim model::ElasticDeformationFEM< dim >::MatrixDim;
```


### typedef FiniteElementType

```cpp
typedef FiniteElement<ElementType> model::ElasticDeformationFEM< dim >::FiniteElementType;
```


### typedef TrialFunctionType

```cpp
typedef TrialFunction<'u',dim,FiniteElementType> model::ElasticDeformationFEM< dim >::TrialFunctionType;
```


### typedef TrialGradType

```cpp
typedef TrialGrad<TrialFunctionType> model::ElasticDeformationFEM< dim >::TrialGradType;
```


### typedef TrialDefType

```cpp
typedef TrialDef<TrialFunctionType> model::ElasticDeformationFEM< dim >::TrialDefType;
```


### typedef CmatrixType

```cpp
typedef Eigen::Matrix<double,dim*(dim+1)/2,dim*(dim+1)/2> model::ElasticDeformationFEM< dim >::CmatrixType;
```


### typedef CconstantType

```cpp
typedef Constant<CmatrixType,dim*(dim+1)/2,dim*(dim+1)/2> model::ElasticDeformationFEM< dim >::CconstantType;
```


### typedef TrialStressType

```cpp
typedef TrialProd<CconstantType,TrialDefType> model::ElasticDeformationFEM< dim >::TrialStressType;
```


### typedef BilinearFormType

```cpp
typedef BilinearForm<TrialDefType,TrialStressType> model::ElasticDeformationFEM< dim >::BilinearFormType;
```


### typedef IntegrationDomainType

```cpp
typedef IntegrationDomain<FiniteElementType,0,4,GaussLegendre> model::ElasticDeformationFEM< dim >::IntegrationDomainType;
```


### typedef BilinearWeakFormType

```cpp
typedef BilinearWeakForm<BilinearFormType,IntegrationDomainType> model::ElasticDeformationFEM< dim >::BilinearWeakFormType;
```


### typedef SparseMatrixType

```cpp
typedef Eigen::SparseMatrix<double> model::ElasticDeformationFEM< dim >::SparseMatrixType;
```


### typedef MomentumQuadratureType

```cpp
typedef Quadrature<dim,4,GaussLegendre> model::ElasticDeformationFEM< dim >::MomentumQuadratureType;
```


### typedef MomentumMatrixType

```cpp
typedef Eigen::Matrix<double,2*dim,dim*ElementType::nodesPerElement> model::ElasticDeformationFEM< dim >::MomentumMatrixType;
```


### typedef DiffusiveTrialType

```cpp
typedef TrialFunction<'z',dim,FiniteElementType> model::ElasticDeformationFEM< dim >::DiffusiveTrialType;
```


## Public Functions Documentation

### function elementMomentumKernelMatrix

```cpp
MomentumMatrixType elementMomentumKernelMatrix(
    const VectorDim & abscissa,
    const ElementType & ele
) const
```


### function elementMomentumMatrix

```cpp
MomentumMatrixType elementMomentumMatrix(
    const ElementType & ele
) const
```


### function ElasticDeformationFEM

```cpp
ElasticDeformationFEM(
    DislocationDynamicsBase< dim > & ddBase_in
)
```


### function get_C

```cpp
CmatrixType get_C(
    const double & mu,
    const double & nu
) const
```


## Public Attributes Documentation

### variable dofPerNode

```cpp
static constexpr static int dofPerNode =TypeTraits<TrialFunctionType>::dofPerNode;
```


### variable ddBase

```cpp
DislocationDynamicsBase< dim > & ddBase;
```


### variable C

```cpp
CmatrixType C;
```


### variable u

```cpp
TrialFunctionType u;
```


### variable b

```cpp
TrialGradType b;
```


### variable e

```cpp
TrialDefType e;
```


### variable s

```cpp
TrialStressType s;
```


### variable dV

```cpp
IntegrationDomainType dV;
```


### variable bWF

```cpp
BilinearWeakFormType bWF;
```


### variable A

```cpp
SparseMatrixType A;
```


### variable z

```cpp
DiffusiveTrialType z;
```


-------------------------------

Updated on 2026-08-28 at 17:54:00 +0000
