---

![Diagram](images/structmodel_1_1_cluster_dynamics__inherit__graph.jpg)
title: model::ClusterDynamics

---

# model::ClusterDynamics



 [More...](#detailed-description)


`#include <ClusterDynamics.h>`

Inherits from [model::MicrostructureBase< dim >](structmodel_1_1_microstructure_base)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [MicrostructureBase](structmodel_1_1_microstructure_base)< dim >::[MatrixDim](structmodel_1_1_cluster_dynamics#typedef-matrixdim) | **[MatrixDim](structmodel_1_1_cluster_dynamics#typedef-matrixdim)**  |
| typedef [MicrostructureBase](structmodel_1_1_microstructure_base)< dim >::[VectorDim](structmodel_1_1_cluster_dynamics#typedef-vectordim) | **[VectorDim](structmodel_1_1_cluster_dynamics#typedef-vectordim)**  |
| typedef [MicrostructureContainer](structmodel_1_1_microstructure_container)< dim > | **[MicrostructureContainerType](structmodel_1_1_cluster_dynamics#typedef-microstructurecontainertype)**  |
| typedef [MicrostructureBase](structmodel_1_1_microstructure_base)< dim >::[ElementType](structmodel_1_1_cluster_dynamics#typedef-elementtype) | **[ElementType](structmodel_1_1_cluster_dynamics#typedef-elementtype)**  |
| typedef [MicrostructureBase](structmodel_1_1_microstructure_base)< dim >::[SimplexDim](structmodel_1_1_cluster_dynamics#typedef-simplexdim) | **[SimplexDim](structmodel_1_1_cluster_dynamics#typedef-simplexdim)**  |
| typedef [MicrostructureBase](structmodel_1_1_microstructure_base)< dim >::[NodeType](structmodel_1_1_cluster_dynamics#typedef-nodetype) | **[NodeType](structmodel_1_1_cluster_dynamics#typedef-nodetype)**  |
| typedef [MicrostructureBase](structmodel_1_1_microstructure_base)< dim >::[VectorMSize](structmodel_1_1_cluster_dynamics#typedef-vectormsize) | **[VectorMSize](structmodel_1_1_cluster_dynamics#typedef-vectormsize)**  |
| typedef [UniformController](structmodel_1_1_uniform_controller)< [mSize](structmodel_1_1_cluster_dynamics#variable-msize) *dim > | **[UniformControllerType](structmodel_1_1_cluster_dynamics#typedef-uniformcontrollertype)**  |
| typedef std::map< size_t, const std::unique_ptr< [UniformControllerType](structmodel_1_1_cluster_dynamics#typedef-uniformcontrollertype) > > | **[UniformControllerContainerType](structmodel_1_1_cluster_dynamics#typedef-uniformcontrollercontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[ClusterDynamics](structmodel_1_1_cluster_dynamics#function-clusterdynamics)**([MicrostructureContainerType](structmodel_1_1_cluster_dynamics#typedef-microstructurecontainertype) & mc) |
| virtual void | **[initializeConfiguration](structmodel_1_1_cluster_dynamics#function-initializeconfiguration)**(const [DDconfigIO](classmodel_1_1_d_dconfig_i_o)< dim > & configIO, const std::ofstream & f_file, const std::ofstream & F_labels) override |
| virtual void | **[solve](structmodel_1_1_cluster_dynamics#function-solve)**() override |
| virtual void | **[reSolve](structmodel_1_1_cluster_dynamics#function-resolve)**() override |
| virtual double | **[getDt](structmodel_1_1_cluster_dynamics#function-getdt)**() const override |
| virtual void | **[output](structmodel_1_1_cluster_dynamics#function-output)**([DDconfigIO](classmodel_1_1_d_dconfig_i_o)< dim > & configIO, [DDauxIO](structmodel_1_1_d_daux_i_o)< dim > & auxIO, std::ofstream & f_file, std::ofstream & F_labels) const override |
| virtual void | **[updateConfiguration](structmodel_1_1_cluster_dynamics#function-updateconfiguration)**() override |
| virtual [MatrixDim](structmodel_1_1_cluster_dynamics#typedef-matrixdim) | **[averagePlasticDistortion](structmodel_1_1_cluster_dynamics#function-averageplasticdistortion)**() const override |
| virtual [MatrixDim](structmodel_1_1_cluster_dynamics#typedef-matrixdim) | **[averagePlasticDistortionRate](structmodel_1_1_cluster_dynamics#function-averageplasticdistortionrate)**() const override |
| [VectorDim](structmodel_1_1_cluster_dynamics#typedef-vectordim) | **[displacement](structmodel_1_1_cluster_dynamics#function-displacement)**(const [VectorDim](structmodel_1_1_cluster_dynamics#typedef-vectordim) & , const [NodeType](structmodel_1_1_cluster_dynamics#typedef-nodetype) * const , const [ElementType](structmodel_1_1_cluster_dynamics#typedef-elementtype) * const , const [SimplexDim](structmodel_1_1_cluster_dynamics#typedef-simplexdim) * const ) const override |
| [MatrixDim](structmodel_1_1_cluster_dynamics#typedef-matrixdim) | **[stress](structmodel_1_1_cluster_dynamics#function-stress)**(const [VectorDim](structmodel_1_1_cluster_dynamics#typedef-vectordim) & , const [NodeType](structmodel_1_1_cluster_dynamics#typedef-nodetype) * const , const [ElementType](structmodel_1_1_cluster_dynamics#typedef-elementtype) * const , const [SimplexDim](structmodel_1_1_cluster_dynamics#typedef-simplexdim) * const ) const override |
| virtual [MatrixDim](structmodel_1_1_cluster_dynamics#typedef-matrixdim) | **[averageStress](structmodel_1_1_cluster_dynamics#function-averagestress)**() const override |
| [VectorDim](structmodel_1_1_cluster_dynamics#typedef-vectordim) | **[inelasticDisplacementRate](structmodel_1_1_cluster_dynamics#function-inelasticdisplacementrate)**(const [VectorDim](structmodel_1_1_cluster_dynamics#typedef-vectordim) & x, const [NodeType](structmodel_1_1_cluster_dynamics#typedef-nodetype) * const node, const [ElementType](structmodel_1_1_cluster_dynamics#typedef-elementtype) * const ele, const [SimplexDim](structmodel_1_1_cluster_dynamics#typedef-simplexdim) * const guess) const override |
| [VectorMSize](structmodel_1_1_cluster_dynamics#typedef-vectormsize) | **[mobileConcentration](structmodel_1_1_cluster_dynamics#function-mobileconcentration)**(const [VectorDim](structmodel_1_1_cluster_dynamics#typedef-vectordim) & x, const [NodeType](structmodel_1_1_cluster_dynamics#typedef-nodetype) * const node, const [ElementType](structmodel_1_1_cluster_dynamics#typedef-elementtype) * const ele, const [SimplexDim](structmodel_1_1_cluster_dynamics#typedef-simplexdim) * const guess) const override |
| void | **[applyBoundaryConditions](structmodel_1_1_cluster_dynamics#function-applyboundaryconditions)**() |
| [UniformControllerContainerType](structmodel_1_1_cluster_dynamics#typedef-uniformcontrollercontainertype) | **[getUniformControllers](structmodel_1_1_cluster_dynamics#function-getuniformcontrollers)**(const [DislocationDynamicsBase](structmodel_1_1_dislocation_dynamics_base)< dim > & ddBase, const [ClusterDynamicsParameters](structmodel_1_1_cluster_dynamics_parameters)< dim > & cdp) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[mSize](structmodel_1_1_cluster_dynamics#variable-msize)**  |
| constexpr int | **[iSize](structmodel_1_1_cluster_dynamics#variable-isize)**  |
| const [ClusterDynamicsParameters](structmodel_1_1_cluster_dynamics_parameters)< dim > | **[cdp](structmodel_1_1_cluster_dynamics#variable-cdp)**  |
| const bool | **[useClusterDynamicsFEM](structmodel_1_1_cluster_dynamics#variable-useclusterdynamicsfem)**  |
| const std::unique_ptr< [ClusterDynamicsFEM](structmodel_1_1_cluster_dynamics_f_e_m)< dim > > | **[clusterDynamicsFEM](structmodel_1_1_cluster_dynamics#variable-clusterdynamicsfem)**  |
| [UniformControllerContainerType](structmodel_1_1_cluster_dynamics#typedef-uniformcontrollercontainertype) | **[uniformControllers](structmodel_1_1_cluster_dynamics#variable-uniformcontrollers)**  |

## Additional inherited members

**Public Types inherited from [model::MicrostructureBase< dim >](structmodel_1_1_microstructure_base)**

|                | Name           |
| -------------- | -------------- |
| typedef [FiniteElement](classmodel_1_1_finite_element)< [ElementType](structmodel_1_1_microstructure_base#typedef-elementtype) > | **[FiniteElementType](structmodel_1_1_microstructure_base#typedef-finiteelementtype)**  |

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
| const [std::string](triangle_8cpp#variable-string) | **[tag](structmodel_1_1_microstructure_base#variable-tag)**  |
| [MicrostructureContainerType](structmodel_1_1_microstructure_base#typedef-microstructurecontainertype) & | **[microstructures](structmodel_1_1_microstructure_base#variable-microstructures)**  |
| double | **[lastUpdateTime](structmodel_1_1_microstructure_base#variable-lastupdatetime)**  |


## Detailed Description

```cpp
template <int dim>
struct model::ClusterDynamics;
```

## Public Types Documentation

### typedef MatrixDim

```cpp
typedef MicrostructureBase<dim>::MatrixDim model::ClusterDynamics< dim >::MatrixDim;
```


### typedef VectorDim

```cpp
typedef MicrostructureBase<dim>::VectorDim model::ClusterDynamics< dim >::VectorDim;
```


### typedef MicrostructureContainerType

```cpp
typedef MicrostructureContainer<dim> model::ClusterDynamics< dim >::MicrostructureContainerType;
```


### typedef ElementType

```cpp
typedef MicrostructureBase<dim>::ElementType model::ClusterDynamics< dim >::ElementType;
```


### typedef SimplexDim

```cpp
typedef MicrostructureBase<dim>::SimplexDim model::ClusterDynamics< dim >::SimplexDim;
```


### typedef NodeType

```cpp
typedef MicrostructureBase<dim>::NodeType model::ClusterDynamics< dim >::NodeType;
```


### typedef VectorMSize

```cpp
typedef MicrostructureBase<dim>::VectorMSize model::ClusterDynamics< dim >::VectorMSize;
```


### typedef UniformControllerType

```cpp
typedef UniformController<mSize*dim> model::ClusterDynamics< dim >::UniformControllerType;
```


### typedef UniformControllerContainerType

```cpp
typedef std::map<size_t,const std::unique_ptr<UniformControllerType> > model::ClusterDynamics< dim >::UniformControllerContainerType;
```


## Public Functions Documentation

### function ClusterDynamics

```cpp
ClusterDynamics(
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
VectorDim displacement(
    const VectorDim & ,
    const NodeType * const ,
    const ElementType * const ,
    const SimplexDim * const 
) const override
```


### function stress

```cpp
MatrixDim stress(
    const VectorDim & ,
    const NodeType * const ,
    const ElementType * const ,
    const SimplexDim * const 
) const override
```


### function averageStress

```cpp
virtual MatrixDim averageStress() const override
```


**Reimplements**: [model::MicrostructureBase::averageStress](structmodel_1_1_microstructure_base#function-averagestress)


### function inelasticDisplacementRate

```cpp
VectorDim inelasticDisplacementRate(
    const VectorDim & x,
    const NodeType * const node,
    const ElementType * const ele,
    const SimplexDim * const guess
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


### function applyBoundaryConditions

```cpp
void applyBoundaryConditions()
```


### function getUniformControllers

```cpp
static UniformControllerContainerType getUniformControllers(
    const DislocationDynamicsBase< dim > & ddBase,
    const ClusterDynamicsParameters< dim > & cdp
)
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


### variable cdp

```cpp
const ClusterDynamicsParameters< dim > cdp;
```


### variable useClusterDynamicsFEM

```cpp
const bool useClusterDynamicsFEM;
```


### variable clusterDynamicsFEM

```cpp
const std::unique_ptr< ClusterDynamicsFEM< dim > > clusterDynamicsFEM;
```


### variable uniformControllers

```cpp
UniformControllerContainerType uniformControllers;
```


-------------------------------

Updated on 2026-09-04 at 15:28:05 +0000
