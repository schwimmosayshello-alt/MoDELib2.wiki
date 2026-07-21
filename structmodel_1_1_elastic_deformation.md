---
title: model::ElasticDeformation

---

# model::ElasticDeformation



 [More...](#detailed-description)


`#include <ElasticDeformation.h>`

Inherits from [model::MicrostructureBase< dim >](Classes/structmodel_1_1_microstructure_base.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [MicrostructureBase](Classes/structmodel_1_1_microstructure_base.md)< dim >::[ElementType](Classes/structmodel_1_1_microstructure_base.md#typedef-elementtype) | **[ElementType](Classes/structmodel_1_1_elastic_deformation.md#typedef-elementtype)**  |
| typedef [MicrostructureBase](Classes/structmodel_1_1_microstructure_base.md)< dim >::[FiniteElementType](Classes/structmodel_1_1_microstructure_base.md#typedef-finiteelementtype) | **[FiniteElementType](Classes/structmodel_1_1_elastic_deformation.md#typedef-finiteelementtype)**  |
| typedef [MicrostructureBase](Classes/structmodel_1_1_microstructure_base.md)< dim >::[SimplexDim](Classes/structmodel_1_1_microstructure_base.md#typedef-simplexdim) | **[SimplexDim](Classes/structmodel_1_1_elastic_deformation.md#typedef-simplexdim)**  |
| typedef [MicrostructureBase](Classes/structmodel_1_1_microstructure_base.md)< dim >::[NodeType](Classes/structmodel_1_1_microstructure_base.md#typedef-nodetype) | **[NodeType](Classes/structmodel_1_1_elastic_deformation.md#typedef-nodetype)**  |
| typedef [MicrostructureBase](Classes/structmodel_1_1_microstructure_base.md)< dim >::[VectorMSize](Classes/structmodel_1_1_microstructure_base.md#typedef-vectormsize) | **[VectorMSize](Classes/structmodel_1_1_elastic_deformation.md#typedef-vectormsize)**  |
| typedef [MicrostructureBase](Classes/structmodel_1_1_microstructure_base.md)< dim >::[MatrixDim](Classes/structmodel_1_1_microstructure_base.md#typedef-matrixdim) | **[MatrixDim](Classes/structmodel_1_1_elastic_deformation.md#typedef-matrixdim)**  |
| typedef [MicrostructureBase](Classes/structmodel_1_1_microstructure_base.md)< dim >::[VectorDim](Classes/structmodel_1_1_microstructure_base.md#typedef-vectordim) | **[VectorDim](Classes/structmodel_1_1_elastic_deformation.md#typedef-vectordim)**  |
| typedef [MicrostructureContainer](Classes/structmodel_1_1_microstructure_container.md)< dim > | **[MicrostructureContainerType](Classes/structmodel_1_1_elastic_deformation.md#typedef-microstructurecontainertype)**  |
| typedef [IntegrationDomain](Classes/structmodel_1_1_integration_domain.md)< [FiniteElementType](Classes/structmodel_1_1_microstructure_base.md#typedef-finiteelementtype), 1, [imageTractionIntegrationOrder](Classes/structmodel_1_1_elastic_deformation.md#variable-imagetractionintegrationorder), [GaussLegendre](Classes/structmodel_1_1_gauss_legendre.md) > | **[TractionIntegrationDomainType](Classes/structmodel_1_1_elastic_deformation.md#typedef-tractionintegrationdomaintype)**  |
| typedef [IntegrationList](Classes/structmodel_1_1_integration_list.md)< 1, [FEMfaceEvaluation](Classes/structmodel_1_1_f_e_mface_evaluation.md)< [ElementType](Classes/structmodel_1_1_microstructure_base.md#typedef-elementtype), dim, dim > > | **[TractionIntegrationListType](Classes/structmodel_1_1_elastic_deformation.md#typedef-tractionintegrationlisttype)**  |
| typedef [UniformController](Classes/structmodel_1_1_uniform_controller.md)< [SymmetricVoigtTraits](Classes/structmodel_1_1_symmetric_voigt_traits.md)< dim >::voigtSize > | **[UniformControllerType](Classes/structmodel_1_1_elastic_deformation.md#typedef-uniformcontrollertype)**  |
| typedef Eigen::CholmodSupernodalLLT< typename [ElasticDeformationFEM](Classes/structmodel_1_1_elastic_deformation_f_e_m.md)< dim >::SparseMatrixType > | **[SPDsolverType](Classes/structmodel_1_1_elastic_deformation.md#typedef-spdsolvertype)**  |
| typedef Eigen::SimplicialLLT< typename [ElasticDeformationFEM](Classes/structmodel_1_1_elastic_deformation_f_e_m.md)< dim >::SparseMatrixType > | **[SPDsolverType](Classes/structmodel_1_1_elastic_deformation.md#typedef-spdsolvertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[ElasticDeformation](Classes/structmodel_1_1_elastic_deformation.md#function-elasticdeformation)**([MicrostructureContainerType](Classes/structmodel_1_1_microstructure_base.md#typedef-microstructurecontainertype) & mc) |
| virtual void | **[initializeConfiguration](Classes/structmodel_1_1_elastic_deformation.md#function-initializeconfiguration)**(const [DDconfigIO](Classes/classmodel_1_1_d_dconfig_i_o.md)< dim > & configIO, const std::ofstream & f_file, const std::ofstream & F_labels) override |
| virtual void | **[solve](Classes/structmodel_1_1_elastic_deformation.md#function-solve)**() override |
| virtual void | **[reSolve](Classes/structmodel_1_1_elastic_deformation.md#function-resolve)**() override |
| virtual double | **[getDt](Classes/structmodel_1_1_elastic_deformation.md#function-getdt)**() const override |
| virtual void | **[output](Classes/structmodel_1_1_elastic_deformation.md#function-output)**([DDconfigIO](Classes/classmodel_1_1_d_dconfig_i_o.md)< dim > & configIO, [DDauxIO](Classes/structmodel_1_1_d_daux_i_o.md)< dim > & auxIO, std::ofstream & f_file, std::ofstream & F_labels) const override |
| virtual void | **[updateConfiguration](Classes/structmodel_1_1_elastic_deformation.md#function-updateconfiguration)**() override |
| virtual [MatrixDim](Classes/structmodel_1_1_microstructure_base.md#typedef-matrixdim) | **[averagePlasticDistortion](Classes/structmodel_1_1_elastic_deformation.md#function-averageplasticdistortion)**() const override |
| virtual [MatrixDim](Classes/structmodel_1_1_microstructure_base.md#typedef-matrixdim) | **[averagePlasticDistortionRate](Classes/structmodel_1_1_elastic_deformation.md#function-averageplasticdistortionrate)**() const override |
| virtual [VectorDim](Classes/structmodel_1_1_microstructure_base.md#typedef-vectordim) | **[displacement](Classes/structmodel_1_1_elastic_deformation.md#function-displacement)**(const [VectorDim](Classes/structmodel_1_1_microstructure_base.md#typedef-vectordim) & x, const [NodeType](Classes/structmodel_1_1_microstructure_base.md#typedef-nodetype) * const node, const [ElementType](Classes/structmodel_1_1_microstructure_base.md#typedef-elementtype) * const ele, const [SimplexDim](Classes/structmodel_1_1_microstructure_base.md#typedef-simplexdim) * const guess) const override |
| virtual [MatrixDim](Classes/structmodel_1_1_microstructure_base.md#typedef-matrixdim) | **[stress](Classes/structmodel_1_1_elastic_deformation.md#function-stress)**(const [VectorDim](Classes/structmodel_1_1_microstructure_base.md#typedef-vectordim) & x, const [NodeType](Classes/structmodel_1_1_microstructure_base.md#typedef-nodetype) * const node, const [ElementType](Classes/structmodel_1_1_microstructure_base.md#typedef-elementtype) * const ele, const [SimplexDim](Classes/structmodel_1_1_microstructure_base.md#typedef-simplexdim) * const guess) const override |
| virtual [MatrixDim](Classes/structmodel_1_1_microstructure_base.md#typedef-matrixdim) | **[averageStress](Classes/structmodel_1_1_elastic_deformation.md#function-averagestress)**() const override |
| virtual [VectorDim](Classes/structmodel_1_1_microstructure_base.md#typedef-vectordim) | **[inelasticDisplacementRate](Classes/structmodel_1_1_elastic_deformation.md#function-inelasticdisplacementrate)**(const [VectorDim](Classes/structmodel_1_1_microstructure_base.md#typedef-vectordim) & , const [NodeType](Classes/structmodel_1_1_microstructure_base.md#typedef-nodetype) * const , const [ElementType](Classes/structmodel_1_1_microstructure_base.md#typedef-elementtype) * const , const [SimplexDim](Classes/structmodel_1_1_microstructure_base.md#typedef-simplexdim) * const ) const override |
| virtual [VectorMSize](Classes/structmodel_1_1_microstructure_base.md#typedef-vectormsize) | **[mobileConcentration](Classes/structmodel_1_1_elastic_deformation.md#function-mobileconcentration)**(const [VectorDim](Classes/structmodel_1_1_microstructure_base.md#typedef-vectordim) & , const [NodeType](Classes/structmodel_1_1_microstructure_base.md#typedef-nodetype) * const , const [ElementType](Classes/structmodel_1_1_microstructure_base.md#typedef-elementtype) * const , const [SimplexDim](Classes/structmodel_1_1_microstructure_base.md#typedef-simplexdim) * const ) const override |
| void | **[initializeSolver](Classes/structmodel_1_1_elastic_deformation.md#function-initializesolver)**() |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[imageTractionIntegrationOrder](Classes/structmodel_1_1_elastic_deformation.md#variable-imagetractionintegrationorder)**  |
| const bool | **[useElasticDeformationFEM](Classes/structmodel_1_1_elastic_deformation.md#variable-useelasticdeformationfem)**  |
| const std::unique_ptr< [ElasticDeformationFEM](Classes/structmodel_1_1_elastic_deformation_f_e_m.md)< dim > > | **[elasticDeformationFEM](Classes/structmodel_1_1_elastic_deformation.md#variable-elasticdeformationfem)**  |
| const std::unique_ptr< [UniformControllerType](Classes/structmodel_1_1_elastic_deformation.md#typedef-uniformcontrollertype) > | **[uniformLoadController](Classes/structmodel_1_1_elastic_deformation.md#variable-uniformloadcontroller)**  |
| const double | **[inertiaReliefPenaltyFactor](Classes/structmodel_1_1_elastic_deformation.md#variable-inertiareliefpenaltyfactor)**  |
| [SPDsolverType](Classes/structmodel_1_1_elastic_deformation.md#typedef-spdsolvertype) | **[directSolver](Classes/structmodel_1_1_elastic_deformation.md#variable-directsolver)**  |
| [TractionIntegrationDomainType](Classes/structmodel_1_1_elastic_deformation.md#typedef-tractionintegrationdomaintype) | **[ndA](Classes/structmodel_1_1_elastic_deformation.md#variable-nda)**  |
| [TractionIntegrationListType](Classes/structmodel_1_1_elastic_deformation.md#typedef-tractionintegrationlisttype) | **[tractionList](Classes/structmodel_1_1_elastic_deformation.md#variable-tractionlist)**  |
| Eigen::VectorXd | **[zDot](Classes/structmodel_1_1_elastic_deformation.md#variable-zdot)**  |
| bool | **[solverInitialized](Classes/structmodel_1_1_elastic_deformation.md#variable-solverinitialized)**  |

## Additional inherited members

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


## Detailed Description

```cpp
template <int dim>
struct model::ElasticDeformation;
```

## Public Types Documentation

### typedef ElementType

```cpp
typedef MicrostructureBase<dim>::ElementType model::ElasticDeformation< dim >::ElementType;
```


### typedef FiniteElementType

```cpp
typedef MicrostructureBase<dim>::FiniteElementType model::ElasticDeformation< dim >::FiniteElementType;
```


### typedef SimplexDim

```cpp
typedef MicrostructureBase<dim>::SimplexDim model::ElasticDeformation< dim >::SimplexDim;
```


### typedef NodeType

```cpp
typedef MicrostructureBase<dim>::NodeType model::ElasticDeformation< dim >::NodeType;
```


### typedef VectorMSize

```cpp
typedef MicrostructureBase<dim>::VectorMSize model::ElasticDeformation< dim >::VectorMSize;
```


### typedef MatrixDim

```cpp
typedef MicrostructureBase<dim>::MatrixDim model::ElasticDeformation< dim >::MatrixDim;
```


### typedef VectorDim

```cpp
typedef MicrostructureBase<dim>::VectorDim model::ElasticDeformation< dim >::VectorDim;
```


### typedef MicrostructureContainerType

```cpp
typedef MicrostructureContainer<dim> model::ElasticDeformation< dim >::MicrostructureContainerType;
```


### typedef TractionIntegrationDomainType

```cpp
typedef IntegrationDomain<FiniteElementType,1,imageTractionIntegrationOrder,GaussLegendre> model::ElasticDeformation< dim >::TractionIntegrationDomainType;
```


### typedef TractionIntegrationListType

```cpp
typedef IntegrationList<1,FEMfaceEvaluation<ElementType,dim,dim> > model::ElasticDeformation< dim >::TractionIntegrationListType;
```


### typedef UniformControllerType

```cpp
typedef UniformController<SymmetricVoigtTraits<dim>::voigtSize> model::ElasticDeformation< dim >::UniformControllerType;
```


### typedef SPDsolverType

```cpp
typedef Eigen::CholmodSupernodalLLT<typename ElasticDeformationFEM<dim>::SparseMatrixType> model::ElasticDeformation< dim >::SPDsolverType;
```


### typedef SPDsolverType

```cpp
typedef Eigen::SimplicialLLT<typename ElasticDeformationFEM<dim>::SparseMatrixType> model::ElasticDeformation< dim >::SPDsolverType;
```


## Public Functions Documentation

### function ElasticDeformation

```cpp
ElasticDeformation(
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


### function reSolve

```cpp
virtual void reSolve() override
```


**Reimplements**: [model::MicrostructureBase::reSolve](Classes/structmodel_1_1_microstructure_base.md#function-resolve)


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
virtual VectorDim displacement(
    const VectorDim & x,
    const NodeType * const node,
    const ElementType * const ele,
    const SimplexDim * const guess
) const override
```


**Reimplements**: [model::MicrostructureBase::displacement](Classes/structmodel_1_1_microstructure_base.md#function-displacement)


### function stress

```cpp
virtual MatrixDim stress(
    const VectorDim & x,
    const NodeType * const node,
    const ElementType * const ele,
    const SimplexDim * const guess
) const override
```


**Reimplements**: [model::MicrostructureBase::stress](Classes/structmodel_1_1_microstructure_base.md#function-stress)


### function averageStress

```cpp
virtual MatrixDim averageStress() const override
```


**Reimplements**: [model::MicrostructureBase::averageStress](Classes/structmodel_1_1_microstructure_base.md#function-averagestress)


### function inelasticDisplacementRate

```cpp
virtual VectorDim inelasticDisplacementRate(
    const VectorDim & ,
    const NodeType * const ,
    const ElementType * const ,
    const SimplexDim * const 
) const override
```


**Reimplements**: [model::MicrostructureBase::inelasticDisplacementRate](Classes/structmodel_1_1_microstructure_base.md#function-inelasticdisplacementrate)


### function mobileConcentration

```cpp
virtual VectorMSize mobileConcentration(
    const VectorDim & ,
    const NodeType * const ,
    const ElementType * const ,
    const SimplexDim * const 
) const override
```


**Reimplements**: [model::MicrostructureBase::mobileConcentration](Classes/structmodel_1_1_microstructure_base.md#function-mobileconcentration)


### function initializeSolver

```cpp
void initializeSolver()
```


## Public Attributes Documentation

### variable imageTractionIntegrationOrder

```cpp
static constexpr int imageTractionIntegrationOrder =3;
```


### variable useElasticDeformationFEM

```cpp
const bool useElasticDeformationFEM;
```


### variable elasticDeformationFEM

```cpp
const std::unique_ptr< ElasticDeformationFEM< dim > > elasticDeformationFEM;
```


### variable uniformLoadController

```cpp
const std::unique_ptr< UniformControllerType > uniformLoadController;
```


### variable inertiaReliefPenaltyFactor

```cpp
const double inertiaReliefPenaltyFactor;
```


### variable directSolver

```cpp
SPDsolverType directSolver;
```


### variable ndA

```cpp
TractionIntegrationDomainType ndA;
```


### variable tractionList

```cpp
TractionIntegrationListType tractionList;
```


### variable zDot

```cpp
Eigen::VectorXd zDot;
```


### variable solverInitialized

```cpp
bool solverInitialized;
```


-------------------------------

Updated on 2026-07-21 at 19:07:54 +0000