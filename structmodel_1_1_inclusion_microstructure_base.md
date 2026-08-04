---

![Diagram](images/structmodel_1_1_inclusion_microstructure_base__inherit__graph.jpg)
title: model::InclusionMicrostructureBase

---

# model::InclusionMicrostructureBase



 [More...](#detailed-description)


`#include <InclusionMicrostructureBase.h>`

Inherits from std::map< size_t, std::shared_ptr< EshelbyInclusionBase< dim > > >, std::map< size_t, PolyhedronInclusionNodeIO< dim > >

Inherited by [model::InclusionMicrostructure< dim >](structmodel_1_1_inclusion_microstructure)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [DislocationDynamicsBase](structmodel_1_1_dislocation_dynamics_base)< dim >::[VectorDim](structmodel_1_1_inclusion_microstructure_base#typedef-vectordim) | **[VectorDim](structmodel_1_1_inclusion_microstructure_base#typedef-vectordim)**  |
| typedef [DislocationDynamicsBase](structmodel_1_1_dislocation_dynamics_base)< dim >::[MatrixDim](structmodel_1_1_inclusion_microstructure_base#typedef-matrixdim) | **[MatrixDim](structmodel_1_1_inclusion_microstructure_base#typedef-matrixdim)**  |
| typedef std::map< size_t, std::shared_ptr< [EshelbyInclusionBase](classmodel_1_1_eshelby_inclusion_base)< dim > > > | **[EshelbyInclusionContainerType](structmodel_1_1_inclusion_microstructure_base#typedef-eshelbyinclusioncontainertype)**  |
| typedef std::map< size_t, [PolyhedronInclusionNodeIO](structmodel_1_1_polyhedron_inclusion_node_i_o)< dim > > | **[PolyhedronInclusionNodeContainerType](structmodel_1_1_inclusion_microstructure_base#typedef-polyhedroninclusionnodecontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[InclusionMicrostructureBase](structmodel_1_1_inclusion_microstructure_base#function-inclusionmicrostructurebase)**([DislocationDynamicsBase](structmodel_1_1_dislocation_dynamics_base)< dim > & ddBase_in) |
| const [EshelbyInclusionContainerType](structmodel_1_1_inclusion_microstructure_base#typedef-eshelbyinclusioncontainertype) & | **[eshelbyInclusions](structmodel_1_1_inclusion_microstructure_base#function-eshelbyinclusions)**() const |
| [EshelbyInclusionContainerType](structmodel_1_1_inclusion_microstructure_base#typedef-eshelbyinclusioncontainertype) & | **[eshelbyInclusions](structmodel_1_1_inclusion_microstructure_base#function-eshelbyinclusions)**() |
| const [PolyhedronInclusionNodeContainerType](structmodel_1_1_inclusion_microstructure_base#typedef-polyhedroninclusionnodecontainertype) & | **[polyhedronInclusionNodes](structmodel_1_1_inclusion_microstructure_base#function-polyhedroninclusionnodes)**() const |
| [PolyhedronInclusionNodeContainerType](structmodel_1_1_inclusion_microstructure_base#typedef-polyhedroninclusionnodecontainertype) & | **[polyhedronInclusionNodes](structmodel_1_1_inclusion_microstructure_base#function-polyhedroninclusionnodes)**() |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [DislocationDynamicsBase](structmodel_1_1_dislocation_dynamics_base)< dim > & | **[ddBase](structmodel_1_1_inclusion_microstructure_base#variable-ddbase)**  |

## Detailed Description

```cpp
template <int dim>
struct model::InclusionMicrostructureBase;
```

## Public Types Documentation

### typedef VectorDim

```cpp
typedef DislocationDynamicsBase<dim>::VectorDim model::InclusionMicrostructureBase< dim >::VectorDim;
```


### typedef MatrixDim

```cpp
typedef DislocationDynamicsBase<dim>::MatrixDim model::InclusionMicrostructureBase< dim >::MatrixDim;
```


### typedef EshelbyInclusionContainerType

```cpp
typedef std::map<size_t,std::shared_ptr<EshelbyInclusionBase<dim> > > model::InclusionMicrostructureBase< dim >::EshelbyInclusionContainerType;
```


### typedef PolyhedronInclusionNodeContainerType

```cpp
typedef std::map<size_t,PolyhedronInclusionNodeIO<dim> > model::InclusionMicrostructureBase< dim >::PolyhedronInclusionNodeContainerType;
```


## Public Functions Documentation

### function InclusionMicrostructureBase

```cpp
InclusionMicrostructureBase(
    DislocationDynamicsBase< dim > & ddBase_in
)
```


### function eshelbyInclusions

```cpp
const EshelbyInclusionContainerType & eshelbyInclusions() const
```


### function eshelbyInclusions

```cpp
EshelbyInclusionContainerType & eshelbyInclusions()
```


### function polyhedronInclusionNodes

```cpp
const PolyhedronInclusionNodeContainerType & polyhedronInclusionNodes() const
```


### function polyhedronInclusionNodes

```cpp
PolyhedronInclusionNodeContainerType & polyhedronInclusionNodes()
```


## Public Attributes Documentation

### variable ddBase

```cpp
DislocationDynamicsBase< dim > & ddBase;
```


-------------------------------

Updated on 2026-08-04 at 19:58:17 +0000
