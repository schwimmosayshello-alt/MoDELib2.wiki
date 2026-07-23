---
title: model::MicrostructureBase

---

# model::MicrostructureBase



 [More...](#detailed-description)


`#include <MicrostructureBase.h>`

Inherited by [model::MicrostructureContainer< _dim >](Classes/structmodel_1_1_microstructure_container.md), [model::ClusterDynamics< dim >](Classes/structmodel_1_1_cluster_dynamics.md), [model::DislocationNetwork< dim >](Classes/classmodel_1_1_dislocation_network.md), [model::ElasticDeformation< dim >](Classes/structmodel_1_1_elastic_deformation.md), [model::InclusionMicrostructure< dim >](Classes/structmodel_1_1_inclusion_microstructure.md), [model::MicrostructureContainer< dim >](Classes/structmodel_1_1_microstructure_container.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [MicrostructureContainer](Classes/structmodel_1_1_microstructure_container.md)< dim > | **[MicrostructureContainerType](Classes/structmodel_1_1_microstructure_base.md#typedef-microstructurecontainertype)**  |
| typedef [Simplex](Classes/classmodel_1_1_simplex.md)< dim, dim > | **[SimplexDim](Classes/structmodel_1_1_microstructure_base.md#typedef-simplexdim)**  |
| typedef [DislocationDynamicsBase](Classes/structmodel_1_1_dislocation_dynamics_base.md)< dim >::[ElementType](Classes/structmodel_1_1_microstructure_base.md#typedef-elementtype) | **[ElementType](Classes/structmodel_1_1_microstructure_base.md#typedef-elementtype)**  |
| typedef [FiniteElement](Classes/classmodel_1_1_finite_element.md)< [ElementType](Classes/structmodel_1_1_microstructure_base.md#typedef-elementtype) > | **[FiniteElementType](Classes/structmodel_1_1_microstructure_base.md#typedef-finiteelementtype)**  |
| typedef ElementType::NodeType | **[NodeType](Classes/structmodel_1_1_microstructure_base.md#typedef-nodetype)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDim](Classes/structmodel_1_1_microstructure_base.md#typedef-matrixdim)**  |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](Classes/structmodel_1_1_microstructure_base.md#typedef-vectordim)**  |
| typedef Eigen::Matrix< double, [mSize](Classes/structmodel_1_1_microstructure_base.md#variable-msize), 1 > | **[VectorMSize](Classes/structmodel_1_1_microstructure_base.md#typedef-vectormsize)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[MicrostructureBase](Classes/structmodel_1_1_microstructure_base.md#function-microstructurebase)**(const [std::string](Files/triangle_8cpp.md#variable-string) & tag_in, [MicrostructureContainer](Classes/structmodel_1_1_microstructure_container.md)< dim > & m_in) |
| virtual | **[~MicrostructureBase](Classes/structmodel_1_1_microstructure_base.md#function-~microstructurebase)**() =default |
| double | **[timeSinceLastUpdate](Classes/structmodel_1_1_microstructure_base.md#function-timesincelastupdate)**() const |
| std::set< const [Grain](Classes/classmodel_1_1_grain.md)< dim > * > | **[pointGrains](Classes/structmodel_1_1_microstructure_base.md#function-pointgrains)**(const [VectorDim](Classes/structmodel_1_1_microstructure_base.md#typedef-vectordim) & x, const [NodeType](Classes/structmodel_1_1_microstructure_base.md#typedef-nodetype) *const node, const [ElementType](Classes/structmodel_1_1_microstructure_base.md#typedef-elementtype) *const ele, const [SimplexDim](Classes/structmodel_1_1_microstructure_base.md#typedef-simplexdim) *const guess) const |
| virtual void | **[initializeConfiguration](Classes/structmodel_1_1_microstructure_base.md#function-initializeconfiguration)**(const [DDconfigIO](Classes/classmodel_1_1_d_dconfig_i_o.md)< dim > & configIO, const std::ofstream & f_file, const std::ofstream & F_labels) =0 |
| virtual void | **[solve](Classes/structmodel_1_1_microstructure_base.md#function-solve)**() =0 |
| virtual void | **[reSolve](Classes/structmodel_1_1_microstructure_base.md#function-resolve)**() =0 |
| virtual double | **[getDt](Classes/structmodel_1_1_microstructure_base.md#function-getdt)**() const =0 |
| virtual void | **[output](Classes/structmodel_1_1_microstructure_base.md#function-output)**([DDconfigIO](Classes/classmodel_1_1_d_dconfig_i_o.md)< dim > & configIO, [DDauxIO](Classes/structmodel_1_1_d_daux_i_o.md)< dim > & auxIO, std::ofstream & f_file, std::ofstream & F_labels) const =0 |
| virtual void | **[updateConfiguration](Classes/structmodel_1_1_microstructure_base.md#function-updateconfiguration)**() =0 |
| virtual [MatrixDim](Classes/structmodel_1_1_microstructure_base.md#typedef-matrixdim) | **[averagePlasticDistortion](Classes/structmodel_1_1_microstructure_base.md#function-averageplasticdistortion)**() const =0 |
| virtual [MatrixDim](Classes/structmodel_1_1_microstructure_base.md#typedef-matrixdim) | **[averagePlasticDistortionRate](Classes/structmodel_1_1_microstructure_base.md#function-averageplasticdistortionrate)**() const =0 |
| virtual [VectorDim](Classes/structmodel_1_1_microstructure_base.md#typedef-vectordim) | **[displacement](Classes/structmodel_1_1_microstructure_base.md#function-displacement)**(const [VectorDim](Classes/structmodel_1_1_microstructure_base.md#typedef-vectordim) & , const [NodeType](Classes/structmodel_1_1_microstructure_base.md#typedef-nodetype) * const , const [ElementType](Classes/structmodel_1_1_microstructure_base.md#typedef-elementtype) * const , const [SimplexDim](Classes/structmodel_1_1_microstructure_base.md#typedef-simplexdim) * const ) const =0 |
| virtual [MatrixDim](Classes/structmodel_1_1_microstructure_base.md#typedef-matrixdim) | **[stress](Classes/structmodel_1_1_microstructure_base.md#function-stress)**(const [VectorDim](Classes/structmodel_1_1_microstructure_base.md#typedef-vectordim) & , const [NodeType](Classes/structmodel_1_1_microstructure_base.md#typedef-nodetype) * const , const [ElementType](Classes/structmodel_1_1_microstructure_base.md#typedef-elementtype) * const , const [SimplexDim](Classes/structmodel_1_1_microstructure_base.md#typedef-simplexdim) * const ) const =0 |
| virtual [MatrixDim](Classes/structmodel_1_1_microstructure_base.md#typedef-matrixdim) | **[averageStress](Classes/structmodel_1_1_microstructure_base.md#function-averagestress)**() const =0 |
| virtual [VectorDim](Classes/structmodel_1_1_microstructure_base.md#typedef-vectordim) | **[inelasticDisplacementRate](Classes/structmodel_1_1_microstructure_base.md#function-inelasticdisplacementrate)**(const [VectorDim](Classes/structmodel_1_1_microstructure_base.md#typedef-vectordim) & , const [NodeType](Classes/structmodel_1_1_microstructure_base.md#typedef-nodetype) * const , const [ElementType](Classes/structmodel_1_1_microstructure_base.md#typedef-elementtype) * const , const [SimplexDim](Classes/structmodel_1_1_microstructure_base.md#typedef-simplexdim) * const ) const =0 |
| virtual [VectorMSize](Classes/structmodel_1_1_microstructure_base.md#typedef-vectormsize) | **[mobileConcentration](Classes/structmodel_1_1_microstructure_base.md#function-mobileconcentration)**(const [VectorDim](Classes/structmodel_1_1_microstructure_base.md#typedef-vectordim) & , const [NodeType](Classes/structmodel_1_1_microstructure_base.md#typedef-nodetype) * const , const [ElementType](Classes/structmodel_1_1_microstructure_base.md#typedef-elementtype) * const , const [SimplexDim](Classes/structmodel_1_1_microstructure_base.md#typedef-simplexdim) * const ) const =0 |
| Eigen::Matrix< double, Eigen::Dynamic, dim > | **[displacement](Classes/structmodel_1_1_microstructure_base.md#function-displacement)**(Eigen::Ref< const Eigen::Matrix< double, Eigen::Dynamic, dim >> points) const |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< Eigen::Matrix< double, dim, dim > > | **[stress](Classes/structmodel_1_1_microstructure_base.md#function-stress)**(Eigen::Ref< const Eigen::Matrix< double, Eigen::Dynamic, dim >> points) const |

## Public Attributes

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
struct model::MicrostructureBase;
```

## Public Types Documentation

### typedef MicrostructureContainerType

```cpp
typedef MicrostructureContainer<dim> model::MicrostructureBase< dim >::MicrostructureContainerType;
```


### typedef SimplexDim

```cpp
typedef Simplex<dim,dim> model::MicrostructureBase< dim >::SimplexDim;
```


### typedef ElementType

```cpp
typedef DislocationDynamicsBase<dim>::ElementType model::MicrostructureBase< dim >::ElementType;
```


### typedef FiniteElementType

```cpp
typedef FiniteElement<ElementType> model::MicrostructureBase< dim >::FiniteElementType;
```


### typedef NodeType

```cpp
typedef ElementType::NodeType model::MicrostructureBase< dim >::NodeType;
```


### typedef MatrixDim

```cpp
typedef Eigen::Matrix<double,dim,dim> model::MicrostructureBase< dim >::MatrixDim;
```


### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,dim,1> model::MicrostructureBase< dim >::VectorDim;
```


### typedef VectorMSize

```cpp
typedef Eigen::Matrix<double,mSize,1> model::MicrostructureBase< dim >::VectorMSize;
```


## Public Functions Documentation

### function MicrostructureBase

```cpp
MicrostructureBase(
    const std::string & tag_in,
    MicrostructureContainer< dim > & m_in
)
```


### function ~MicrostructureBase

```cpp
virtual ~MicrostructureBase() =default
```


### function timeSinceLastUpdate

```cpp
double timeSinceLastUpdate() const
```


### function pointGrains

```cpp
std::set< const Grain< dim > * > pointGrains(
    const VectorDim & x,
    const NodeType *const node,
    const ElementType *const ele,
    const SimplexDim *const guess
) const
```


### function initializeConfiguration

```cpp
virtual void initializeConfiguration(
    const DDconfigIO< dim > & configIO,
    const std::ofstream & f_file,
    const std::ofstream & F_labels
) =0
```


**Reimplemented by**: [model::ClusterDynamics::initializeConfiguration](Classes/structmodel_1_1_cluster_dynamics.md#function-initializeconfiguration), [model::DislocationNetwork::initializeConfiguration](Classes/classmodel_1_1_dislocation_network.md#function-initializeconfiguration), [model::MicrostructureContainer::initializeConfiguration](Classes/structmodel_1_1_microstructure_container.md#function-initializeconfiguration), [model::MicrostructureContainer::initializeConfiguration](Classes/structmodel_1_1_microstructure_container.md#function-initializeconfiguration), [model::ElasticDeformation::initializeConfiguration](Classes/structmodel_1_1_elastic_deformation.md#function-initializeconfiguration), [model::InclusionMicrostructure::initializeConfiguration](Classes/structmodel_1_1_inclusion_microstructure.md#function-initializeconfiguration)


### function solve

```cpp
virtual void solve() =0
```


**Reimplemented by**: [model::ClusterDynamics::solve](Classes/structmodel_1_1_cluster_dynamics.md#function-solve), [model::DislocationNetwork::solve](Classes/classmodel_1_1_dislocation_network.md#function-solve), [model::MicrostructureContainer::solve](Classes/structmodel_1_1_microstructure_container.md#function-solve), [model::MicrostructureContainer::solve](Classes/structmodel_1_1_microstructure_container.md#function-solve), [model::ElasticDeformation::solve](Classes/structmodel_1_1_elastic_deformation.md#function-solve), [model::InclusionMicrostructure::solve](Classes/structmodel_1_1_inclusion_microstructure.md#function-solve)


### function reSolve

```cpp
virtual void reSolve() =0
```


**Reimplemented by**: [model::ClusterDynamics::reSolve](Classes/structmodel_1_1_cluster_dynamics.md#function-resolve), [model::DislocationNetwork::reSolve](Classes/classmodel_1_1_dislocation_network.md#function-resolve), [model::MicrostructureContainer::reSolve](Classes/structmodel_1_1_microstructure_container.md#function-resolve), [model::MicrostructureContainer::reSolve](Classes/structmodel_1_1_microstructure_container.md#function-resolve), [model::ElasticDeformation::reSolve](Classes/structmodel_1_1_elastic_deformation.md#function-resolve), [model::InclusionMicrostructure::reSolve](Classes/structmodel_1_1_inclusion_microstructure.md#function-resolve)


### function getDt

```cpp
virtual double getDt() const =0
```


**Reimplemented by**: [model::ClusterDynamics::getDt](Classes/structmodel_1_1_cluster_dynamics.md#function-getdt), [model::DislocationNetwork::getDt](Classes/classmodel_1_1_dislocation_network.md#function-getdt), [model::MicrostructureContainer::getDt](Classes/structmodel_1_1_microstructure_container.md#function-getdt), [model::MicrostructureContainer::getDt](Classes/structmodel_1_1_microstructure_container.md#function-getdt), [model::ElasticDeformation::getDt](Classes/structmodel_1_1_elastic_deformation.md#function-getdt), [model::InclusionMicrostructure::getDt](Classes/structmodel_1_1_inclusion_microstructure.md#function-getdt)


### function output

```cpp
virtual void output(
    DDconfigIO< dim > & configIO,
    DDauxIO< dim > & auxIO,
    std::ofstream & f_file,
    std::ofstream & F_labels
) const =0
```


**Reimplemented by**: [model::ClusterDynamics::output](Classes/structmodel_1_1_cluster_dynamics.md#function-output), [model::DislocationNetwork::output](Classes/classmodel_1_1_dislocation_network.md#function-output), [model::MicrostructureContainer::output](Classes/structmodel_1_1_microstructure_container.md#function-output), [model::MicrostructureContainer::output](Classes/structmodel_1_1_microstructure_container.md#function-output), [model::ElasticDeformation::output](Classes/structmodel_1_1_elastic_deformation.md#function-output), [model::InclusionMicrostructure::output](Classes/structmodel_1_1_inclusion_microstructure.md#function-output)


### function updateConfiguration

```cpp
virtual void updateConfiguration() =0
```


**Reimplemented by**: [model::ClusterDynamics::updateConfiguration](Classes/structmodel_1_1_cluster_dynamics.md#function-updateconfiguration), [model::DislocationNetwork::updateConfiguration](Classes/classmodel_1_1_dislocation_network.md#function-updateconfiguration), [model::MicrostructureContainer::updateConfiguration](Classes/structmodel_1_1_microstructure_container.md#function-updateconfiguration), [model::MicrostructureContainer::updateConfiguration](Classes/structmodel_1_1_microstructure_container.md#function-updateconfiguration), [model::ElasticDeformation::updateConfiguration](Classes/structmodel_1_1_elastic_deformation.md#function-updateconfiguration), [model::InclusionMicrostructure::updateConfiguration](Classes/structmodel_1_1_inclusion_microstructure.md#function-updateconfiguration)


### function averagePlasticDistortion

```cpp
virtual MatrixDim averagePlasticDistortion() const =0
```


**Reimplemented by**: [model::ClusterDynamics::averagePlasticDistortion](Classes/structmodel_1_1_cluster_dynamics.md#function-averageplasticdistortion), [model::DislocationNetwork::averagePlasticDistortion](Classes/classmodel_1_1_dislocation_network.md#function-averageplasticdistortion), [model::MicrostructureContainer::averagePlasticDistortion](Classes/structmodel_1_1_microstructure_container.md#function-averageplasticdistortion), [model::MicrostructureContainer::averagePlasticDistortion](Classes/structmodel_1_1_microstructure_container.md#function-averageplasticdistortion), [model::ElasticDeformation::averagePlasticDistortion](Classes/structmodel_1_1_elastic_deformation.md#function-averageplasticdistortion), [model::InclusionMicrostructure::averagePlasticDistortion](Classes/structmodel_1_1_inclusion_microstructure.md#function-averageplasticdistortion)


### function averagePlasticDistortionRate

```cpp
virtual MatrixDim averagePlasticDistortionRate() const =0
```


**Reimplemented by**: [model::ClusterDynamics::averagePlasticDistortionRate](Classes/structmodel_1_1_cluster_dynamics.md#function-averageplasticdistortionrate), [model::DislocationNetwork::averagePlasticDistortionRate](Classes/classmodel_1_1_dislocation_network.md#function-averageplasticdistortionrate), [model::MicrostructureContainer::averagePlasticDistortionRate](Classes/structmodel_1_1_microstructure_container.md#function-averageplasticdistortionrate), [model::MicrostructureContainer::averagePlasticDistortionRate](Classes/structmodel_1_1_microstructure_container.md#function-averageplasticdistortionrate), [model::ElasticDeformation::averagePlasticDistortionRate](Classes/structmodel_1_1_elastic_deformation.md#function-averageplasticdistortionrate), [model::InclusionMicrostructure::averagePlasticDistortionRate](Classes/structmodel_1_1_inclusion_microstructure.md#function-averageplasticdistortionrate)


### function displacement

```cpp
virtual VectorDim displacement(
    const VectorDim & ,
    const NodeType * const ,
    const ElementType * const ,
    const SimplexDim * const 
) const =0
```


**Reimplemented by**: [model::MicrostructureContainer::displacement](Classes/structmodel_1_1_microstructure_container.md#function-displacement), [model::MicrostructureContainer::displacement](Classes/structmodel_1_1_microstructure_container.md#function-displacement), [model::ElasticDeformation::displacement](Classes/structmodel_1_1_elastic_deformation.md#function-displacement)


### function stress

```cpp
virtual MatrixDim stress(
    const VectorDim & ,
    const NodeType * const ,
    const ElementType * const ,
    const SimplexDim * const 
) const =0
```


**Reimplemented by**: [model::MicrostructureContainer::stress](Classes/structmodel_1_1_microstructure_container.md#function-stress), [model::MicrostructureContainer::stress](Classes/structmodel_1_1_microstructure_container.md#function-stress), [model::ElasticDeformation::stress](Classes/structmodel_1_1_elastic_deformation.md#function-stress)


### function averageStress

```cpp
virtual MatrixDim averageStress() const =0
```


**Reimplemented by**: [model::ClusterDynamics::averageStress](Classes/structmodel_1_1_cluster_dynamics.md#function-averagestress), [model::DislocationNetwork::averageStress](Classes/classmodel_1_1_dislocation_network.md#function-averagestress), [model::MicrostructureContainer::averageStress](Classes/structmodel_1_1_microstructure_container.md#function-averagestress), [model::MicrostructureContainer::averageStress](Classes/structmodel_1_1_microstructure_container.md#function-averagestress), [model::ElasticDeformation::averageStress](Classes/structmodel_1_1_elastic_deformation.md#function-averagestress), [model::InclusionMicrostructure::averageStress](Classes/structmodel_1_1_inclusion_microstructure.md#function-averagestress)


### function inelasticDisplacementRate

```cpp
virtual VectorDim inelasticDisplacementRate(
    const VectorDim & ,
    const NodeType * const ,
    const ElementType * const ,
    const SimplexDim * const 
) const =0
```


**Reimplemented by**: [model::MicrostructureContainer::inelasticDisplacementRate](Classes/structmodel_1_1_microstructure_container.md#function-inelasticdisplacementrate), [model::MicrostructureContainer::inelasticDisplacementRate](Classes/structmodel_1_1_microstructure_container.md#function-inelasticdisplacementrate), [model::ElasticDeformation::inelasticDisplacementRate](Classes/structmodel_1_1_elastic_deformation.md#function-inelasticdisplacementrate)


### function mobileConcentration

```cpp
virtual VectorMSize mobileConcentration(
    const VectorDim & ,
    const NodeType * const ,
    const ElementType * const ,
    const SimplexDim * const 
) const =0
```


**Reimplemented by**: [model::MicrostructureContainer::mobileConcentration](Classes/structmodel_1_1_microstructure_container.md#function-mobileconcentration), [model::MicrostructureContainer::mobileConcentration](Classes/structmodel_1_1_microstructure_container.md#function-mobileconcentration), [model::ElasticDeformation::mobileConcentration](Classes/structmodel_1_1_elastic_deformation.md#function-mobileconcentration)


### function displacement

```cpp
Eigen::Matrix< double, Eigen::Dynamic, dim > displacement(
    Eigen::Ref< const Eigen::Matrix< double, Eigen::Dynamic, dim >> points
) const
```


### function stress

```cpp
std::vector< Eigen::Matrix< double, dim, dim > > stress(
    Eigen::Ref< const Eigen::Matrix< double, Eigen::Dynamic, dim >> points
) const
```


## Public Attributes Documentation

### variable mSize

```cpp
static constexpr int mSize =ClusterDynamicsParameters<dim>::mSize;
```


### variable iSize

```cpp
static constexpr int iSize =ClusterDynamicsParameters<dim>::iSize;
```


### variable tag

```cpp
const std::string tag;
```


### variable microstructures

```cpp
MicrostructureContainerType & microstructures;
```


### variable lastUpdateTime

```cpp
double lastUpdateTime;
```


-------------------------------

Updated on 2026-07-23 at 17:57:58 +0000