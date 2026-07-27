---
title: model::MicrostructureContainer

---

# model::MicrostructureContainer



 [More...](#detailed-description)


`#include <MicrostructureContainer.h>`

Inherits from [model::MicrostructureBase< dim >](Classes/structmodel_1_1_microstructure_base.md), std::vector< std::shared_ptr< MicrostructureBase< dim > > >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [MicrostructureBase](Classes/structmodel_1_1_microstructure_base.md)< dim >::[MatrixDim](Classes/structmodel_1_1_microstructure_base.md#typedef-matrixdim) | **[MatrixDim](Classes/structmodel_1_1_microstructure_container.md#typedef-matrixdim)**  |
| typedef [MicrostructureBase](Classes/structmodel_1_1_microstructure_base.md)< dim >::[VectorDim](Classes/structmodel_1_1_microstructure_base.md#typedef-vectordim) | **[VectorDim](Classes/structmodel_1_1_microstructure_container.md#typedef-vectordim)**  |
| typedef [MicrostructureBase](Classes/structmodel_1_1_microstructure_base.md)< dim >::[ElementType](Classes/structmodel_1_1_microstructure_base.md#typedef-elementtype) | **[ElementType](Classes/structmodel_1_1_microstructure_container.md#typedef-elementtype)**  |
| typedef [MicrostructureBase](Classes/structmodel_1_1_microstructure_base.md)< dim >::[NodeType](Classes/structmodel_1_1_microstructure_base.md#typedef-nodetype) | **[NodeType](Classes/structmodel_1_1_microstructure_container.md#typedef-nodetype)**  |
| typedef [MicrostructureBase](Classes/structmodel_1_1_microstructure_base.md)< dim >::[SimplexDim](Classes/structmodel_1_1_microstructure_base.md#typedef-simplexdim) | **[SimplexDim](Classes/structmodel_1_1_microstructure_container.md#typedef-simplexdim)**  |
| typedef [MicrostructureBase](Classes/structmodel_1_1_microstructure_base.md)< dim >::[VectorMSize](Classes/structmodel_1_1_microstructure_base.md#typedef-vectormsize) | **[VectorMSize](Classes/structmodel_1_1_microstructure_container.md#typedef-vectormsize)**  |
| typedef [std::vector](Files/infinite_displacement_8m.md#function-vector)< std::shared_ptr< [MicrostructureBase](Classes/structmodel_1_1_microstructure_base.md)< dim > > > | **[BaseContainerType](Classes/structmodel_1_1_microstructure_container.md#typedef-basecontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[MicrostructureContainer](Classes/structmodel_1_1_microstructure_container.md#function-microstructurecontainer)**([DislocationDynamicsBase](Classes/structmodel_1_1_dislocation_dynamics_base.md)< dim > & ddBase_in) |
| const [BaseContainerType](Classes/structmodel_1_1_microstructure_container.md#typedef-basecontainertype) & | **[microstructures](Classes/structmodel_1_1_microstructure_container.md#function-microstructures)**() const |
| [BaseContainerType](Classes/structmodel_1_1_microstructure_container.md#typedef-basecontainertype) & | **[microstructures](Classes/structmodel_1_1_microstructure_container.md#function-microstructures)**() |
| virtual void | **[initializeConfiguration](Classes/structmodel_1_1_microstructure_container.md#function-initializeconfiguration)**(const [DDconfigIO](Classes/classmodel_1_1_d_dconfig_i_o.md)< dim > & configIO, const std::ofstream & f_file, const std::ofstream & F_labels) override |
| virtual void | **[solve](Classes/structmodel_1_1_microstructure_container.md#function-solve)**() override |
| virtual void | **[reSolve](Classes/structmodel_1_1_microstructure_container.md#function-resolve)**() override |
| virtual double | **[getDt](Classes/structmodel_1_1_microstructure_container.md#function-getdt)**() const override |
| virtual void | **[output](Classes/structmodel_1_1_microstructure_container.md#function-output)**([DDconfigIO](Classes/classmodel_1_1_d_dconfig_i_o.md)< dim > & configIO, [DDauxIO](Classes/structmodel_1_1_d_daux_i_o.md)< dim > & auxIO, std::ofstream & f_file, std::ofstream & F_labels) const override |
| virtual void | **[updateConfiguration](Classes/structmodel_1_1_microstructure_container.md#function-updateconfiguration)**() override |
| virtual [MatrixDim](Classes/structmodel_1_1_microstructure_base.md#typedef-matrixdim) | **[averagePlasticDistortion](Classes/structmodel_1_1_microstructure_container.md#function-averageplasticdistortion)**() const override |
| virtual [MatrixDim](Classes/structmodel_1_1_microstructure_base.md#typedef-matrixdim) | **[averagePlasticDistortionRate](Classes/structmodel_1_1_microstructure_container.md#function-averageplasticdistortionrate)**() const override |
| virtual [VectorDim](Classes/structmodel_1_1_microstructure_base.md#typedef-vectordim) | **[displacement](Classes/structmodel_1_1_microstructure_container.md#function-displacement)**(const [VectorDim](Classes/structmodel_1_1_microstructure_base.md#typedef-vectordim) & x, const [NodeType](Classes/structmodel_1_1_microstructure_base.md#typedef-nodetype) * const node, const [ElementType](Classes/structmodel_1_1_microstructure_base.md#typedef-elementtype) * const ele, const [SimplexDim](Classes/structmodel_1_1_microstructure_base.md#typedef-simplexdim) * const guess) const override |
| virtual [MatrixDim](Classes/structmodel_1_1_microstructure_base.md#typedef-matrixdim) | **[stress](Classes/structmodel_1_1_microstructure_container.md#function-stress)**(const [VectorDim](Classes/structmodel_1_1_microstructure_base.md#typedef-vectordim) & x, const [NodeType](Classes/structmodel_1_1_microstructure_base.md#typedef-nodetype) * const node, const [ElementType](Classes/structmodel_1_1_microstructure_base.md#typedef-elementtype) * const ele, const [SimplexDim](Classes/structmodel_1_1_microstructure_base.md#typedef-simplexdim) * const guess) const override |
| virtual [MatrixDim](Classes/structmodel_1_1_microstructure_base.md#typedef-matrixdim) | **[averageStress](Classes/structmodel_1_1_microstructure_container.md#function-averagestress)**() const override |
| virtual [VectorDim](Classes/structmodel_1_1_microstructure_base.md#typedef-vectordim) | **[inelasticDisplacementRate](Classes/structmodel_1_1_microstructure_container.md#function-inelasticdisplacementrate)**(const [VectorDim](Classes/structmodel_1_1_microstructure_base.md#typedef-vectordim) & x, const [NodeType](Classes/structmodel_1_1_microstructure_base.md#typedef-nodetype) * const node, const [ElementType](Classes/structmodel_1_1_microstructure_base.md#typedef-elementtype) * const ele, const [SimplexDim](Classes/structmodel_1_1_microstructure_base.md#typedef-simplexdim) * const guess) const override |
| virtual [VectorMSize](Classes/structmodel_1_1_microstructure_base.md#typedef-vectormsize) | **[mobileConcentration](Classes/structmodel_1_1_microstructure_container.md#function-mobileconcentration)**(const [VectorDim](Classes/structmodel_1_1_microstructure_base.md#typedef-vectordim) & x, const [NodeType](Classes/structmodel_1_1_microstructure_base.md#typedef-nodetype) * const node, const [ElementType](Classes/structmodel_1_1_microstructure_base.md#typedef-elementtype) * const ele, const [SimplexDim](Classes/structmodel_1_1_microstructure_base.md#typedef-simplexdim) * const guess) const override |
| template <typename MicrostructureType \> <br>std::set< std::shared_ptr< MicrostructureType > > | **[getTypedMicrostructures](Classes/structmodel_1_1_microstructure_container.md#function-gettypedmicrostructures)**() const |
| template <typename MicrostructureType \> <br>std::shared_ptr< MicrostructureType > | **[getUniqueTypedMicrostructure](Classes/structmodel_1_1_microstructure_container.md#function-getuniquetypedmicrostructure)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [DislocationDynamicsBase](Classes/structmodel_1_1_dislocation_dynamics_base.md)< dim > & | **[ddBase](Classes/structmodel_1_1_microstructure_container.md#variable-ddbase)**  |

## Additional inherited members

**Public Types inherited from [model::MicrostructureBase< dim >](Classes/structmodel_1_1_microstructure_base.md)**

|                | Name           |
| -------------- | -------------- |
| typedef [MicrostructureContainer](Classes/structmodel_1_1_microstructure_container.md)< dim > | **[MicrostructureContainerType](Classes/structmodel_1_1_microstructure_base.md#typedef-microstructurecontainertype)**  |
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
| constexpr int | **[mSize](Classes/structmodel_1_1_microstructure_base.md#variable-msize)**  |
| constexpr int | **[iSize](Classes/structmodel_1_1_microstructure_base.md#variable-isize)**  |
| const [std::string](Files/triangle_8cpp.md#variable-string) | **[tag](Classes/structmodel_1_1_microstructure_base.md#variable-tag)**  |
| double | **[lastUpdateTime](Classes/structmodel_1_1_microstructure_base.md#variable-lastupdatetime)**  |


## Detailed Description

```cpp
template <int dim>
struct model::MicrostructureContainer;
```

## Public Types Documentation

### typedef MatrixDim

```cpp
typedef MicrostructureBase<dim>::MatrixDim model::MicrostructureContainer< dim >::MatrixDim;
```


### typedef VectorDim

```cpp
typedef MicrostructureBase<dim>::VectorDim model::MicrostructureContainer< dim >::VectorDim;
```


### typedef ElementType

```cpp
typedef MicrostructureBase<dim>::ElementType model::MicrostructureContainer< dim >::ElementType;
```


### typedef NodeType

```cpp
typedef MicrostructureBase<dim>::NodeType model::MicrostructureContainer< dim >::NodeType;
```


### typedef SimplexDim

```cpp
typedef MicrostructureBase<dim>::SimplexDim model::MicrostructureContainer< dim >::SimplexDim;
```


### typedef VectorMSize

```cpp
typedef MicrostructureBase<dim>::VectorMSize model::MicrostructureContainer< dim >::VectorMSize;
```


### typedef BaseContainerType

```cpp
typedef std::vector<std::shared_ptr<MicrostructureBase<dim> > > model::MicrostructureContainer< dim >::BaseContainerType;
```


## Public Functions Documentation

### function MicrostructureContainer

```cpp
MicrostructureContainer(
    DislocationDynamicsBase< dim > & ddBase_in
)
```


### function microstructures

```cpp
const BaseContainerType & microstructures() const
```


### function microstructures

```cpp
BaseContainerType & microstructures()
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
    const VectorDim & x,
    const NodeType * const node,
    const ElementType * const ele,
    const SimplexDim * const guess
) const override
```


**Reimplements**: [model::MicrostructureBase::inelasticDisplacementRate](Classes/structmodel_1_1_microstructure_base.md#function-inelasticdisplacementrate)


### function mobileConcentration

```cpp
virtual VectorMSize mobileConcentration(
    const VectorDim & x,
    const NodeType * const node,
    const ElementType * const ele,
    const SimplexDim * const guess
) const override
```


**Reimplements**: [model::MicrostructureBase::mobileConcentration](Classes/structmodel_1_1_microstructure_base.md#function-mobileconcentration)


### function getTypedMicrostructures

```cpp
template <typename MicrostructureType >
inline std::set< std::shared_ptr< MicrostructureType > > getTypedMicrostructures() const
```


### function getUniqueTypedMicrostructure

```cpp
template <typename MicrostructureType >
inline std::shared_ptr< MicrostructureType > getUniqueTypedMicrostructure() const
```


## Public Attributes Documentation

### variable ddBase

```cpp
DislocationDynamicsBase< dim > & ddBase;
```


-------------------------------

Updated on 2026-07-27 at 18:56:10 +0000