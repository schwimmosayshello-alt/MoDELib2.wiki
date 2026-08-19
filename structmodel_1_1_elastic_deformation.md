---

![Diagram](images/structmodel_1_1_elastic_deformation__inherit__graph.jpg)
title: model::ElasticDeformation

---

# model::ElasticDeformation



 [More...](#detailed-description)


`#include <ElasticDeformation.h>`

Inherits from [model::MicrostructureBase< dim >](structmodel_1_1_microstructure_base)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [MicrostructureBase](structmodel_1_1_microstructure_base)< dim >::[ElementType](structmodel_1_1_microstructure_base#typedef-elementtype) | **[ElementType](structmodel_1_1_elastic_deformation#typedef-elementtype)**  |
| typedef [MicrostructureBase](structmodel_1_1_microstructure_base)< dim >::[FiniteElementType](structmodel_1_1_microstructure_base#typedef-finiteelementtype) | **[FiniteElementType](structmodel_1_1_elastic_deformation#typedef-finiteelementtype)**  |
| typedef [MicrostructureBase](structmodel_1_1_microstructure_base)< dim >::[SimplexDim](structmodel_1_1_microstructure_base#typedef-simplexdim) | **[SimplexDim](structmodel_1_1_elastic_deformation#typedef-simplexdim)**  |
| typedef [MicrostructureBase](structmodel_1_1_microstructure_base)< dim >::[NodeType](structmodel_1_1_microstructure_base#typedef-nodetype) | **[NodeType](structmodel_1_1_elastic_deformation#typedef-nodetype)**  |
| typedef [MicrostructureBase](structmodel_1_1_microstructure_base)< dim >::[VectorMSize](structmodel_1_1_microstructure_base#typedef-vectormsize) | **[VectorMSize](structmodel_1_1_elastic_deformation#typedef-vectormsize)**  |
| typedef [MicrostructureBase](structmodel_1_1_microstructure_base)< dim >::[MatrixDim](structmodel_1_1_microstructure_base#typedef-matrixdim) | **[MatrixDim](structmodel_1_1_elastic_deformation#typedef-matrixdim)**  |
| typedef [MicrostructureBase](structmodel_1_1_microstructure_base)< dim >::[VectorDim](structmodel_1_1_microstructure_base#typedef-vectordim) | **[VectorDim](structmodel_1_1_elastic_deformation#typedef-vectordim)**  |
| typedef [MicrostructureContainer](structmodel_1_1_microstructure_container)< dim > | **[MicrostructureContainerType](structmodel_1_1_elastic_deformation#typedef-microstructurecontainertype)**  |
| typedef [IntegrationDomain](structmodel_1_1_integration_domain)< [FiniteElementType](structmodel_1_1_microstructure_base#typedef-finiteelementtype), 1, [imageTractionIntegrationOrder](structmodel_1_1_elastic_deformation#variable-imagetractionintegrationorder), [GaussLegendre](structmodel_1_1_gauss_legendre) > | **[TractionIntegrationDomainType](structmodel_1_1_elastic_deformation#typedef-tractionintegrationdomaintype)**  |
| typedef [IntegrationList](structmodel_1_1_integration_list)< 1, [FEMfaceEvaluation](structmodel_1_1_f_e_mface_evaluation)< [ElementType](structmodel_1_1_microstructure_base#typedef-elementtype), dim, dim > > | **[TractionIntegrationListType](structmodel_1_1_elastic_deformation#typedef-tractionintegrationlisttype)**  |
| typedef [UniformController](structmodel_1_1_uniform_controller)< [SymmetricVoigtTraits](structmodel_1_1_symmetric_voigt_traits)< dim >::voigtSize > | **[UniformControllerType](structmodel_1_1_elastic_deformation#typedef-uniformcontrollertype)**  |
| typedef Eigen::CholmodSupernodalLLT< typename [ElasticDeformationFEM](structmodel_1_1_elastic_deformation_f_e_m)< dim >::SparseMatrixType > | **[SPDsolverType](structmodel_1_1_elastic_deformation#typedef-spdsolvertype)**  |
| typedef Eigen::SimplicialLLT< typename [ElasticDeformationFEM](structmodel_1_1_elastic_deformation_f_e_m)< dim >::SparseMatrixType > | **[SPDsolverType](structmodel_1_1_elastic_deformation#typedef-spdsolvertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[ElasticDeformation](structmodel_1_1_elastic_deformation#function-elasticdeformation)**([MicrostructureContainerType](structmodel_1_1_microstructure_base#typedef-microstructurecontainertype) & mc) |
| virtual void | **[initializeConfiguration](structmodel_1_1_elastic_deformation#function-initializeconfiguration)**(const [DDconfigIO](classmodel_1_1_d_dconfig_i_o)< dim > & configIO, const std::ofstream & f_file, const std::ofstream & F_labels) override |
| virtual void | **[solve](structmodel_1_1_elastic_deformation#function-solve)**() override |
| virtual void | **[reSolve](structmodel_1_1_elastic_deformation#function-resolve)**() override |
| virtual double | **[getDt](structmodel_1_1_elastic_deformation#function-getdt)**() const override |
| virtual void | **[output](structmodel_1_1_elastic_deformation#function-output)**([DDconfigIO](classmodel_1_1_d_dconfig_i_o)< dim > & configIO, [DDauxIO](structmodel_1_1_d_daux_i_o)< dim > & auxIO, std::ofstream & f_file, std::ofstream & F_labels) const override |
| virtual void | **[updateConfiguration](structmodel_1_1_elastic_deformation#function-updateconfiguration)**() override |
| virtual [MatrixDim](structmodel_1_1_microstructure_base#typedef-matrixdim) | **[averagePlasticDistortion](structmodel_1_1_elastic_deformation#function-averageplasticdistortion)**() const override |
| virtual [MatrixDim](structmodel_1_1_microstructure_base#typedef-matrixdim) | **[averagePlasticDistortionRate](structmodel_1_1_elastic_deformation#function-averageplasticdistortionrate)**() const override |
| virtual [VectorDim](structmodel_1_1_microstructure_base#typedef-vectordim) | **[displacement](structmodel_1_1_elastic_deformation#function-displacement)**(const [VectorDim](structmodel_1_1_microstructure_base#typedef-vectordim) & x, const [NodeType](structmodel_1_1_microstructure_base#typedef-nodetype) * const node, const [ElementType](structmodel_1_1_microstructure_base#typedef-elementtype) * const ele, const [SimplexDim](structmodel_1_1_microstructure_base#typedef-simplexdim) * const guess) const override |
| virtual [MatrixDim](structmodel_1_1_microstructure_base#typedef-matrixdim) | **[stress](structmodel_1_1_elastic_deformation#function-stress)**(const [VectorDim](structmodel_1_1_microstructure_base#typedef-vectordim) & x, const [NodeType](structmodel_1_1_microstructure_base#typedef-nodetype) * const node, const [ElementType](structmodel_1_1_microstructure_base#typedef-elementtype) * const ele, const [SimplexDim](structmodel_1_1_microstructure_base#typedef-simplexdim) * const guess) const override |
| virtual [MatrixDim](structmodel_1_1_microstructure_base#typedef-matrixdim) | **[averageStress](structmodel_1_1_elastic_deformation#function-averagestress)**() const override |
| virtual [VectorDim](structmodel_1_1_microstructure_base#typedef-vectordim) | **[inelasticDisplacementRate](structmodel_1_1_elastic_deformation#function-inelasticdisplacementrate)**(const [VectorDim](structmodel_1_1_microstructure_base#typedef-vectordim) & , const [NodeType](structmodel_1_1_microstructure_base#typedef-nodetype) * const , const [ElementType](structmodel_1_1_microstructure_base#typedef-elementtype) * const , const [SimplexDim](structmodel_1_1_microstructure_base#typedef-simplexdim) * const ) const override |
| virtual [VectorMSize](structmodel_1_1_microstructure_base#typedef-vectormsize) | **[mobileConcentration](structmodel_1_1_elastic_deformation#function-mobileconcentration)**(const [VectorDim](structmodel_1_1_microstructure_base#typedef-vectordim) & , const [NodeType](structmodel_1_1_microstructure_base#typedef-nodetype) * const , const [ElementType](structmodel_1_1_microstructure_base#typedef-elementtype) * const , const [SimplexDim](structmodel_1_1_microstructure_base#typedef-simplexdim) * const ) const override |
| void | **[initializeSolver](structmodel_1_1_elastic_deformation#function-initializesolver)**() |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[imageTractionIntegrationOrder](structmodel_1_1_elastic_deformation#variable-imagetractionintegrationorder)**  |
| const bool | **[useElasticDeformationFEM](structmodel_1_1_elastic_deformation#variable-useelasticdeformationfem)**  |
| const std::unique_ptr< [ElasticDeformationFEM](structmodel_1_1_elastic_deformation_f_e_m)< dim > > | **[elasticDeformationFEM](structmodel_1_1_elastic_deformation#variable-elasticdeformationfem)**  |
| const std::unique_ptr< [UniformControllerType](structmodel_1_1_elastic_deformation#typedef-uniformcontrollertype) > | **[uniformLoadController](structmodel_1_1_elastic_deformation#variable-uniformloadcontroller)**  |
| const double | **[inertiaReliefPenaltyFactor](structmodel_1_1_elastic_deformation#variable-inertiareliefpenaltyfactor)**  |
| [SPDsolverType](structmodel_1_1_elastic_deformation#typedef-spdsolvertype) | **[directSolver](structmodel_1_1_elastic_deformation#variable-directsolver)**  |
| [TractionIntegrationDomainType](structmodel_1_1_elastic_deformation#typedef-tractionintegrationdomaintype) | **[ndA](structmodel_1_1_elastic_deformation#variable-nda)**  |
| [TractionIntegrationListType](structmodel_1_1_elastic_deformation#typedef-tractionintegrationlisttype) | **[tractionList](structmodel_1_1_elastic_deformation#variable-tractionlist)**  |
| Eigen::VectorXd | **[zDot](structmodel_1_1_elastic_deformation#variable-zdot)**  |
| bool | **[solverInitialized](structmodel_1_1_elastic_deformation#variable-solverinitialized)**  |

## Additional inherited members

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


**Reimplements**: [model::MicrostructureBase::initializeConfiguration](structmodel_1_1_microstructure_base#function-initializeconfiguration)


### function solve

```cpp
virtual void solve() override
```


**Reimplements**: [model::MicrostructureBase::solve](structmodel_1_1_microstructure_base#function-solve)


### function reSolve

```cpp
virtual void reSolve() override
```


**Reimplements**: [model::MicrostructureBase::reSolve](structmodel_1_1_microstructure_base#function-resolve)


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
virtual VectorDim displacement(
    const VectorDim & x,
    const NodeType * const node,
    const ElementType * const ele,
    const SimplexDim * const guess
) const override
```


**Reimplements**: [model::MicrostructureBase::displacement](structmodel_1_1_microstructure_base#function-displacement)


### function stress

```cpp
virtual MatrixDim stress(
    const VectorDim & x,
    const NodeType * const node,
    const ElementType * const ele,
    const SimplexDim * const guess
) const override
```


**Reimplements**: [model::MicrostructureBase::stress](structmodel_1_1_microstructure_base#function-stress)


### function averageStress

```cpp
virtual MatrixDim averageStress() const override
```


**Reimplements**: [model::MicrostructureBase::averageStress](structmodel_1_1_microstructure_base#function-averagestress)


### function inelasticDisplacementRate

```cpp
virtual VectorDim inelasticDisplacementRate(
    const VectorDim & ,
    const NodeType * const ,
    const ElementType * const ,
    const SimplexDim * const 
) const override
```


**Reimplements**: [model::MicrostructureBase::inelasticDisplacementRate](structmodel_1_1_microstructure_base#function-inelasticdisplacementrate)


### function mobileConcentration

```cpp
virtual VectorMSize mobileConcentration(
    const VectorDim & ,
    const NodeType * const ,
    const ElementType * const ,
    const SimplexDim * const 
) const override
```


**Reimplements**: [model::MicrostructureBase::mobileConcentration](structmodel_1_1_microstructure_base#function-mobileconcentration)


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

Updated on 2026-08-19 at 15:33:35 +0000
