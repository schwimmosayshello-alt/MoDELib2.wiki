---
title: model::ElasticDeformationFEM

---

# model::ElasticDeformationFEM



 [More...](#detailed-description)


`#include <ElasticDeformationFEM.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [DislocationDynamicsBase](Classes/structmodel_1_1_dislocation_dynamics_base.md)< dim >::[ElementType](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#typedef-elementtype) | **[ElementType](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#typedef-elementtype)**  |
| typedef [DislocationDynamicsBase](Classes/structmodel_1_1_dislocation_dynamics_base.md)< dim >::[VectorDim](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#typedef-vectordim) | **[VectorDim](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#typedef-vectordim)**  |
| typedef [DislocationDynamicsBase](Classes/structmodel_1_1_dislocation_dynamics_base.md)< dim >::[MatrixDim](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#typedef-matrixdim) | **[MatrixDim](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#typedef-matrixdim)**  |
| typedef [FiniteElement](Classes/classmodel_1_1_finite_element.md)< [ElementType](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#typedef-elementtype) > | **[FiniteElementType](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#typedef-finiteelementtype)**  |
| typedef [TrialFunction](Classes/classmodel_1_1_trial_function.md)< '[u](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#variable-u)', dim, [FiniteElementType](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#typedef-finiteelementtype) > | **[TrialFunctionType](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#typedef-trialfunctiontype)**  |
| typedef [TrialGrad](Classes/classmodel_1_1_trial_grad.md)< [TrialFunctionType](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#typedef-trialfunctiontype) > | **[TrialGradType](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#typedef-trialgradtype)**  |
| typedef [TrialDef](Classes/structmodel_1_1_trial_def.md)< [TrialFunctionType](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#typedef-trialfunctiontype) > | **[TrialDefType](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#typedef-trialdeftype)**  |
| typedef Eigen::Matrix< double, dim *(dim+1)/2, dim *(dim+1)/2 > | **[CmatrixType](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#typedef-cmatrixtype)**  |
| typedef [Constant](Classes/structmodel_1_1_constant.md)< [CmatrixType](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#typedef-cmatrixtype), dim *(dim+1)/2, dim *(dim+1)/2 > | **[CconstantType](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#typedef-cconstanttype)**  |
| typedef [TrialProd](Classes/structmodel_1_1_trial_prod.md)< [CconstantType](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#typedef-cconstanttype), [TrialDefType](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#typedef-trialdeftype) > | **[TrialStressType](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#typedef-trialstresstype)**  |
| typedef [BilinearForm](Classes/structmodel_1_1_bilinear_form.md)< [TrialDefType](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#typedef-trialdeftype), [TrialStressType](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#typedef-trialstresstype) > | **[BilinearFormType](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#typedef-bilinearformtype)**  |
| typedef [IntegrationDomain](Classes/structmodel_1_1_integration_domain.md)< [FiniteElementType](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#typedef-finiteelementtype), 0, 4, [GaussLegendre](Classes/structmodel_1_1_gauss_legendre.md) > | **[IntegrationDomainType](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#typedef-integrationdomaintype)**  |
| typedef [BilinearWeakForm](Classes/structmodel_1_1_bilinear_weak_form.md)< [BilinearFormType](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#typedef-bilinearformtype), [IntegrationDomainType](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#typedef-integrationdomaintype) > | **[BilinearWeakFormType](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#typedef-bilinearweakformtype)**  |
| typedef Eigen::SparseMatrix< double > | **[SparseMatrixType](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#typedef-sparsematrixtype)**  |
| typedef [Quadrature](Classes/structmodel_1_1_quadrature.md)< dim, 4, [GaussLegendre](Classes/structmodel_1_1_gauss_legendre.md) > | **[MomentumQuadratureType](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#typedef-momentumquadraturetype)**  |
| typedef Eigen::Matrix< double, 2 *dim, dim *ElementType::nodesPerElement > | **[MomentumMatrixType](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#typedef-momentummatrixtype)**  |
| typedef [TrialFunction](Classes/classmodel_1_1_trial_function.md)< '[z](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#variable-z)', dim, [FiniteElementType](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#typedef-finiteelementtype) > | **[DiffusiveTrialType](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#typedef-diffusivetrialtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [MomentumMatrixType](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#typedef-momentummatrixtype) | **[elementMomentumKernelMatrix](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#function-elementmomentumkernelmatrix)**(const [VectorDim](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#typedef-vectordim) & abscissa, const [ElementType](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#typedef-elementtype) & ele) const |
| [MomentumMatrixType](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#typedef-momentummatrixtype) | **[elementMomentumMatrix](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#function-elementmomentummatrix)**(const [ElementType](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#typedef-elementtype) & ele) const |
| | **[ElasticDeformationFEM](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#function-elasticdeformationfem)**([DislocationDynamicsBase](Classes/structmodel_1_1_dislocation_dynamics_base.md)< dim > & ddBase_in) |
| [CmatrixType](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#typedef-cmatrixtype) | **[get_C](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#function-get-c)**(const double & mu, const double & nu) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[dofPerNode](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#variable-dofpernode)**  |
| [DislocationDynamicsBase](Classes/structmodel_1_1_dislocation_dynamics_base.md)< dim > & | **[ddBase](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#variable-ddbase)**  |
| [CmatrixType](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#typedef-cmatrixtype) | **[C](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#variable-c)**  |
| [TrialFunctionType](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#typedef-trialfunctiontype) | **[u](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#variable-u)**  |
| [TrialGradType](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#typedef-trialgradtype) | **[b](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#variable-b)**  |
| [TrialDefType](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#typedef-trialdeftype) | **[e](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#variable-e)**  |
| [TrialStressType](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#typedef-trialstresstype) | **[s](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#variable-s)**  |
| [IntegrationDomainType](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#typedef-integrationdomaintype) | **[dV](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#variable-dv)**  |
| [BilinearWeakFormType](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#typedef-bilinearweakformtype) | **[bWF](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#variable-bwf)**  |
| [SparseMatrixType](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#typedef-sparsematrixtype) | **[A](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#variable-a)**  |
| [DiffusiveTrialType](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#typedef-diffusivetrialtype) | **[z](Classes/structmodel_1_1_elastic_deformation_f_e_m.md#variable-z)**  |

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

Updated on 2026-07-21 at 18:47:51 +0000