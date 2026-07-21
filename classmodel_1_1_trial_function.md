---
title: model::TrialFunction

---

# model::TrialFunction



 [More...](#detailed-description)


`#include <TrialFunction.h>`

Inherits from [model::TrialExpressionBase< TrialFunction< _name, _nComponents, _FiniteElementType > >](Classes/structmodel_1_1_trial_expression_base.md), [model::InstanceCount< TrialFunction< _name, _nComponents, _FiniteElementType > >](Classes/classmodel_1_1_instance_count.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef double | **[Scalar](Classes/classmodel_1_1_trial_function.md#typedef-scalar)**  |
| typedef _FiniteElementType | **[FiniteElementType](Classes/classmodel_1_1_trial_function.md#typedef-finiteelementtype)**  |
| typedef FiniteElementType::ElementType | **[ElementType](Classes/classmodel_1_1_trial_function.md#typedef-elementtype)**  |
| typedef FiniteElementType::NodeType | **[NodeType](Classes/classmodel_1_1_trial_function.md#typedef-nodetype)**  |
| typedef [TrialFunction](Classes/classmodel_1_1_trial_function.md)< _name, _nComponents, [FiniteElementType](Classes/classmodel_1_1_trial_function.md#typedef-finiteelementtype) > | **[TrialFunctionType](Classes/classmodel_1_1_trial_function.md#typedef-trialfunctiontype)**  |
| typedef std::map< size_t, double > | **[DirichletConditionContainerType](Classes/classmodel_1_1_trial_function.md#typedef-dirichletconditioncontainertype)**  |
| typedef std::map< size_t, std::array< bool, [dofPerNode](Classes/classmodel_1_1_trial_function.md#variable-dofpernode) > > | **[DirichletNodeMapType](Classes/classmodel_1_1_trial_function.md#typedef-dirichletnodemaptype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< [TrialFunctionType](Classes/classmodel_1_1_trial_function.md#typedef-trialfunctiontype) >::[BaryType](Classes/classmodel_1_1_trial_function.md#typedef-barytype) | **[BaryType](Classes/classmodel_1_1_trial_function.md#typedef-barytype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< [TrialFunctionType](Classes/classmodel_1_1_trial_function.md#typedef-trialfunctiontype) >::[ShapeFunctionMatrixType](Classes/classmodel_1_1_trial_function.md#typedef-shapefunctionmatrixtype) | **[ShapeFunctionMatrixType](Classes/classmodel_1_1_trial_function.md#typedef-shapefunctionmatrixtype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< [TrialFunctionType](Classes/classmodel_1_1_trial_function.md#typedef-trialfunctiontype) >::[ShapeFunctionGradMatrixType](Classes/classmodel_1_1_trial_function.md#typedef-shapefunctiongradmatrixtype) | **[ShapeFunctionGradMatrixType](Classes/classmodel_1_1_trial_function.md#typedef-shapefunctiongradmatrixtype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< [TrialFunctionType](Classes/classmodel_1_1_trial_function.md#typedef-trialfunctiontype) >::[ShapeFunctionDefMatrixType](Classes/classmodel_1_1_trial_function.md#typedef-shapefunctiondefmatrixtype) | **[ShapeFunctionDefMatrixType](Classes/classmodel_1_1_trial_function.md#typedef-shapefunctiondefmatrixtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[TrialFunction](Classes/classmodel_1_1_trial_function.md#function-trialfunction)**([FiniteElementType](Classes/classmodel_1_1_trial_function.md#typedef-finiteelementtype) & fe)<br>[A](Classes/class_a.md) const reference of the [FiniteElement](Classes/classmodel_1_1_finite_element.md) over which *this is constructed.  |
| | **[TrialFunction](Classes/classmodel_1_1_trial_function.md#function-trialfunction)**(const [TrialFunctionType](Classes/classmodel_1_1_trial_function.md#typedef-trialfunctiontype) & other) =delete |
| | **[TrialFunction](Classes/classmodel_1_1_trial_function.md#function-trialfunction)**([TrialFunctionType](Classes/classmodel_1_1_trial_function.md#typedef-trialfunctiontype) && other) =default |
| [FiniteElementType](Classes/classmodel_1_1_trial_function.md#typedef-finiteelementtype) & | **[fe](Classes/classmodel_1_1_trial_function.md#function-fe)**() const |
| [TrialFunctionType](Classes/classmodel_1_1_trial_function.md#typedef-trialfunctiontype) & | **[operator=](Classes/classmodel_1_1_trial_function.md#function-operator=)**(const double & c) |
| [TrialFunctionType](Classes/classmodel_1_1_trial_function.md#typedef-trialfunctiontype) & | **[setConstant](Classes/classmodel_1_1_trial_function.md#function-setconstant)**(const Eigen::Matrix< double, _nComponents, 1 > & c) |
| [TrialFunctionType](Classes/classmodel_1_1_trial_function.md#typedef-trialfunctiontype) & | **[operator=](Classes/classmodel_1_1_trial_function.md#function-operator=)**(const Eigen::VectorXd & temp) |
| [TrialFunctionType](Classes/classmodel_1_1_trial_function.md#typedef-trialfunctiontype) & | **[operator+=](Classes/classmodel_1_1_trial_function.md#function-operator+=)**(const Eigen::VectorXd & temp) |
| [TrialFunctionType](Classes/classmodel_1_1_trial_function.md#typedef-trialfunctiontype) & | **[operator-=](Classes/classmodel_1_1_trial_function.md#function-operator-=)**(const Eigen::VectorXd & temp) |
| size_t | **[gSize](Classes/classmodel_1_1_trial_function.md#function-gsize)**() const |
| size_t | **[elementSize](Classes/classmodel_1_1_trial_function.md#function-elementsize)**() const |
| size_t | **[nodeSize](Classes/classmodel_1_1_trial_function.md#function-nodesize)**() const |
| const [NodeType](Classes/classmodel_1_1_trial_function.md#typedef-nodetype) & | **[node](Classes/classmodel_1_1_trial_function.md#function-node)**(const size_t & n) const |
| template <typename Condition \> <br>void | **[addDirichletCondition](Classes/classmodel_1_1_trial_function.md#function-adddirichletcondition)**(const size_t & nodeListID, const Condition & cond, const std::array< bool, [dofPerNode](Classes/classmodel_1_1_trial_function.md#variable-dofpernode) > & constrainDof) |
| void | **[clearDirichletConditions](Classes/classmodel_1_1_trial_function.md#function-cleardirichletconditions)**() |
| [DirichletConditionContainerType](Classes/classmodel_1_1_trial_function.md#typedef-dirichletconditioncontainertype) & | **[dirichletConditions](Classes/classmodel_1_1_trial_function.md#function-dirichletconditions)**() const |
| [DirichletNodeMapType](Classes/classmodel_1_1_trial_function.md#typedef-dirichletnodemaptype) & | **[dirichletNodeMap](Classes/classmodel_1_1_trial_function.md#function-dirichletnodemap)**() const |
| const Eigen::Matrix< double, Eigen::Dynamic, 1 > & | **[dofVector](Classes/classmodel_1_1_trial_function.md#function-dofvector)**() const |
| Eigen::Matrix< double, [dofPerNode](Classes/classmodel_1_1_trial_function.md#variable-dofpernode), 1 > | **[dofs](Classes/classmodel_1_1_trial_function.md#function-dofs)**(const [NodeType](Classes/classmodel_1_1_trial_function.md#typedef-nodetype) & node) const |
| Eigen::Matrix< double, [dofPerNode](Classes/classmodel_1_1_trial_function.md#variable-dofpernode), 1 > | **[dofs](Classes/classmodel_1_1_trial_function.md#function-dofs)**(const size_t & gID) const |
| Eigen::Matrix< double, [dofPerElement](Classes/classmodel_1_1_trial_function.md#variable-dofperelement), 1 > | **[dofs](Classes/classmodel_1_1_trial_function.md#function-dofs)**(const [ElementType](Classes/classmodel_1_1_trial_function.md#typedef-elementtype) & ele) const |
| [ShapeFunctionMatrixType](Classes/classmodel_1_1_trial_function.md#typedef-shapefunctionmatrixtype) | **[sfm](Classes/classmodel_1_1_trial_function.md#function-sfm)**(const [ElementType](Classes/classmodel_1_1_trial_function.md#typedef-elementtype) & ele, const [BaryType](Classes/classmodel_1_1_trial_function.md#typedef-barytype) & bary) |
| [ShapeFunctionGradMatrixType](Classes/classmodel_1_1_trial_function.md#typedef-shapefunctiongradmatrixtype) | **[sfmGrad](Classes/classmodel_1_1_trial_function.md#function-sfmgrad)**(const [ElementType](Classes/classmodel_1_1_trial_function.md#typedef-elementtype) & ele, const [BaryType](Classes/classmodel_1_1_trial_function.md#typedef-barytype) & bary) |
| [ShapeFunctionDefMatrixType](Classes/classmodel_1_1_trial_function.md#typedef-shapefunctiondefmatrixtype) | **[sfmDef](Classes/classmodel_1_1_trial_function.md#function-sfmdef)**(const [ElementType](Classes/classmodel_1_1_trial_function.md#typedef-elementtype) & ele, const [BaryType](Classes/classmodel_1_1_trial_function.md#typedef-barytype) & bary) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[rows](Classes/classmodel_1_1_trial_function.md#variable-rows)**  |
| constexpr static int | **[cols](Classes/classmodel_1_1_trial_function.md#variable-cols)**  |
| constexpr static int | **[dim](Classes/classmodel_1_1_trial_function.md#variable-dim)**  |
| constexpr static int | **[nodesPerElement](Classes/classmodel_1_1_trial_function.md#variable-nodesperelement)**  |
| constexpr static int | **[dofPerNode](Classes/classmodel_1_1_trial_function.md#variable-dofpernode)**  |
| constexpr static int | **[dofPerElement](Classes/classmodel_1_1_trial_function.md#variable-dofperelement)**  |

## Additional inherited members

**Public Functions inherited from [model::TrialExpressionBase< TrialFunction< _name, _nComponents, _FiniteElementType > >](Classes/structmodel_1_1_trial_expression_base.md)**

|                | Name           |
| -------------- | -------------- |
| | **[TrialExpressionBase](Classes/structmodel_1_1_trial_expression_base.md#function-trialexpressionbase)**() =default |
| | **[TrialExpressionBase](Classes/structmodel_1_1_trial_expression_base.md#function-trialexpressionbase)**(const [TrialExpressionBase](Classes/structmodel_1_1_trial_expression_base.md)< Derived > & other) =delete |
| | **[TrialExpressionBase](Classes/structmodel_1_1_trial_expression_base.md#function-trialexpressionbase)**([TrialExpressionBase](Classes/structmodel_1_1_trial_expression_base.md)< Derived > && other) =default |
| Derived & | **[derived](Classes/structmodel_1_1_trial_expression_base.md#function-derived)**() |
| Derived * | **[p_derived](Classes/structmodel_1_1_trial_expression_base.md#function-p-derived)**() |
| const Derived & | **[derived](Classes/structmodel_1_1_trial_expression_base.md#function-derived)**() const |
| const Derived * | **[p_derived](Classes/structmodel_1_1_trial_expression_base.md#function-p-derived)**() const |
| | **[operator const Derived &](Classes/structmodel_1_1_trial_expression_base.md#function-operator-const-derived-&)**() const |
| [TrialDomainView](Classes/structmodel_1_1_trial_domain_view.md)< Derived, 0 > | **[onDomain](Classes/structmodel_1_1_trial_expression_base.md#function-ondomain)**() const |
| [TrialDomainView](Classes/structmodel_1_1_trial_domain_view.md)< Derived, 1 > | **[onBoundary](Classes/structmodel_1_1_trial_expression_base.md#function-onboundary)**() const |

**Public Functions inherited from [model::InstanceCount< TrialFunction< _name, _nComponents, _FiniteElementType > >](Classes/classmodel_1_1_instance_count.md)**

|                | Name           |
| -------------- | -------------- |
| | **[InstanceCount](Classes/classmodel_1_1_instance_count.md#function-instancecount)**() |
| | **[InstanceCount](Classes/classmodel_1_1_instance_count.md#function-instancecount)**(const [InstanceCount](Classes/classmodel_1_1_instance_count.md) & ) |
| | **[~InstanceCount](Classes/classmodel_1_1_instance_count.md#function-~instancecount)**() |
| size_t & | **[counter](Classes/classmodel_1_1_instance_count.md#function-counter)**() |


## Detailed Description

```cpp
template <char _name,
int _nComponents,
typename _FiniteElementType >
class model::TrialFunction;
```

## Public Types Documentation

### typedef Scalar

```cpp
typedef double model::TrialFunction< _name, _nComponents, _FiniteElementType >::Scalar;
```


### typedef FiniteElementType

```cpp
typedef _FiniteElementType model::TrialFunction< _name, _nComponents, _FiniteElementType >::FiniteElementType;
```


### typedef ElementType

```cpp
typedef FiniteElementType::ElementType model::TrialFunction< _name, _nComponents, _FiniteElementType >::ElementType;
```


### typedef NodeType

```cpp
typedef FiniteElementType::NodeType model::TrialFunction< _name, _nComponents, _FiniteElementType >::NodeType;
```


### typedef TrialFunctionType

```cpp
typedef TrialFunction<_name,_nComponents,FiniteElementType> model::TrialFunction< _name, _nComponents, _FiniteElementType >::TrialFunctionType;
```


### typedef DirichletConditionContainerType

```cpp
typedef std::map<size_t,double> model::TrialFunction< _name, _nComponents, _FiniteElementType >::DirichletConditionContainerType;
```


### typedef DirichletNodeMapType

```cpp
typedef std::map<size_t,std::array<bool,dofPerNode> > model::TrialFunction< _name, _nComponents, _FiniteElementType >::DirichletNodeMapType;
```


### typedef BaryType

```cpp
typedef TypeTraits<TrialFunctionType>::BaryType model::TrialFunction< _name, _nComponents, _FiniteElementType >::BaryType;
```


### typedef ShapeFunctionMatrixType

```cpp
typedef TypeTraits<TrialFunctionType>::ShapeFunctionMatrixType model::TrialFunction< _name, _nComponents, _FiniteElementType >::ShapeFunctionMatrixType;
```


### typedef ShapeFunctionGradMatrixType

```cpp
typedef TypeTraits<TrialFunctionType>::ShapeFunctionGradMatrixType model::TrialFunction< _name, _nComponents, _FiniteElementType >::ShapeFunctionGradMatrixType;
```


### typedef ShapeFunctionDefMatrixType

```cpp
typedef TypeTraits<TrialFunctionType>::ShapeFunctionDefMatrixType model::TrialFunction< _name, _nComponents, _FiniteElementType >::ShapeFunctionDefMatrixType;
```


## Public Functions Documentation

### function TrialFunction

```cpp
inline TrialFunction(
    FiniteElementType & fe
)
```

[A](Classes/class_a.md) const reference of the [FiniteElement](Classes/classmodel_1_1_finite_element.md) over which *this is constructed. 

### function TrialFunction

```cpp
TrialFunction(
    const TrialFunctionType & other
) =delete
```


### function TrialFunction

```cpp
TrialFunction(
    TrialFunctionType && other
) =default
```


### function fe

```cpp
inline FiniteElementType & fe() const
```


### function operator=

```cpp
inline TrialFunctionType & operator=(
    const double & c
)
```


### function setConstant

```cpp
inline TrialFunctionType & setConstant(
    const Eigen::Matrix< double, _nComponents, 1 > & c
)
```


### function operator=

```cpp
inline TrialFunctionType & operator=(
    const Eigen::VectorXd & temp
)
```


### function operator+=

```cpp
inline TrialFunctionType & operator+=(
    const Eigen::VectorXd & temp
)
```


### function operator-=

```cpp
inline TrialFunctionType & operator-=(
    const Eigen::VectorXd & temp
)
```


### function gSize

```cpp
inline size_t gSize() const
```


the total number of dof of this [TrialFunction](Classes/classmodel_1_1_trial_function.md)


### function elementSize

```cpp
inline size_t elementSize() const
```


the number of elements in the [FiniteElement](Classes/classmodel_1_1_finite_element.md)


### function nodeSize

```cpp
inline size_t nodeSize() const
```


### function node

```cpp
inline const NodeType & node(
    const size_t & n
) const
```


### function addDirichletCondition

```cpp
template <typename Condition >
inline void addDirichletCondition(
    const size_t & nodeListID,
    const Condition & cond,
    const std::array< bool, dofPerNode > & constrainDof
)
```


nodeListIDID of the [FiniteElement](Classes/classmodel_1_1_finite_element.md) nodeList to which this [DirichletCondition](Classes/structmodel_1_1_dirichlet_condition.md) applies 

condthe condition object 

constrainDofarray of booleans indicating which dofs are to be constrained


### function clearDirichletConditions

```cpp
inline void clearDirichletConditions()
```


### function dirichletConditions

```cpp
inline DirichletConditionContainerType & dirichletConditions() const
```


### function dirichletNodeMap

```cpp
inline DirichletNodeMapType & dirichletNodeMap() const
```


[A](Classes/class_a.md) map of the nodes having a [DirichletCondition](Classes/structmodel_1_1_dirichlet_condition.md). The key is the global ID of the node (gID), and the value is an array of bool indicating which component is constrained.


### function dofVector

```cpp
inline const Eigen::Matrix< double, Eigen::Dynamic, 1 > & dofVector() const
```


[A](Classes/class_a.md) column vector of the DOFs of *this.


### function dofs

```cpp
inline Eigen::Matrix< double, dofPerNode, 1 > dofs(
    const NodeType & node
) const
```


nodethe FEM node 

[A](Classes/class_a.md) vector of the degrees of freedom of the node


### function dofs

```cpp
inline Eigen::Matrix< double, dofPerNode, 1 > dofs(
    const size_t & gID
) const
```


nodethe FEM node 

[A](Classes/class_a.md) vector of the degrees of freedom of the node


### function dofs

```cpp
inline Eigen::Matrix< double, dofPerElement, 1 > dofs(
    const ElementType & ele
) const
```


elethe element 

[A](Classes/class_a.md) vector of the degrees of freedom of *this on ele


### function sfm

```cpp
static inline ShapeFunctionMatrixType sfm(
    const ElementType & ele,
    const BaryType & bary
)
```


elea finite element 

barythe vector of barycentric coordinates 

The matrix of shape functions for the element, evaluated at bary.


### function sfmGrad

```cpp
static inline ShapeFunctionGradMatrixType sfmGrad(
    const ElementType & ele,
    const BaryType & bary
)
```


elea finite element 

barythe vector of barycentric coordinates 

The matrix of shape functions derivatives for the element, evaluated at bary.


### function sfmDef

```cpp
static inline ShapeFunctionDefMatrixType sfmDef(
    const ElementType & ele,
    const BaryType & bary
)
```


elea finite element 

barythe vector of barycentric coordinates 

The matrix of symmetric shape functions derivatives for the element, evaluated at bary.


## Public Attributes Documentation

### variable rows

```cpp
static constexpr static int rows =_nComponents;
```


### variable cols

```cpp
static constexpr static int cols =1;
```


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

Updated on 2026-07-21 at 19:11:21 +0000