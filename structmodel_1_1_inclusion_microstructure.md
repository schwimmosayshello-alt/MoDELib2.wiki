---

![Diagram](images/structmodel_1_1_inclusion_microstructure__inherit__graph.jpg)
title: model::InclusionMicrostructure

---

# model::InclusionMicrostructure



 [More...](#detailed-description)


`#include <InclusionMicrostructure.h>`

Inherits from [model::MicrostructureBase< dim >](structmodel_1_1_microstructure_base), [model::InclusionMicrostructureBase< dim >](structmodel_1_1_inclusion_microstructure_base), std::map< size_t, std::shared_ptr< EshelbyInclusionBase< dim > > >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [MicrostructureBase](structmodel_1_1_microstructure_base)< dim >::[ElementType](structmodel_1_1_microstructure_base#typedef-elementtype) | **[ElementType](structmodel_1_1_inclusion_microstructure#typedef-elementtype)**  |
| typedef [MicrostructureBase](structmodel_1_1_microstructure_base)< dim >::[SimplexDim](structmodel_1_1_microstructure_base#typedef-simplexdim) | **[SimplexDim](structmodel_1_1_inclusion_microstructure#typedef-simplexdim)**  |
| typedef [MicrostructureBase](structmodel_1_1_microstructure_base)< dim >::[NodeType](structmodel_1_1_microstructure_base#typedef-nodetype) | **[NodeType](structmodel_1_1_inclusion_microstructure#typedef-nodetype)**  |
| typedef [MicrostructureBase](structmodel_1_1_microstructure_base)< dim >::[VectorMSize](structmodel_1_1_microstructure_base#typedef-vectormsize) | **[VectorMSize](structmodel_1_1_inclusion_microstructure#typedef-vectormsize)**  |
| typedef [MicrostructureBase](structmodel_1_1_microstructure_base)< dim >::[MatrixDim](structmodel_1_1_inclusion_microstructure_base#typedef-matrixdim) | **[MatrixDim](structmodel_1_1_inclusion_microstructure#typedef-matrixdim)**  |
| typedef [MicrostructureBase](structmodel_1_1_microstructure_base)< dim >::[VectorDim](structmodel_1_1_inclusion_microstructure_base#typedef-vectordim) | **[VectorDim](structmodel_1_1_inclusion_microstructure#typedef-vectordim)**  |
| typedef [MicrostructureContainer](structmodel_1_1_microstructure_container)< dim > | **[MicrostructureContainerType](structmodel_1_1_inclusion_microstructure#typedef-microstructurecontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[InclusionMicrostructure](structmodel_1_1_inclusion_microstructure#function-inclusionmicrostructure)**([MicrostructureContainerType](structmodel_1_1_microstructure_base#typedef-microstructurecontainertype) & mc) |
| virtual void | **[initializeConfiguration](structmodel_1_1_inclusion_microstructure#function-initializeconfiguration)**(const [DDconfigIO](classmodel_1_1_d_dconfig_i_o)< dim > & configIO, const std::ofstream & f_file, const std::ofstream & F_labels) override |
| virtual void | **[solve](structmodel_1_1_inclusion_microstructure#function-solve)**() override |
| virtual void | **[reSolve](structmodel_1_1_inclusion_microstructure#function-resolve)**() override |
| virtual double | **[getDt](structmodel_1_1_inclusion_microstructure#function-getdt)**() const override |
| virtual void | **[output](structmodel_1_1_inclusion_microstructure#function-output)**([DDconfigIO](classmodel_1_1_d_dconfig_i_o)< dim > & configIO, [DDauxIO](structmodel_1_1_d_daux_i_o)< dim > & auxIO, std::ofstream & f_file, std::ofstream & F_labels) const override |
| virtual void | **[updateConfiguration](structmodel_1_1_inclusion_microstructure#function-updateconfiguration)**() override |
| virtual [MatrixDim](structmodel_1_1_inclusion_microstructure_base#typedef-matrixdim) | **[averagePlasticDistortion](structmodel_1_1_inclusion_microstructure#function-averageplasticdistortion)**() const override |
| virtual [MatrixDim](structmodel_1_1_inclusion_microstructure_base#typedef-matrixdim) | **[averagePlasticDistortionRate](structmodel_1_1_inclusion_microstructure#function-averageplasticdistortionrate)**() const override |
| [VectorDim](structmodel_1_1_inclusion_microstructure_base#typedef-vectordim) | **[displacement](structmodel_1_1_inclusion_microstructure#function-displacement)**(const [VectorDim](structmodel_1_1_inclusion_microstructure_base#typedef-vectordim) & , const [NodeType](structmodel_1_1_microstructure_base#typedef-nodetype) * const , const [ElementType](structmodel_1_1_microstructure_base#typedef-elementtype) * const , const [SimplexDim](structmodel_1_1_microstructure_base#typedef-simplexdim) * const ) const override |
| [MatrixDim](structmodel_1_1_inclusion_microstructure_base#typedef-matrixdim) | **[stress](structmodel_1_1_inclusion_microstructure#function-stress)**(const [VectorDim](structmodel_1_1_inclusion_microstructure_base#typedef-vectordim) & x, const [NodeType](structmodel_1_1_microstructure_base#typedef-nodetype) * const , const [ElementType](structmodel_1_1_microstructure_base#typedef-elementtype) * const , const [SimplexDim](structmodel_1_1_microstructure_base#typedef-simplexdim) * const ) const override |
| virtual [MatrixDim](structmodel_1_1_inclusion_microstructure_base#typedef-matrixdim) | **[averageStress](structmodel_1_1_inclusion_microstructure#function-averagestress)**() const override |
| [VectorDim](structmodel_1_1_inclusion_microstructure_base#typedef-vectordim) | **[inelasticDisplacementRate](structmodel_1_1_inclusion_microstructure#function-inelasticdisplacementrate)**(const [VectorDim](structmodel_1_1_inclusion_microstructure_base#typedef-vectordim) & x, const [NodeType](structmodel_1_1_microstructure_base#typedef-nodetype) * const node, const [ElementType](structmodel_1_1_microstructure_base#typedef-elementtype) * const ele, const [SimplexDim](structmodel_1_1_microstructure_base#typedef-simplexdim) * const guess) const override |
| [VectorMSize](structmodel_1_1_microstructure_base#typedef-vectormsize) | **[mobileConcentration](structmodel_1_1_inclusion_microstructure#function-mobileconcentration)**(const [VectorDim](structmodel_1_1_inclusion_microstructure_base#typedef-vectordim) & , const [NodeType](structmodel_1_1_microstructure_base#typedef-nodetype) * const , const [ElementType](structmodel_1_1_microstructure_base#typedef-elementtype) * const , const [SimplexDim](structmodel_1_1_microstructure_base#typedef-simplexdim) * const ) const override |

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
| constexpr int | **[mSize](structmodel_1_1_microstructure_base#variable-msize)**  |
| constexpr int | **[iSize](structmodel_1_1_microstructure_base#variable-isize)**  |
| const [std::string](triangle_8cpp#variable-string) | **[tag](structmodel_1_1_microstructure_base#variable-tag)**  |
| [MicrostructureContainerType](structmodel_1_1_microstructure_base#typedef-microstructurecontainertype) & | **[microstructures](structmodel_1_1_microstructure_base#variable-microstructures)**  |
| double | **[lastUpdateTime](structmodel_1_1_microstructure_base#variable-lastupdatetime)**  |

**Public Types inherited from [model::InclusionMicrostructureBase< dim >](structmodel_1_1_inclusion_microstructure_base)**

|                | Name           |
| -------------- | -------------- |
| typedef std::map< size_t, std::shared_ptr< [EshelbyInclusionBase](classmodel_1_1_eshelby_inclusion_base)< dim > > > | **[EshelbyInclusionContainerType](structmodel_1_1_inclusion_microstructure_base#typedef-eshelbyinclusioncontainertype)**  |
| typedef std::map< size_t, [PolyhedronInclusionNodeIO](structmodel_1_1_polyhedron_inclusion_node_i_o)< dim > > | **[PolyhedronInclusionNodeContainerType](structmodel_1_1_inclusion_microstructure_base#typedef-polyhedroninclusionnodecontainertype)**  |

**Public Functions inherited from [model::InclusionMicrostructureBase< dim >](structmodel_1_1_inclusion_microstructure_base)**

|                | Name           |
| -------------- | -------------- |
| | **[InclusionMicrostructureBase](structmodel_1_1_inclusion_microstructure_base#function-inclusionmicrostructurebase)**([DislocationDynamicsBase](structmodel_1_1_dislocation_dynamics_base)< dim > & ddBase_in) |
| const [EshelbyInclusionContainerType](structmodel_1_1_inclusion_microstructure_base#typedef-eshelbyinclusioncontainertype) & | **[eshelbyInclusions](structmodel_1_1_inclusion_microstructure_base#function-eshelbyinclusions)**() const |
| [EshelbyInclusionContainerType](structmodel_1_1_inclusion_microstructure_base#typedef-eshelbyinclusioncontainertype) & | **[eshelbyInclusions](structmodel_1_1_inclusion_microstructure_base#function-eshelbyinclusions)**() |
| const [PolyhedronInclusionNodeContainerType](structmodel_1_1_inclusion_microstructure_base#typedef-polyhedroninclusionnodecontainertype) & | **[polyhedronInclusionNodes](structmodel_1_1_inclusion_microstructure_base#function-polyhedroninclusionnodes)**() const |
| [PolyhedronInclusionNodeContainerType](structmodel_1_1_inclusion_microstructure_base#typedef-polyhedroninclusionnodecontainertype) & | **[polyhedronInclusionNodes](structmodel_1_1_inclusion_microstructure_base#function-polyhedroninclusionnodes)**() |

**Public Attributes inherited from [model::InclusionMicrostructureBase< dim >](structmodel_1_1_inclusion_microstructure_base)**

|                | Name           |
| -------------- | -------------- |
| [DislocationDynamicsBase](structmodel_1_1_dislocation_dynamics_base)< dim > & | **[ddBase](structmodel_1_1_inclusion_microstructure_base#variable-ddbase)**  |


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
    const VectorDim & ,
    const NodeType * const ,
    const ElementType * const ,
    const SimplexDim * const 
) const override
```


-------------------------------

Updated on 2026-08-04 at 19:58:18 +0000
