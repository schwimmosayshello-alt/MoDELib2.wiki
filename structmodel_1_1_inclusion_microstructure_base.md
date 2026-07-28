---
title: model::InclusionMicrostructureBase

---

# model::InclusionMicrostructureBase



 [More...](#detailed-description)


`#include <InclusionMicrostructureBase.h>`

Inherits from std::map< size_t, std::shared_ptr< EshelbyInclusionBase< dim > > >, std::map< size_t, PolyhedronInclusionNodeIO< dim > >

Inherited by [model::InclusionMicrostructure< dim >](Classes/structmodel_1_1_inclusion_microstructure.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [DislocationDynamicsBase](Classes/structmodel_1_1_dislocation_dynamics_base.md)< dim >::[VectorDim](Classes/structmodel_1_1_inclusion_microstructure_base.md#typedef-vectordim) | **[VectorDim](Classes/structmodel_1_1_inclusion_microstructure_base.md#typedef-vectordim)**  |
| typedef [DislocationDynamicsBase](Classes/structmodel_1_1_dislocation_dynamics_base.md)< dim >::[MatrixDim](Classes/structmodel_1_1_inclusion_microstructure_base.md#typedef-matrixdim) | **[MatrixDim](Classes/structmodel_1_1_inclusion_microstructure_base.md#typedef-matrixdim)**  |
| typedef std::map< size_t, std::shared_ptr< [EshelbyInclusionBase](Classes/classmodel_1_1_eshelby_inclusion_base.md)< dim > > > | **[EshelbyInclusionContainerType](Classes/structmodel_1_1_inclusion_microstructure_base.md#typedef-eshelbyinclusioncontainertype)**  |
| typedef std::map< size_t, [PolyhedronInclusionNodeIO](Classes/structmodel_1_1_polyhedron_inclusion_node_i_o.md)< dim > > | **[PolyhedronInclusionNodeContainerType](Classes/structmodel_1_1_inclusion_microstructure_base.md#typedef-polyhedroninclusionnodecontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[InclusionMicrostructureBase](Classes/structmodel_1_1_inclusion_microstructure_base.md#function-inclusionmicrostructurebase)**([DislocationDynamicsBase](Classes/structmodel_1_1_dislocation_dynamics_base.md)< dim > & ddBase_in) |
| const [EshelbyInclusionContainerType](Classes/structmodel_1_1_inclusion_microstructure_base.md#typedef-eshelbyinclusioncontainertype) & | **[eshelbyInclusions](Classes/structmodel_1_1_inclusion_microstructure_base.md#function-eshelbyinclusions)**() const |
| [EshelbyInclusionContainerType](Classes/structmodel_1_1_inclusion_microstructure_base.md#typedef-eshelbyinclusioncontainertype) & | **[eshelbyInclusions](Classes/structmodel_1_1_inclusion_microstructure_base.md#function-eshelbyinclusions)**() |
| const [PolyhedronInclusionNodeContainerType](Classes/structmodel_1_1_inclusion_microstructure_base.md#typedef-polyhedroninclusionnodecontainertype) & | **[polyhedronInclusionNodes](Classes/structmodel_1_1_inclusion_microstructure_base.md#function-polyhedroninclusionnodes)**() const |
| [PolyhedronInclusionNodeContainerType](Classes/structmodel_1_1_inclusion_microstructure_base.md#typedef-polyhedroninclusionnodecontainertype) & | **[polyhedronInclusionNodes](Classes/structmodel_1_1_inclusion_microstructure_base.md#function-polyhedroninclusionnodes)**() |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [DislocationDynamicsBase](Classes/structmodel_1_1_dislocation_dynamics_base.md)< dim > & | **[ddBase](Classes/structmodel_1_1_inclusion_microstructure_base.md#variable-ddbase)**  |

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

Updated on 2026-07-28 at 15:02:37 +0000