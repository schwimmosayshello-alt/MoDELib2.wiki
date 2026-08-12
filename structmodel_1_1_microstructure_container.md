---

![Diagram](images/structmodel_1_1_microstructure_container__inherit__graph.jpg)
title: model::MicrostructureContainer

---

# model::MicrostructureContainer



 [More...](#detailed-description)


`#include <MicrostructureContainer.h>`

Inherits from [model::MicrostructureBase< dim >](structmodel_1_1_microstructure_base), std::vector< std::shared_ptr< MicrostructureBase< dim > > >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [MicrostructureBase](structmodel_1_1_microstructure_base)< dim >::[MatrixDim](structmodel_1_1_microstructure_base#typedef-matrixdim) | **[MatrixDim](structmodel_1_1_microstructure_container#typedef-matrixdim)**  |
| typedef [MicrostructureBase](structmodel_1_1_microstructure_base)< dim >::[VectorDim](structmodel_1_1_microstructure_base#typedef-vectordim) | **[VectorDim](structmodel_1_1_microstructure_container#typedef-vectordim)**  |
| typedef [MicrostructureBase](structmodel_1_1_microstructure_base)< dim >::[ElementType](structmodel_1_1_microstructure_base#typedef-elementtype) | **[ElementType](structmodel_1_1_microstructure_container#typedef-elementtype)**  |
| typedef [MicrostructureBase](structmodel_1_1_microstructure_base)< dim >::[NodeType](structmodel_1_1_microstructure_base#typedef-nodetype) | **[NodeType](structmodel_1_1_microstructure_container#typedef-nodetype)**  |
| typedef [MicrostructureBase](structmodel_1_1_microstructure_base)< dim >::[SimplexDim](structmodel_1_1_microstructure_base#typedef-simplexdim) | **[SimplexDim](structmodel_1_1_microstructure_container#typedef-simplexdim)**  |
| typedef [MicrostructureBase](structmodel_1_1_microstructure_base)< dim >::[VectorMSize](structmodel_1_1_microstructure_base#typedef-vectormsize) | **[VectorMSize](structmodel_1_1_microstructure_container#typedef-vectormsize)**  |
| typedef [std::vector](infinite_displacement_8m#function-vector)< std::shared_ptr< [MicrostructureBase](structmodel_1_1_microstructure_base)< dim > > > | **[BaseContainerType](structmodel_1_1_microstructure_container#typedef-basecontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[MicrostructureContainer](structmodel_1_1_microstructure_container#function-microstructurecontainer)**([DislocationDynamicsBase](structmodel_1_1_dislocation_dynamics_base)< dim > & ddBase_in) |
| const [BaseContainerType](structmodel_1_1_microstructure_container#typedef-basecontainertype) & | **[microstructures](structmodel_1_1_microstructure_container#function-microstructures)**() const |
| [BaseContainerType](structmodel_1_1_microstructure_container#typedef-basecontainertype) & | **[microstructures](structmodel_1_1_microstructure_container#function-microstructures)**() |
| virtual void | **[initializeConfiguration](structmodel_1_1_microstructure_container#function-initializeconfiguration)**(const [DDconfigIO](classmodel_1_1_d_dconfig_i_o)< dim > & configIO, const std::ofstream & f_file, const std::ofstream & F_labels) override |
| virtual void | **[solve](structmodel_1_1_microstructure_container#function-solve)**() override |
| virtual void | **[reSolve](structmodel_1_1_microstructure_container#function-resolve)**() override |
| virtual double | **[getDt](structmodel_1_1_microstructure_container#function-getdt)**() const override |
| virtual void | **[output](structmodel_1_1_microstructure_container#function-output)**([DDconfigIO](classmodel_1_1_d_dconfig_i_o)< dim > & configIO, [DDauxIO](structmodel_1_1_d_daux_i_o)< dim > & auxIO, std::ofstream & f_file, std::ofstream & F_labels) const override |
| virtual void | **[updateConfiguration](structmodel_1_1_microstructure_container#function-updateconfiguration)**() override |
| virtual [MatrixDim](structmodel_1_1_microstructure_base#typedef-matrixdim) | **[averagePlasticDistortion](structmodel_1_1_microstructure_container#function-averageplasticdistortion)**() const override |
| virtual [MatrixDim](structmodel_1_1_microstructure_base#typedef-matrixdim) | **[averagePlasticDistortionRate](structmodel_1_1_microstructure_container#function-averageplasticdistortionrate)**() const override |
| virtual [VectorDim](structmodel_1_1_microstructure_base#typedef-vectordim) | **[displacement](structmodel_1_1_microstructure_container#function-displacement)**(const [VectorDim](structmodel_1_1_microstructure_base#typedef-vectordim) & x, const [NodeType](structmodel_1_1_microstructure_base#typedef-nodetype) * const node, const [ElementType](structmodel_1_1_microstructure_base#typedef-elementtype) * const ele, const [SimplexDim](structmodel_1_1_microstructure_base#typedef-simplexdim) * const guess) const override |
| virtual [MatrixDim](structmodel_1_1_microstructure_base#typedef-matrixdim) | **[stress](structmodel_1_1_microstructure_container#function-stress)**(const [VectorDim](structmodel_1_1_microstructure_base#typedef-vectordim) & x, const [NodeType](structmodel_1_1_microstructure_base#typedef-nodetype) * const node, const [ElementType](structmodel_1_1_microstructure_base#typedef-elementtype) * const ele, const [SimplexDim](structmodel_1_1_microstructure_base#typedef-simplexdim) * const guess) const override |
| virtual [MatrixDim](structmodel_1_1_microstructure_base#typedef-matrixdim) | **[averageStress](structmodel_1_1_microstructure_container#function-averagestress)**() const override |
| virtual [VectorDim](structmodel_1_1_microstructure_base#typedef-vectordim) | **[inelasticDisplacementRate](structmodel_1_1_microstructure_container#function-inelasticdisplacementrate)**(const [VectorDim](structmodel_1_1_microstructure_base#typedef-vectordim) & x, const [NodeType](structmodel_1_1_microstructure_base#typedef-nodetype) * const node, const [ElementType](structmodel_1_1_microstructure_base#typedef-elementtype) * const ele, const [SimplexDim](structmodel_1_1_microstructure_base#typedef-simplexdim) * const guess) const override |
| virtual [VectorMSize](structmodel_1_1_microstructure_base#typedef-vectormsize) | **[mobileConcentration](structmodel_1_1_microstructure_container#function-mobileconcentration)**(const [VectorDim](structmodel_1_1_microstructure_base#typedef-vectordim) & x, const [NodeType](structmodel_1_1_microstructure_base#typedef-nodetype) * const node, const [ElementType](structmodel_1_1_microstructure_base#typedef-elementtype) * const ele, const [SimplexDim](structmodel_1_1_microstructure_base#typedef-simplexdim) * const guess) const override |
| template <typename MicrostructureType \> <br>std::set< std::shared_ptr< MicrostructureType > > | **[getTypedMicrostructures](structmodel_1_1_microstructure_container#function-gettypedmicrostructures)**() const |
| template <typename MicrostructureType \> <br>std::shared_ptr< MicrostructureType > | **[getUniqueTypedMicrostructure](structmodel_1_1_microstructure_container#function-getuniquetypedmicrostructure)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [DislocationDynamicsBase](structmodel_1_1_dislocation_dynamics_base)< dim > & | **[ddBase](structmodel_1_1_microstructure_container#variable-ddbase)**  |

## Additional inherited members

**Public Types inherited from [model::MicrostructureBase< dim >](structmodel_1_1_microstructure_base)**

|                | Name           |
| -------------- | -------------- |
| typedef [MicrostructureContainer](structmodel_1_1_microstructure_container)< dim > | **[MicrostructureContainerType](structmodel_1_1_microstructure_base#typedef-microstructurecontainertype)**  |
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
| constexpr int | **[mSize](structmodel_1_1_microstructure_base#variable-msize)**  |
| constexpr int | **[iSize](structmodel_1_1_microstructure_base#variable-isize)**  |
| const [std::string](triangle_8cpp#variable-string) | **[tag](structmodel_1_1_microstructure_base#variable-tag)**  |
| double | **[lastUpdateTime](structmodel_1_1_microstructure_base#variable-lastupdatetime)**  |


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
    const VectorDim & x,
    const NodeType * const node,
    const ElementType * const ele,
    const SimplexDim * const guess
) const override
```


**Reimplements**: [model::MicrostructureBase::inelasticDisplacementRate](structmodel_1_1_microstructure_base#function-inelasticdisplacementrate)


### function mobileConcentration

```cpp
virtual VectorMSize mobileConcentration(
    const VectorDim & x,
    const NodeType * const node,
    const ElementType * const ele,
    const SimplexDim * const guess
) const override
```


**Reimplements**: [model::MicrostructureBase::mobileConcentration](structmodel_1_1_microstructure_base#function-mobileconcentration)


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

Updated on 2026-08-12 at 16:12:46 +0000
