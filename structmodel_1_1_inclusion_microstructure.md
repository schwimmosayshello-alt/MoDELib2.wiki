---
title: model::InclusionMicrostructure

---

# model::InclusionMicrostructure



 [More...](#detailed-description)


`#include <InclusionMicrostructure.h>`

Inherits from [model::MicrostructureBase< dim >](Classes/structmodel_1_1_microstructure_base.md), [model::InclusionMicrostructureBase< dim >](Classes/structmodel_1_1_inclusion_microstructure_base.md), std::map< size_t, std::shared_ptr< EshelbyInclusionBase< dim > > >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [MicrostructureBase](Classes/structmodel_1_1_microstructure_base.md)< dim >::[ElementType](Classes/structmodel_1_1_microstructure_base.md#typedef-elementtype) | **[ElementType](Classes/structmodel_1_1_inclusion_microstructure.md#typedef-elementtype)**  |
| typedef [MicrostructureBase](Classes/structmodel_1_1_microstructure_base.md)< dim >::[SimplexDim](Classes/structmodel_1_1_microstructure_base.md#typedef-simplexdim) | **[SimplexDim](Classes/structmodel_1_1_inclusion_microstructure.md#typedef-simplexdim)**  |
| typedef [MicrostructureBase](Classes/structmodel_1_1_microstructure_base.md)< dim >::[NodeType](Classes/structmodel_1_1_microstructure_base.md#typedef-nodetype) | **[NodeType](Classes/structmodel_1_1_inclusion_microstructure.md#typedef-nodetype)**  |
| typedef [MicrostructureBase](Classes/structmodel_1_1_microstructure_base.md)< dim >::[VectorMSize](Classes/structmodel_1_1_microstructure_base.md#typedef-vectormsize) | **[VectorMSize](Classes/structmodel_1_1_inclusion_microstructure.md#typedef-vectormsize)**  |
| typedef [MicrostructureBase](Classes/structmodel_1_1_microstructure_base.md)< dim >::[MatrixDim](Classes/structmodel_1_1_inclusion_microstructure_base.md#typedef-matrixdim) | **[MatrixDim](Classes/structmodel_1_1_inclusion_microstructure.md#typedef-matrixdim)**  |
| typedef [MicrostructureBase](Classes/structmodel_1_1_microstructure_base.md)< dim >::[VectorDim](Classes/structmodel_1_1_inclusion_microstructure_base.md#typedef-vectordim) | **[VectorDim](Classes/structmodel_1_1_inclusion_microstructure.md#typedef-vectordim)**  |
| typedef [MicrostructureContainer](Classes/structmodel_1_1_microstructure_container.md)< dim > | **[MicrostructureContainerType](Classes/structmodel_1_1_inclusion_microstructure.md#typedef-microstructurecontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[InclusionMicrostructure](Classes/structmodel_1_1_inclusion_microstructure.md#function-inclusionmicrostructure)**([MicrostructureContainerType](Classes/structmodel_1_1_microstructure_base.md#typedef-microstructurecontainertype) & mc) |
| virtual void | **[initializeConfiguration](Classes/structmodel_1_1_inclusion_microstructure.md#function-initializeconfiguration)**(const [DDconfigIO](Classes/classmodel_1_1_d_dconfig_i_o.md)< dim > & configIO, const std::ofstream & f_file, const std::ofstream & F_labels) override |
| virtual void | **[solve](Classes/structmodel_1_1_inclusion_microstructure.md#function-solve)**() override |
| virtual void | **[reSolve](Classes/structmodel_1_1_inclusion_microstructure.md#function-resolve)**() override |
| virtual double | **[getDt](Classes/structmodel_1_1_inclusion_microstructure.md#function-getdt)**() const override |
| virtual void | **[output](Classes/structmodel_1_1_inclusion_microstructure.md#function-output)**([DDconfigIO](Classes/classmodel_1_1_d_dconfig_i_o.md)< dim > & configIO, [DDauxIO](Classes/structmodel_1_1_d_daux_i_o.md)< dim > & auxIO, std::ofstream & f_file, std::ofstream & F_labels) const override |
| virtual void | **[updateConfiguration](Classes/structmodel_1_1_inclusion_microstructure.md#function-updateconfiguration)**() override |
| virtual [MatrixDim](Classes/structmodel_1_1_inclusion_microstructure_base.md#typedef-matrixdim) | **[averagePlasticDistortion](Classes/structmodel_1_1_inclusion_microstructure.md#function-averageplasticdistortion)**() const override |
| virtual [MatrixDim](Classes/structmodel_1_1_inclusion_microstructure_base.md#typedef-matrixdim) | **[averagePlasticDistortionRate](Classes/structmodel_1_1_inclusion_microstructure.md#function-averageplasticdistortionrate)**() const override |
| [VectorDim](Classes/structmodel_1_1_inclusion_microstructure_base.md#typedef-vectordim) | **[displacement](Classes/structmodel_1_1_inclusion_microstructure.md#function-displacement)**(const [VectorDim](Classes/structmodel_1_1_inclusion_microstructure_base.md#typedef-vectordim) & , const [NodeType](Classes/structmodel_1_1_microstructure_base.md#typedef-nodetype) * const , const [ElementType](Classes/structmodel_1_1_microstructure_base.md#typedef-elementtype) * const , const [SimplexDim](Classes/structmodel_1_1_microstructure_base.md#typedef-simplexdim) * const ) const override |
| [MatrixDim](Classes/structmodel_1_1_inclusion_microstructure_base.md#typedef-matrixdim) | **[stress](Classes/structmodel_1_1_inclusion_microstructure.md#function-stress)**(const [VectorDim](Classes/structmodel_1_1_inclusion_microstructure_base.md#typedef-vectordim) & x, const [NodeType](Classes/structmodel_1_1_microstructure_base.md#typedef-nodetype) * const , const [ElementType](Classes/structmodel_1_1_microstructure_base.md#typedef-elementtype) * const , const [SimplexDim](Classes/structmodel_1_1_microstructure_base.md#typedef-simplexdim) * const ) const override |
| virtual [MatrixDim](Classes/structmodel_1_1_inclusion_microstructure_base.md#typedef-matrixdim) | **[averageStress](Classes/structmodel_1_1_inclusion_microstructure.md#function-averagestress)**() const override |
| [VectorDim](Classes/structmodel_1_1_inclusion_microstructure_base.md#typedef-vectordim) | **[inelasticDisplacementRate](Classes/structmodel_1_1_inclusion_microstructure.md#function-inelasticdisplacementrate)**(const [VectorDim](Classes/structmodel_1_1_inclusion_microstructure_base.md#typedef-vectordim) & x, const [NodeType](Classes/structmodel_1_1_microstructure_base.md#typedef-nodetype) * const node, const [ElementType](Classes/structmodel_1_1_microstructure_base.md#typedef-elementtype) * const ele, const [SimplexDim](Classes/structmodel_1_1_microstructure_base.md#typedef-simplexdim) * const guess) const override |
| [VectorMSize](Classes/structmodel_1_1_microstructure_base.md#typedef-vectormsize) | **[mobileConcentration](Classes/structmodel_1_1_inclusion_microstructure.md#function-mobileconcentration)**(const [VectorDim](Classes/structmodel_1_1_inclusion_microstructure_base.md#typedef-vectordim) & , const [NodeType](Classes/structmodel_1_1_microstructure_base.md#typedef-nodetype) * const , const [ElementType](Classes/structmodel_1_1_microstructure_base.md#typedef-elementtype) * const , const [SimplexDim](Classes/structmodel_1_1_microstructure_base.md#typedef-simplexdim) * const ) const override |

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
| constexpr int | **[mSize](Classes/structmodel_1_1_microstructure_base.md#variable-msize)**  |
| constexpr int | **[iSize](Classes/structmodel_1_1_microstructure_base.md#variable-isize)**  |
| const [std::string](Files/triangle_8cpp.md#variable-string) | **[tag](Classes/structmodel_1_1_microstructure_base.md#variable-tag)**  |
| [MicrostructureContainerType](Classes/structmodel_1_1_microstructure_base.md#typedef-microstructurecontainertype) & | **[microstructures](Classes/structmodel_1_1_microstructure_base.md#variable-microstructures)**  |
| double | **[lastUpdateTime](Classes/structmodel_1_1_microstructure_base.md#variable-lastupdatetime)**  |

**Public Types inherited from [model::InclusionMicrostructureBase< dim >](Classes/structmodel_1_1_inclusion_microstructure_base.md)**

|                | Name           |
| -------------- | -------------- |
| typedef std::map< size_t, std::shared_ptr< [EshelbyInclusionBase](Classes/classmodel_1_1_eshelby_inclusion_base.md)< dim > > > | **[EshelbyInclusionContainerType](Classes/structmodel_1_1_inclusion_microstructure_base.md#typedef-eshelbyinclusioncontainertype)**  |
| typedef std::map< size_t, [PolyhedronInclusionNodeIO](Classes/structmodel_1_1_polyhedron_inclusion_node_i_o.md)< dim > > | **[PolyhedronInclusionNodeContainerType](Classes/structmodel_1_1_inclusion_microstructure_base.md#typedef-polyhedroninclusionnodecontainertype)**  |

**Public Functions inherited from [model::InclusionMicrostructureBase< dim >](Classes/structmodel_1_1_inclusion_microstructure_base.md)**

|                | Name           |
| -------------- | -------------- |
| | **[InclusionMicrostructureBase](Classes/structmodel_1_1_inclusion_microstructure_base.md#function-inclusionmicrostructurebase)**([DislocationDynamicsBase](Classes/structmodel_1_1_dislocation_dynamics_base.md)< dim > & ddBase_in) |
| const [EshelbyInclusionContainerType](Classes/structmodel_1_1_inclusion_microstructure_base.md#typedef-eshelbyinclusioncontainertype) & | **[eshelbyInclusions](Classes/structmodel_1_1_inclusion_microstructure_base.md#function-eshelbyinclusions)**() const |
| [EshelbyInclusionContainerType](Classes/structmodel_1_1_inclusion_microstructure_base.md#typedef-eshelbyinclusioncontainertype) & | **[eshelbyInclusions](Classes/structmodel_1_1_inclusion_microstructure_base.md#function-eshelbyinclusions)**() |
| const [PolyhedronInclusionNodeContainerType](Classes/structmodel_1_1_inclusion_microstructure_base.md#typedef-polyhedroninclusionnodecontainertype) & | **[polyhedronInclusionNodes](Classes/structmodel_1_1_inclusion_microstructure_base.md#function-polyhedroninclusionnodes)**() const |
| [PolyhedronInclusionNodeContainerType](Classes/structmodel_1_1_inclusion_microstructure_base.md#typedef-polyhedroninclusionnodecontainertype) & | **[polyhedronInclusionNodes](Classes/structmodel_1_1_inclusion_microstructure_base.md#function-polyhedroninclusionnodes)**() |

**Public Attributes inherited from [model::InclusionMicrostructureBase< dim >](Classes/structmodel_1_1_inclusion_microstructure_base.md)**

|                | Name           |
| -------------- | -------------- |
| [DislocationDynamicsBase](Classes/structmodel_1_1_dislocation_dynamics_base.md)< dim > & | **[ddBase](Classes/structmodel_1_1_inclusion_microstructure_base.md#variable-ddbase)**  |


## Detailed Description

```cpp
template <int dim>
struct model::InclusionMicrostructure;
```

## Public Types Documentation

### typedef ElementType

```cpp
typedef MicrostructureBase<dim>::ElementType model::InclusionMicrostructure< dim >::ElementType;
```


### typedef SimplexDim

```cpp
typedef MicrostructureBase<dim>::SimplexDim model::InclusionMicrostructure< dim >::SimplexDim;
```


### typedef NodeType

```cpp
typedef MicrostructureBase<dim>::NodeType model::InclusionMicrostructure< dim >::NodeType;
```


### typedef VectorMSize

```cpp
typedef MicrostructureBase<dim>::VectorMSize model::InclusionMicrostructure< dim >::VectorMSize;
```


### typedef MatrixDim

```cpp
typedef MicrostructureBase<dim>::MatrixDim model::InclusionMicrostructure< dim >::MatrixDim;
```


### typedef VectorDim

```cpp
typedef MicrostructureBase<dim>::VectorDim model::InclusionMicrostructure< dim >::VectorDim;
```


### typedef MicrostructureContainerType

```cpp
typedef MicrostructureContainer<dim> model::InclusionMicrostructure< dim >::MicrostructureContainerType;
```


## Public Functions Documentation

### function InclusionMicrostructure

```cpp
InclusionMicrostructure(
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
    const VectorDim & x,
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
    const VectorDim & ,
    const NodeType * const ,
    const ElementType * const ,
    const SimplexDim * const 
) const override
```


-------------------------------

Updated on 2026-07-23 at 17:38:50 +0000