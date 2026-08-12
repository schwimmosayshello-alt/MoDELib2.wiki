---

![Diagram](images/structmodel_1_1_microstructure_base__inherit__graph.jpg)
title: model::MicrostructureBase

---

# model::MicrostructureBase



 [More...](#detailed-description)


`#include <MicrostructureBase.h>`

Inherited by [model::MicrostructureContainer< _dim >](structmodel_1_1_microstructure_container), [model::ClusterDynamics< dim >](structmodel_1_1_cluster_dynamics), [model::DislocationNetwork< dim >](classmodel_1_1_dislocation_network), [model::ElasticDeformation< dim >](structmodel_1_1_elastic_deformation), [model::InclusionMicrostructure< dim >](structmodel_1_1_inclusion_microstructure), [model::MicrostructureContainer< dim >](structmodel_1_1_microstructure_container)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [MicrostructureContainer](structmodel_1_1_microstructure_container)< dim > | **[MicrostructureContainerType](structmodel_1_1_microstructure_base#typedef-microstructurecontainertype)**  |
| typedef [Simplex](classmodel_1_1_simplex)< dim, dim > | **[SimplexDim](structmodel_1_1_microstructure_base#typedef-simplexdim)**  |
| typedef [DislocationDynamicsBase](structmodel_1_1_dislocation_dynamics_base)< dim >::[ElementType](structmodel_1_1_microstructure_base#typedef-elementtype) | **[ElementType](structmodel_1_1_microstructure_base#typedef-elementtype)**  |
| typedef [FiniteElement](classmodel_1_1_finite_element)< [ElementType](structmodel_1_1_microstructure_base#typedef-elementtype) > | **[FiniteElementType](structmodel_1_1_microstructure_base#typedef-finiteelementtype)**  |
| typedef ElementType::NodeType | **[NodeType](structmodel_1_1_microstructure_base#typedef-nodetype)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDim](structmodel_1_1_microstructure_base#typedef-matrixdim)**  |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](structmodel_1_1_microstructure_base#typedef-vectordim)**  |
| typedef Eigen::Matrix< double, [mSize](structmodel_1_1_microstructure_base#variable-msize), 1 > | **[VectorMSize](structmodel_1_1_microstructure_base#typedef-vectormsize)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[MicrostructureBase](structmodel_1_1_microstructure_base#function-microstructurebase)**(const [std::string](triangle_8cpp#variable-string) & tag_in, [MicrostructureContainer](structmodel_1_1_microstructure_container)< dim > & m_in) |
| virtual | **[~MicrostructureBase](structmodel_1_1_microstructure_base#function-~microstructurebase)**() =default |
| double | **[timeSinceLastUpdate](structmodel_1_1_microstructure_base#function-timesincelastupdate)**() const |
| std::set< const [Grain](classmodel_1_1_grain)< dim > * > | **[pointGrains](structmodel_1_1_microstructure_base#function-pointgrains)**(const [VectorDim](structmodel_1_1_microstructure_base#typedef-vectordim) & x, const [NodeType](structmodel_1_1_microstructure_base#typedef-nodetype) *const node, const [ElementType](structmodel_1_1_microstructure_base#typedef-elementtype) *const ele, const [SimplexDim](structmodel_1_1_microstructure_base#typedef-simplexdim) *const guess) const |
| virtual void | **[initializeConfiguration](structmodel_1_1_microstructure_base#function-initializeconfiguration)**(const [DDconfigIO](classmodel_1_1_d_dconfig_i_o)< dim > & configIO, const std::ofstream & f_file, const std::ofstream & F_labels) =0 |
| virtual void | **[solve](structmodel_1_1_microstructure_base#function-solve)**() =0 |
| virtual void | **[reSolve](structmodel_1_1_microstructure_base#function-resolve)**() =0 |
| virtual double | **[getDt](structmodel_1_1_microstructure_base#function-getdt)**() const =0 |
| virtual void | **[output](structmodel_1_1_microstructure_base#function-output)**([DDconfigIO](classmodel_1_1_d_dconfig_i_o)< dim > & configIO, [DDauxIO](structmodel_1_1_d_daux_i_o)< dim > & auxIO, std::ofstream & f_file, std::ofstream & F_labels) const =0 |
| virtual void | **[updateConfiguration](structmodel_1_1_microstructure_base#function-updateconfiguration)**() =0 |
| virtual [MatrixDim](structmodel_1_1_microstructure_base#typedef-matrixdim) | **[averagePlasticDistortion](structmodel_1_1_microstructure_base#function-averageplasticdistortion)**() const =0 |
| virtual [MatrixDim](structmodel_1_1_microstructure_base#typedef-matrixdim) | **[averagePlasticDistortionRate](structmodel_1_1_microstructure_base#function-averageplasticdistortionrate)**() const =0 |
| virtual [VectorDim](structmodel_1_1_microstructure_base#typedef-vectordim) | **[displacement](structmodel_1_1_microstructure_base#function-displacement)**(const [VectorDim](structmodel_1_1_microstructure_base#typedef-vectordim) & , const [NodeType](structmodel_1_1_microstructure_base#typedef-nodetype) * const , const [ElementType](structmodel_1_1_microstructure_base#typedef-elementtype) * const , const [SimplexDim](structmodel_1_1_microstructure_base#typedef-simplexdim) * const ) const =0 |
| virtual [MatrixDim](structmodel_1_1_microstructure_base#typedef-matrixdim) | **[stress](structmodel_1_1_microstructure_base#function-stress)**(const [VectorDim](structmodel_1_1_microstructure_base#typedef-vectordim) & , const [NodeType](structmodel_1_1_microstructure_base#typedef-nodetype) * const , const [ElementType](structmodel_1_1_microstructure_base#typedef-elementtype) * const , const [SimplexDim](structmodel_1_1_microstructure_base#typedef-simplexdim) * const ) const =0 |
| virtual [MatrixDim](structmodel_1_1_microstructure_base#typedef-matrixdim) | **[averageStress](structmodel_1_1_microstructure_base#function-averagestress)**() const =0 |
| virtual [VectorDim](structmodel_1_1_microstructure_base#typedef-vectordim) | **[inelasticDisplacementRate](structmodel_1_1_microstructure_base#function-inelasticdisplacementrate)**(const [VectorDim](structmodel_1_1_microstructure_base#typedef-vectordim) & , const [NodeType](structmodel_1_1_microstructure_base#typedef-nodetype) * const , const [ElementType](structmodel_1_1_microstructure_base#typedef-elementtype) * const , const [SimplexDim](structmodel_1_1_microstructure_base#typedef-simplexdim) * const ) const =0 |
| virtual [VectorMSize](structmodel_1_1_microstructure_base#typedef-vectormsize) | **[mobileConcentration](structmodel_1_1_microstructure_base#function-mobileconcentration)**(const [VectorDim](structmodel_1_1_microstructure_base#typedef-vectordim) & , const [NodeType](structmodel_1_1_microstructure_base#typedef-nodetype) * const , const [ElementType](structmodel_1_1_microstructure_base#typedef-elementtype) * const , const [SimplexDim](structmodel_1_1_microstructure_base#typedef-simplexdim) * const ) const =0 |
| Eigen::Matrix< double, Eigen::Dynamic, dim > | **[displacement](structmodel_1_1_microstructure_base#function-displacement)**(Eigen::Ref< const Eigen::Matrix< double, Eigen::Dynamic, dim >> points) const |
| [std::vector](infinite_displacement_8m#function-vector)< Eigen::Matrix< double, dim, dim > > | **[stress](structmodel_1_1_microstructure_base#function-stress)**(Eigen::Ref< const Eigen::Matrix< double, Eigen::Dynamic, dim >> points) const |

## Public Attributes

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


**Reimplemented by**: [model::ClusterDynamics::initializeConfiguration](structmodel_1_1_cluster_dynamics#function-initializeconfiguration), [model::DislocationNetwork::initializeConfiguration](classmodel_1_1_dislocation_network#function-initializeconfiguration), [model::MicrostructureContainer::initializeConfiguration](structmodel_1_1_microstructure_container#function-initializeconfiguration), [model::MicrostructureContainer::initializeConfiguration](structmodel_1_1_microstructure_container#function-initializeconfiguration), [model::ElasticDeformation::initializeConfiguration](structmodel_1_1_elastic_deformation#function-initializeconfiguration), [model::InclusionMicrostructure::initializeConfiguration](structmodel_1_1_inclusion_microstructure#function-initializeconfiguration)


### function solve

```cpp
virtual void solve() =0
```


**Reimplemented by**: [model::ClusterDynamics::solve](structmodel_1_1_cluster_dynamics#function-solve), [model::DislocationNetwork::solve](classmodel_1_1_dislocation_network#function-solve), [model::MicrostructureContainer::solve](structmodel_1_1_microstructure_container#function-solve), [model::MicrostructureContainer::solve](structmodel_1_1_microstructure_container#function-solve), [model::ElasticDeformation::solve](structmodel_1_1_elastic_deformation#function-solve), [model::InclusionMicrostructure::solve](structmodel_1_1_inclusion_microstructure#function-solve)


### function reSolve

```cpp
virtual void reSolve() =0
```


**Reimplemented by**: [model::ClusterDynamics::reSolve](structmodel_1_1_cluster_dynamics#function-resolve), [model::DislocationNetwork::reSolve](classmodel_1_1_dislocation_network#function-resolve), [model::MicrostructureContainer::reSolve](structmodel_1_1_microstructure_container#function-resolve), [model::MicrostructureContainer::reSolve](structmodel_1_1_microstructure_container#function-resolve), [model::ElasticDeformation::reSolve](structmodel_1_1_elastic_deformation#function-resolve), [model::InclusionMicrostructure::reSolve](structmodel_1_1_inclusion_microstructure#function-resolve)


### function getDt

```cpp
virtual double getDt() const =0
```


**Reimplemented by**: [model::ClusterDynamics::getDt](structmodel_1_1_cluster_dynamics#function-getdt), [model::DislocationNetwork::getDt](classmodel_1_1_dislocation_network#function-getdt), [model::MicrostructureContainer::getDt](structmodel_1_1_microstructure_container#function-getdt), [model::MicrostructureContainer::getDt](structmodel_1_1_microstructure_container#function-getdt), [model::ElasticDeformation::getDt](structmodel_1_1_elastic_deformation#function-getdt), [model::InclusionMicrostructure::getDt](structmodel_1_1_inclusion_microstructure#function-getdt)


### function output

```cpp
virtual void output(
    DDconfigIO< dim > & configIO,
    DDauxIO< dim > & auxIO,
    std::ofstream & f_file,
    std::ofstream & F_labels
) const =0
```


**Reimplemented by**: [model::ClusterDynamics::output](structmodel_1_1_cluster_dynamics#function-output), [model::DislocationNetwork::output](classmodel_1_1_dislocation_network#function-output), [model::MicrostructureContainer::output](structmodel_1_1_microstructure_container#function-output), [model::MicrostructureContainer::output](structmodel_1_1_microstructure_container#function-output), [model::ElasticDeformation::output](structmodel_1_1_elastic_deformation#function-output), [model::InclusionMicrostructure::output](structmodel_1_1_inclusion_microstructure#function-output)


### function updateConfiguration

```cpp
virtual void updateConfiguration() =0
```


**Reimplemented by**: [model::ClusterDynamics::updateConfiguration](structmodel_1_1_cluster_dynamics#function-updateconfiguration), [model::DislocationNetwork::updateConfiguration](classmodel_1_1_dislocation_network#function-updateconfiguration), [model::MicrostructureContainer::updateConfiguration](structmodel_1_1_microstructure_container#function-updateconfiguration), [model::MicrostructureContainer::updateConfiguration](structmodel_1_1_microstructure_container#function-updateconfiguration), [model::ElasticDeformation::updateConfiguration](structmodel_1_1_elastic_deformation#function-updateconfiguration), [model::InclusionMicrostructure::updateConfiguration](structmodel_1_1_inclusion_microstructure#function-updateconfiguration)


### function averagePlasticDistortion

```cpp
virtual MatrixDim averagePlasticDistortion() const =0
```


**Reimplemented by**: [model::ClusterDynamics::averagePlasticDistortion](structmodel_1_1_cluster_dynamics#function-averageplasticdistortion), [model::DislocationNetwork::averagePlasticDistortion](classmodel_1_1_dislocation_network#function-averageplasticdistortion), [model::MicrostructureContainer::averagePlasticDistortion](structmodel_1_1_microstructure_container#function-averageplasticdistortion), [model::MicrostructureContainer::averagePlasticDistortion](structmodel_1_1_microstructure_container#function-averageplasticdistortion), [model::ElasticDeformation::averagePlasticDistortion](structmodel_1_1_elastic_deformation#function-averageplasticdistortion), [model::InclusionMicrostructure::averagePlasticDistortion](structmodel_1_1_inclusion_microstructure#function-averageplasticdistortion)


### function averagePlasticDistortionRate

```cpp
virtual MatrixDim averagePlasticDistortionRate() const =0
```


**Reimplemented by**: [model::ClusterDynamics::averagePlasticDistortionRate](structmodel_1_1_cluster_dynamics#function-averageplasticdistortionrate), [model::DislocationNetwork::averagePlasticDistortionRate](classmodel_1_1_dislocation_network#function-averageplasticdistortionrate), [model::MicrostructureContainer::averagePlasticDistortionRate](structmodel_1_1_microstructure_container#function-averageplasticdistortionrate), [model::MicrostructureContainer::averagePlasticDistortionRate](structmodel_1_1_microstructure_container#function-averageplasticdistortionrate), [model::ElasticDeformation::averagePlasticDistortionRate](structmodel_1_1_elastic_deformation#function-averageplasticdistortionrate), [model::InclusionMicrostructure::averagePlasticDistortionRate](structmodel_1_1_inclusion_microstructure#function-averageplasticdistortionrate)


### function displacement

```cpp
virtual VectorDim displacement(
    const VectorDim & ,
    const NodeType * const ,
    const ElementType * const ,
    const SimplexDim * const 
) const =0
```


**Reimplemented by**: [model::MicrostructureContainer::displacement](structmodel_1_1_microstructure_container#function-displacement), [model::MicrostructureContainer::displacement](structmodel_1_1_microstructure_container#function-displacement), [model::ElasticDeformation::displacement](structmodel_1_1_elastic_deformation#function-displacement)


### function stress

```cpp
virtual MatrixDim stress(
    const VectorDim & ,
    const NodeType * const ,
    const ElementType * const ,
    const SimplexDim * const 
) const =0
```


**Reimplemented by**: [model::MicrostructureContainer::stress](structmodel_1_1_microstructure_container#function-stress), [model::MicrostructureContainer::stress](structmodel_1_1_microstructure_container#function-stress), [model::ElasticDeformation::stress](structmodel_1_1_elastic_deformation#function-stress)


### function averageStress

```cpp
virtual MatrixDim averageStress() const =0
```


**Reimplemented by**: [model::ClusterDynamics::averageStress](structmodel_1_1_cluster_dynamics#function-averagestress), [model::DislocationNetwork::averageStress](classmodel_1_1_dislocation_network#function-averagestress), [model::MicrostructureContainer::averageStress](structmodel_1_1_microstructure_container#function-averagestress), [model::MicrostructureContainer::averageStress](structmodel_1_1_microstructure_container#function-averagestress), [model::ElasticDeformation::averageStress](structmodel_1_1_elastic_deformation#function-averagestress), [model::InclusionMicrostructure::averageStress](structmodel_1_1_inclusion_microstructure#function-averagestress)


### function inelasticDisplacementRate

```cpp
virtual VectorDim inelasticDisplacementRate(
    const VectorDim & ,
    const NodeType * const ,
    const ElementType * const ,
    const SimplexDim * const 
) const =0
```


**Reimplemented by**: [model::MicrostructureContainer::inelasticDisplacementRate](structmodel_1_1_microstructure_container#function-inelasticdisplacementrate), [model::MicrostructureContainer::inelasticDisplacementRate](structmodel_1_1_microstructure_container#function-inelasticdisplacementrate), [model::ElasticDeformation::inelasticDisplacementRate](structmodel_1_1_elastic_deformation#function-inelasticdisplacementrate)


### function mobileConcentration

```cpp
virtual VectorMSize mobileConcentration(
    const VectorDim & ,
    const NodeType * const ,
    const ElementType * const ,
    const SimplexDim * const 
) const =0
```


**Reimplemented by**: [model::MicrostructureContainer::mobileConcentration](structmodel_1_1_microstructure_container#function-mobileconcentration), [model::MicrostructureContainer::mobileConcentration](structmodel_1_1_microstructure_container#function-mobileconcentration), [model::ElasticDeformation::mobileConcentration](structmodel_1_1_elastic_deformation#function-mobileconcentration)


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

Updated on 2026-08-12 at 16:21:11 +0000
