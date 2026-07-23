---
title: model::TrialBase
summary: A class template that provides the base for all the expressions involving a TrialFunction. The expression-template mechanism is based on the CRTP pattern. 

---

# model::TrialBase



[A](Classes/class_a.md) class template that provides the base for all the expressions involving a [TrialFunction](). The expression-template mechanism is based on the [CRTP]() pattern.  [More...](#detailed-description)


`#include <TrialBase.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef double | **[Scalar](Classes/classmodel_1_1_trial_base.md#typedef-scalar)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< _TrialFunctionType >::[FiniteElementType](Classes/classmodel_1_1_trial_base.md#typedef-finiteelementtype) | **[FiniteElementType](Classes/classmodel_1_1_trial_base.md#typedef-finiteelementtype)**  |
| typedef FiniteElementType::MeshType | **[MeshType](Classes/classmodel_1_1_trial_base.md#typedef-meshtype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< _TrialFunctionType >::[ElementType](Classes/classmodel_1_1_trial_base.md#typedef-elementtype) | **[ElementType](Classes/classmodel_1_1_trial_base.md#typedef-elementtype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< _TrialFunctionType >::[BaryType](Classes/classmodel_1_1_trial_base.md#typedef-barytype) | **[BaryType](Classes/classmodel_1_1_trial_base.md#typedef-barytype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< _TrialFunctionType >::[NodeType](Classes/classmodel_1_1_trial_base.md#typedef-nodetype) | **[NodeType](Classes/classmodel_1_1_trial_base.md#typedef-nodetype)**  |
| typedef _TrialFunctionType | **[TrialFunctionType](Classes/classmodel_1_1_trial_base.md#typedef-trialfunctiontype)**  |
| typedef std::map< size_t, std::array< bool, [TypeTraits](Classes/structmodel_1_1_type_traits.md)< [TrialFunctionType](Classes/classmodel_1_1_trial_base.md#typedef-trialfunctiontype) >::[dofPerNode](Classes/classmodel_1_1_trial_base.md#variable-dofpernode) > > | **[DirichletNodeMapType](Classes/classmodel_1_1_trial_base.md#typedef-dirichletnodemaptype)**  |
| typedef std::map< size_t, double > | **[DirichletConditionContainerType](Classes/classmodel_1_1_trial_base.md#typedef-dirichletconditioncontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[init](Classes/classmodel_1_1_trial_base.md#function-init)**([FiniteElementType](Classes/classmodel_1_1_trial_base.md#typedef-finiteelementtype) & fe_in) |
| [FiniteElementType](Classes/classmodel_1_1_trial_base.md#typedef-finiteelementtype) & | **[fe](Classes/classmodel_1_1_trial_base.md#function-fe)**() |
| size_t | **[gSize](Classes/classmodel_1_1_trial_base.md#function-gsize)**() |
| Eigen::Matrix< double, Eigen::Dynamic, 1 > & | **[dofVector](Classes/classmodel_1_1_trial_base.md#function-dofvector)**() |
| Eigen::Matrix< double, [dofPerNode](Classes/classmodel_1_1_trial_base.md#variable-dofpernode), 1 > | **[dofs](Classes/classmodel_1_1_trial_base.md#function-dofs)**(const [NodeType](Classes/classmodel_1_1_trial_base.md#typedef-nodetype) & node) |
| Eigen::Matrix< double, [dofPerNode](Classes/classmodel_1_1_trial_base.md#variable-dofpernode), 1 > | **[dofs](Classes/classmodel_1_1_trial_base.md#function-dofs)**(const size_t & gID) |
| Eigen::Matrix< double, [dofPerElement](Classes/classmodel_1_1_trial_base.md#variable-dofperelement), 1 > | **[dofs](Classes/classmodel_1_1_trial_base.md#function-dofs)**(const [ElementType](Classes/classmodel_1_1_trial_base.md#typedef-elementtype) & ele) |
| const [ElementType](Classes/classmodel_1_1_trial_base.md#typedef-elementtype) & | **[element](Classes/classmodel_1_1_trial_base.md#function-element)**(const size_t & n) |
| const [MeshType](Classes/classmodel_1_1_trial_base.md#typedef-meshtype) & | **[mesh](Classes/classmodel_1_1_trial_base.md#function-mesh)**() |
| size_t | **[elementSize](Classes/classmodel_1_1_trial_base.md#function-elementsize)**() |
| size_t | **[nodeSize](Classes/classmodel_1_1_trial_base.md#function-nodesize)**() |
| const [NodeType](Classes/classmodel_1_1_trial_base.md#typedef-nodetype) & | **[node](Classes/classmodel_1_1_trial_base.md#function-node)**(const size_t & n) |
| void | **[clearDirichletConditions](Classes/classmodel_1_1_trial_base.md#function-cleardirichletconditions)**() |
| [DirichletNodeMapType](Classes/classmodel_1_1_trial_base.md#typedef-dirichletnodemaptype) & | **[dirichletNodeMap](Classes/classmodel_1_1_trial_base.md#function-dirichletnodemap)**() |
| [DirichletConditionContainerType](Classes/classmodel_1_1_trial_base.md#typedef-dirichletconditioncontainertype) & | **[dirichletConditions](Classes/classmodel_1_1_trial_base.md#function-dirichletconditions)**() |
| template <typename Condition \> <br>void | **[addDirichletCondition](Classes/classmodel_1_1_trial_base.md#function-adddirichletcondition)**(const size_t & nodeListID, const Condition & cond, const std::array< bool, [dofPerNode](Classes/classmodel_1_1_trial_base.md#variable-dofpernode) > & constrainDof) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[dim](Classes/classmodel_1_1_trial_base.md#variable-dim)**  |
| constexpr static int | **[nodesPerElement](Classes/classmodel_1_1_trial_base.md#variable-nodesperelement)**  |
| constexpr static int | **[dofPerNode](Classes/classmodel_1_1_trial_base.md#variable-dofpernode)**  |
| constexpr static int | **[dofPerElement](Classes/classmodel_1_1_trial_base.md#variable-dofperelement)**  |

## Detailed Description

```cpp
template <typename _TrialFunctionType >
class model::TrialBase;
```

[A](Classes/class_a.md) class template that provides the base for all the expressions involving a [TrialFunction](). The expression-template mechanism is based on the [CRTP]() pattern. 
## Public Types Documentation

### typedef Scalar

```cpp
typedef double model::TrialBase< _TrialFunctionType >::Scalar;
```


### typedef FiniteElementType

```cpp
typedef TypeTraits<_TrialFunctionType>::FiniteElementType model::TrialBase< _TrialFunctionType >::FiniteElementType;
```


### typedef MeshType

```cpp
typedef FiniteElementType::MeshType model::TrialBase< _TrialFunctionType >::MeshType;
```


### typedef ElementType

```cpp
typedef TypeTraits<_TrialFunctionType>::ElementType model::TrialBase< _TrialFunctionType >::ElementType;
```


### typedef BaryType

```cpp
typedef TypeTraits<_TrialFunctionType>::BaryType model::TrialBase< _TrialFunctionType >::BaryType;
```


### typedef NodeType

```cpp
typedef TypeTraits<_TrialFunctionType>::NodeType model::TrialBase< _TrialFunctionType >::NodeType;
```


### typedef TrialFunctionType

```cpp
typedef _TrialFunctionType model::TrialBase< _TrialFunctionType >::TrialFunctionType;
```


### typedef DirichletNodeMapType

```cpp
typedef std::map<size_t,std::array<bool,TypeTraits<TrialFunctionType>::dofPerNode> > model::TrialBase< _TrialFunctionType >::DirichletNodeMapType;
```


### typedef DirichletConditionContainerType

```cpp
typedef std::map<size_t,double> model::TrialBase< _TrialFunctionType >::DirichletConditionContainerType;
```


## Public Functions Documentation

### function init

```cpp
static inline void init(
    FiniteElementType & fe_in
)
```


### function fe

```cpp
static inline FiniteElementType & fe()
```


### function gSize

```cpp
static inline size_t gSize()
```


### function dofVector

```cpp
static inline Eigen::Matrix< double, Eigen::Dynamic, 1 > & dofVector()
```


[A](Classes/class_a.md) column vector of the DOFs of *this.


### function dofs

```cpp
static inline Eigen::Matrix< double, dofPerNode, 1 > dofs(
    const NodeType & node
)
```


nodethe FEM node 

[A](Classes/class_a.md) vector of the degrees of freedom of the node


### function dofs

```cpp
static inline Eigen::Matrix< double, dofPerNode, 1 > dofs(
    const size_t & gID
)
```


nodethe FEM node 

[A](Classes/class_a.md) vector of the degrees of freedom of the node


### function dofs

```cpp
static inline Eigen::Matrix< double, dofPerElement, 1 > dofs(
    const ElementType & ele
)
```


elethe element 

[A](Classes/class_a.md) vector of the degrees of freedom of *this on ele


### function element

```cpp
static inline const ElementType & element(
    const size_t & n
)
```


nthe node ID 

a const reference to the n-th node in the [FiniteElement](Classes/classmodel_1_1_finite_element.md)


### function mesh

```cpp
static inline const MeshType & mesh()
```


### function elementSize

```cpp
static inline size_t elementSize()
```


the number of elements in the [FiniteElement](Classes/classmodel_1_1_finite_element.md)


### function nodeSize

```cpp
static inline size_t nodeSize()
```


### function node

```cpp
static inline const NodeType & node(
    const size_t & n
)
```


### function clearDirichletConditions

```cpp
static inline void clearDirichletConditions()
```


### function dirichletNodeMap

```cpp
static inline DirichletNodeMapType & dirichletNodeMap()
```


[A](Classes/class_a.md) map of the nodes having a [DirichletCondition](Classes/structmodel_1_1_dirichlet_condition.md). The key is the global ID of the node (gID), and the value is an array of bool indicating which component is constrained.


### function dirichletConditions

```cpp
static inline DirichletConditionContainerType & dirichletConditions()
```


### function addDirichletCondition

```cpp
template <typename Condition >
static inline void addDirichletCondition(
    const size_t & nodeListID,
    const Condition & cond,
    const std::array< bool, dofPerNode > & constrainDof
)
```


nodeListIDID of the [FiniteElement](Classes/classmodel_1_1_finite_element.md) nodeList to which this [DirichletCondition](Classes/structmodel_1_1_dirichlet_condition.md) applies 

condthe condition object 

constrainDofarray of booleans indicating which dofs are to be constrained


## Public Attributes Documentation

### variable dim

```cpp
static constexpr static int dim =ElementType::dim;
```


### variable nodesPerElement

```cpp
static constexpr static int nodesPerElement =ElementType::nodesPerElement;
```


### variable dofPerNode

```cpp
static constexpr static int dofPerNode =TypeTraits<TrialFunctionType>::dofPerNode;
```


### variable dofPerElement

```cpp
static constexpr static int dofPerElement =TypeTraits<TrialFunctionType>::dofPerElement;
```


-------------------------------

Updated on 2026-07-23 at 17:38:50 +0000