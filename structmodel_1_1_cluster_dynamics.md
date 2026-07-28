---
title: model::ClusterDynamics

---

# model::ClusterDynamics



 [More...](#detailed-description)


`#include <ClusterDynamics.h>`

Inherits from [model::MicrostructureBase< dim >](Classes/structmodel_1_1_microstructure_base.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [MicrostructureBase](Classes/structmodel_1_1_microstructure_base.md)< dim >::[MatrixDim](Classes/structmodel_1_1_cluster_dynamics.md#typedef-matrixdim) | **[MatrixDim](Classes/structmodel_1_1_cluster_dynamics.md#typedef-matrixdim)**  |
| typedef [MicrostructureBase](Classes/structmodel_1_1_microstructure_base.md)< dim >::[VectorDim](Classes/structmodel_1_1_cluster_dynamics.md#typedef-vectordim) | **[VectorDim](Classes/structmodel_1_1_cluster_dynamics.md#typedef-vectordim)**  |
| typedef [MicrostructureContainer](Classes/structmodel_1_1_microstructure_container.md)< dim > | **[MicrostructureContainerType](Classes/structmodel_1_1_cluster_dynamics.md#typedef-microstructurecontainertype)**  |
| typedef [MicrostructureBase](Classes/structmodel_1_1_microstructure_base.md)< dim >::[ElementType](Classes/structmodel_1_1_cluster_dynamics.md#typedef-elementtype) | **[ElementType](Classes/structmodel_1_1_cluster_dynamics.md#typedef-elementtype)**  |
| typedef [MicrostructureBase](Classes/structmodel_1_1_microstructure_base.md)< dim >::[SimplexDim](Classes/structmodel_1_1_cluster_dynamics.md#typedef-simplexdim) | **[SimplexDim](Classes/structmodel_1_1_cluster_dynamics.md#typedef-simplexdim)**  |
| typedef [MicrostructureBase](Classes/structmodel_1_1_microstructure_base.md)< dim >::[NodeType](Classes/structmodel_1_1_cluster_dynamics.md#typedef-nodetype) | **[NodeType](Classes/structmodel_1_1_cluster_dynamics.md#typedef-nodetype)**  |
| typedef [MicrostructureBase](Classes/structmodel_1_1_microstructure_base.md)< dim >::[VectorMSize](Classes/structmodel_1_1_cluster_dynamics.md#typedef-vectormsize) | **[VectorMSize](Classes/structmodel_1_1_cluster_dynamics.md#typedef-vectormsize)**  |
| typedef [UniformController](Classes/structmodel_1_1_uniform_controller.md)< [mSize](Classes/structmodel_1_1_cluster_dynamics.md#variable-msize) *dim > | **[UniformControllerType](Classes/structmodel_1_1_cluster_dynamics.md#typedef-uniformcontrollertype)**  |
| typedef std::map< size_t, const std::unique_ptr< [UniformControllerType](Classes/structmodel_1_1_cluster_dynamics.md#typedef-uniformcontrollertype) > > | **[UniformControllerContainerType](Classes/structmodel_1_1_cluster_dynamics.md#typedef-uniformcontrollercontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[ClusterDynamics](Classes/structmodel_1_1_cluster_dynamics.md#function-clusterdynamics)**([MicrostructureContainerType](Classes/structmodel_1_1_cluster_dynamics.md#typedef-microstructurecontainertype) & mc) |
| virtual void | **[initializeConfiguration](Classes/structmodel_1_1_cluster_dynamics.md#function-initializeconfiguration)**(const [DDconfigIO](Classes/classmodel_1_1_d_dconfig_i_o.md)< dim > & configIO, const std::ofstream & f_file, const std::ofstream & F_labels) override |
| virtual void | **[solve](Classes/structmodel_1_1_cluster_dynamics.md#function-solve)**() override |
| virtual void | **[reSolve](Classes/structmodel_1_1_cluster_dynamics.md#function-resolve)**() override |
| virtual double | **[getDt](Classes/structmodel_1_1_cluster_dynamics.md#function-getdt)**() const override |
| virtual void | **[output](Classes/structmodel_1_1_cluster_dynamics.md#function-output)**([DDconfigIO](Classes/classmodel_1_1_d_dconfig_i_o.md)< dim > & configIO, [DDauxIO](Classes/structmodel_1_1_d_daux_i_o.md)< dim > & auxIO, std::ofstream & f_file, std::ofstream & F_labels) const override |
| virtual void | **[updateConfiguration](Classes/structmodel_1_1_cluster_dynamics.md#function-updateconfiguration)**() override |
| virtual [MatrixDim](Classes/structmodel_1_1_cluster_dynamics.md#typedef-matrixdim) | **[averagePlasticDistortion](Classes/structmodel_1_1_cluster_dynamics.md#function-averageplasticdistortion)**() const override |
| virtual [MatrixDim](Classes/structmodel_1_1_cluster_dynamics.md#typedef-matrixdim) | **[averagePlasticDistortionRate](Classes/structmodel_1_1_cluster_dynamics.md#function-averageplasticdistortionrate)**() const override |
| [VectorDim](Classes/structmodel_1_1_cluster_dynamics.md#typedef-vectordim) | **[displacement](Classes/structmodel_1_1_cluster_dynamics.md#function-displacement)**(const [VectorDim](Classes/structmodel_1_1_cluster_dynamics.md#typedef-vectordim) & , const [NodeType](Classes/structmodel_1_1_cluster_dynamics.md#typedef-nodetype) * const , const [ElementType](Classes/structmodel_1_1_cluster_dynamics.md#typedef-elementtype) * const , const [SimplexDim](Classes/structmodel_1_1_cluster_dynamics.md#typedef-simplexdim) * const ) const override |
| [MatrixDim](Classes/structmodel_1_1_cluster_dynamics.md#typedef-matrixdim) | **[stress](Classes/structmodel_1_1_cluster_dynamics.md#function-stress)**(const [VectorDim](Classes/structmodel_1_1_cluster_dynamics.md#typedef-vectordim) & , const [NodeType](Classes/structmodel_1_1_cluster_dynamics.md#typedef-nodetype) * const , const [ElementType](Classes/structmodel_1_1_cluster_dynamics.md#typedef-elementtype) * const , const [SimplexDim](Classes/structmodel_1_1_cluster_dynamics.md#typedef-simplexdim) * const ) const override |
| virtual [MatrixDim](Classes/structmodel_1_1_cluster_dynamics.md#typedef-matrixdim) | **[averageStress](Classes/structmodel_1_1_cluster_dynamics.md#function-averagestress)**() const override |
| [VectorDim](Classes/structmodel_1_1_cluster_dynamics.md#typedef-vectordim) | **[inelasticDisplacementRate](Classes/structmodel_1_1_cluster_dynamics.md#function-inelasticdisplacementrate)**(const [VectorDim](Classes/structmodel_1_1_cluster_dynamics.md#typedef-vectordim) & x, const [NodeType](Classes/structmodel_1_1_cluster_dynamics.md#typedef-nodetype) * const node, const [ElementType](Classes/structmodel_1_1_cluster_dynamics.md#typedef-elementtype) * const ele, const [SimplexDim](Classes/structmodel_1_1_cluster_dynamics.md#typedef-simplexdim) * const guess) const override |
| [VectorMSize](Classes/structmodel_1_1_cluster_dynamics.md#typedef-vectormsize) | **[mobileConcentration](Classes/structmodel_1_1_cluster_dynamics.md#function-mobileconcentration)**(const [VectorDim](Classes/structmodel_1_1_cluster_dynamics.md#typedef-vectordim) & x, const [NodeType](Classes/structmodel_1_1_cluster_dynamics.md#typedef-nodetype) * const node, const [ElementType](Classes/structmodel_1_1_cluster_dynamics.md#typedef-elementtype) * const ele, const [SimplexDim](Classes/structmodel_1_1_cluster_dynamics.md#typedef-simplexdim) * const guess) const override |
| void | **[applyBoundaryConditions](Classes/structmodel_1_1_cluster_dynamics.md#function-applyboundaryconditions)**() |
| [UniformControllerContainerType](Classes/structmodel_1_1_cluster_dynamics.md#typedef-uniformcontrollercontainertype) | **[getUniformControllers](Classes/structmodel_1_1_cluster_dynamics.md#function-getuniformcontrollers)**(const [DislocationDynamicsBase](Classes/structmodel_1_1_dislocation_dynamics_base.md)< dim > & ddBase, const [ClusterDynamicsParameters](Classes/structmodel_1_1_cluster_dynamics_parameters.md)< dim > & cdp) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[mSize](Classes/structmodel_1_1_cluster_dynamics.md#variable-msize)**  |
| constexpr int | **[iSize](Classes/structmodel_1_1_cluster_dynamics.md#variable-isize)**  |
| const [ClusterDynamicsParameters](Classes/structmodel_1_1_cluster_dynamics_parameters.md)< dim > | **[cdp](Classes/structmodel_1_1_cluster_dynamics.md#variable-cdp)**  |
| const bool | **[useClusterDynamicsFEM](Classes/structmodel_1_1_cluster_dynamics.md#variable-useclusterdynamicsfem)**  |
| const std::unique_ptr< [ClusterDynamicsFEM](Classes/structmodel_1_1_cluster_dynamics_f_e_m.md)< dim > > | **[clusterDynamicsFEM](Classes/structmodel_1_1_cluster_dynamics.md#variable-clusterdynamicsfem)**  |
| [UniformControllerContainerType](Classes/structmodel_1_1_cluster_dynamics.md#typedef-uniformcontrollercontainertype) | **[uniformControllers](Classes/structmodel_1_1_cluster_dynamics.md#variable-uniformcontrollers)**  |

## Additional inherited members

**Public Types inherited from [model::MicrostructureBase< dim >](Classes/structmodel_1_1_microstructure_base.md)**

|                | Name           |
| -------------- | -------------- |
| typedef [FiniteElement](Classes/classmodel_1_1_finite_element.md)< [ElementType](Classes/structmodel_1_1_microstructure_base.md#typedef-elementtype) > | **[FiniteElementType](Classes/structmodel_1_1_microstructure_base.md#typedef-finiteelementtype)**  |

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
| const [std::string](Files/triangle_8cpp.md#variable-string) | **[tag](Classes/structmodel_1_1_microstructure_base.md#variable-tag)**  |
| [MicrostructureContainerType](Classes/structmodel_1_1_microstructure_base.md#typedef-microstructurecontainertype) & | **[microstructures](Classes/structmodel_1_1_microstructure_base.md#variable-microstructures)**  |
| double | **[lastUpdateTime](Classes/structmodel_1_1_microstructure_base.md#variable-lastupdatetime)**  |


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


**Reimplements**: [model::MicrostructureBase::averageStress](Classes/structmodel_1_1_microstructure_base.md#function-averagestress)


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

Updated on 2026-07-28 at 15:02:37 +0000