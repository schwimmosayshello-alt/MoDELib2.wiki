---

![Diagram](images/classmodel_1_1_trial_base__coll__graph.jpg)
title: model::TrialBase
summary: A class template that provides the base for all the expressions involving a TrialFunction. The expression-template mechanism is based on the CRTP pattern. 

---

# model::TrialBase



[A](class_a) class template that provides the base for all the expressions involving a [TrialFunction](). The expression-template mechanism is based on the [CRTP]() pattern.  [More...](#detailed-description)


`#include <TrialBase.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef double | **[Scalar](classmodel_1_1_trial_base#typedef-scalar)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< _TrialFunctionType >::[FiniteElementType](classmodel_1_1_trial_base#typedef-finiteelementtype) | **[FiniteElementType](classmodel_1_1_trial_base#typedef-finiteelementtype)**  |
| typedef FiniteElementType::MeshType | **[MeshType](classmodel_1_1_trial_base#typedef-meshtype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< _TrialFunctionType >::[ElementType](classmodel_1_1_trial_base#typedef-elementtype) | **[ElementType](classmodel_1_1_trial_base#typedef-elementtype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< _TrialFunctionType >::[BaryType](classmodel_1_1_trial_base#typedef-barytype) | **[BaryType](classmodel_1_1_trial_base#typedef-barytype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< _TrialFunctionType >::[NodeType](classmodel_1_1_trial_base#typedef-nodetype) | **[NodeType](classmodel_1_1_trial_base#typedef-nodetype)**  |
| typedef _TrialFunctionType | **[TrialFunctionType](classmodel_1_1_trial_base#typedef-trialfunctiontype)**  |
| typedef std::map< size_t, std::array< bool, [TypeTraits](structmodel_1_1_type_traits)< [TrialFunctionType](classmodel_1_1_trial_base#typedef-trialfunctiontype) >::[dofPerNode](classmodel_1_1_trial_base#variable-dofpernode) > > | **[DirichletNodeMapType](classmodel_1_1_trial_base#typedef-dirichletnodemaptype)**  |
| typedef std::map< size_t, double > | **[DirichletConditionContainerType](classmodel_1_1_trial_base#typedef-dirichletconditioncontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[init](classmodel_1_1_trial_base#function-init)**([FiniteElementType](classmodel_1_1_trial_base#typedef-finiteelementtype) & fe_in) |
| [FiniteElementType](classmodel_1_1_trial_base#typedef-finiteelementtype) & | **[fe](classmodel_1_1_trial_base#function-fe)**() |
| size_t | **[gSize](classmodel_1_1_trial_base#function-gsize)**() |
| Eigen::Matrix< double, Eigen::Dynamic, 1 > & | **[dofVector](classmodel_1_1_trial_base#function-dofvector)**() |
| Eigen::Matrix< double, [dofPerNode](classmodel_1_1_trial_base#variable-dofpernode), 1 > | **[dofs](classmodel_1_1_trial_base#function-dofs)**(const [NodeType](classmodel_1_1_trial_base#typedef-nodetype) & node) |
| Eigen::Matrix< double, [dofPerNode](classmodel_1_1_trial_base#variable-dofpernode), 1 > | **[dofs](classmodel_1_1_trial_base#function-dofs)**(const size_t & gID) |
| Eigen::Matrix< double, [dofPerElement](classmodel_1_1_trial_base#variable-dofperelement), 1 > | **[dofs](classmodel_1_1_trial_base#function-dofs)**(const [ElementType](classmodel_1_1_trial_base#typedef-elementtype) & ele) |
| const [ElementType](classmodel_1_1_trial_base#typedef-elementtype) & | **[element](classmodel_1_1_trial_base#function-element)**(const size_t & n) |
| const [MeshType](classmodel_1_1_trial_base#typedef-meshtype) & | **[mesh](classmodel_1_1_trial_base#function-mesh)**() |
| size_t | **[elementSize](classmodel_1_1_trial_base#function-elementsize)**() |
| size_t | **[nodeSize](classmodel_1_1_trial_base#function-nodesize)**() |
| const [NodeType](classmodel_1_1_trial_base#typedef-nodetype) & | **[node](classmodel_1_1_trial_base#function-node)**(const size_t & n) |
| void | **[clearDirichletConditions](classmodel_1_1_trial_base#function-cleardirichletconditions)**() |
| [DirichletNodeMapType](classmodel_1_1_trial_base#typedef-dirichletnodemaptype) & | **[dirichletNodeMap](classmodel_1_1_trial_base#function-dirichletnodemap)**() |
| [DirichletConditionContainerType](classmodel_1_1_trial_base#typedef-dirichletconditioncontainertype) & | **[dirichletConditions](classmodel_1_1_trial_base#function-dirichletconditions)**() |
| template <typename Condition \> <br>void | **[addDirichletCondition](classmodel_1_1_trial_base#function-adddirichletcondition)**(const size_t & nodeListID, const Condition & cond, const std::array< bool, [dofPerNode](classmodel_1_1_trial_base#variable-dofpernode) > & constrainDof) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[dim](classmodel_1_1_trial_base#variable-dim)**  |
| constexpr static int | **[nodesPerElement](classmodel_1_1_trial_base#variable-nodesperelement)**  |
| constexpr static int | **[dofPerNode](classmodel_1_1_trial_base#variable-dofpernode)**  |
| constexpr static int | **[dofPerElement](classmodel_1_1_trial_base#variable-dofperelement)**  |

## Detailed Description

```cpp
template <typename _TrialFunctionType >
class model::TrialBase;
```

[A](class_a) class template that provides the base for all the expressions involving a [TrialFunction](). The expression-template mechanism is based on the [CRTP]() pattern. 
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


[A](class_a) column vector of the DOFs of *this.


### function dofs

```cpp
static inline Eigen::Matrix< double, dofPerNode, 1 > dofs(
    const NodeType & node
)
```


nodethe FEM node 

[A](class_a) vector of the degrees of freedom of the node


### function dofs

```cpp
static inline Eigen::Matrix< double, dofPerNode, 1 > dofs(
    const size_t & gID
)
```


nodethe FEM node 

[A](class_a) vector of the degrees of freedom of the node


### function dofs

```cpp
static inline Eigen::Matrix< double, dofPerElement, 1 > dofs(
    const ElementType & ele
)
```


elethe element 

[A](class_a) vector of the degrees of freedom of *this on ele


### function element

```cpp
static inline const ElementType & element(
    const size_t & n
)
```


nthe node ID 

a const reference to the n-th node in the [FiniteElement](classmodel_1_1_finite_element)


### function mesh

```cpp
static inline const MeshType & mesh()
```


### function elementSize

```cpp
static inline size_t elementSize()
```


the number of elements in the [FiniteElement](classmodel_1_1_finite_element)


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


[A](class_a) map of the nodes having a [DirichletCondition](structmodel_1_1_dirichlet_condition). The key is the global ID of the node (gID), and the value is an array of bool indicating which component is constrained.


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


nodeListIDID of the [FiniteElement](classmodel_1_1_finite_element) nodeList to which this [DirichletCondition](structmodel_1_1_dirichlet_condition) applies 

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

Updated on 2026-07-29 at 15:38:55 +0000
