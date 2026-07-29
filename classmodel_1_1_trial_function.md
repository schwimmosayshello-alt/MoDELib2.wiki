---

![Diagram](images/classmodel_1_1_trial_function__inherit__graph.jpg)
title: model::TrialFunction

---

# model::TrialFunction



 [More...](#detailed-description)


`#include <TrialFunction.h>`

Inherits from [model::TrialExpressionBase< TrialFunction< _name, _nComponents, _FiniteElementType > >](structmodel_1_1_trial_expression_base), [model::InstanceCount< TrialFunction< _name, _nComponents, _FiniteElementType > >](classmodel_1_1_instance_count)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef double | **[Scalar](classmodel_1_1_trial_function#typedef-scalar)**  |
| typedef _FiniteElementType | **[FiniteElementType](classmodel_1_1_trial_function#typedef-finiteelementtype)**  |
| typedef FiniteElementType::ElementType | **[ElementType](classmodel_1_1_trial_function#typedef-elementtype)**  |
| typedef FiniteElementType::NodeType | **[NodeType](classmodel_1_1_trial_function#typedef-nodetype)**  |
| typedef [TrialFunction](classmodel_1_1_trial_function)< _name, _nComponents, [FiniteElementType](classmodel_1_1_trial_function#typedef-finiteelementtype) > | **[TrialFunctionType](classmodel_1_1_trial_function#typedef-trialfunctiontype)**  |
| typedef std::map< size_t, double > | **[DirichletConditionContainerType](classmodel_1_1_trial_function#typedef-dirichletconditioncontainertype)**  |
| typedef std::map< size_t, std::array< bool, [dofPerNode](classmodel_1_1_trial_function#variable-dofpernode) > > | **[DirichletNodeMapType](classmodel_1_1_trial_function#typedef-dirichletnodemaptype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< [TrialFunctionType](classmodel_1_1_trial_function#typedef-trialfunctiontype) >::[BaryType](classmodel_1_1_trial_function#typedef-barytype) | **[BaryType](classmodel_1_1_trial_function#typedef-barytype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< [TrialFunctionType](classmodel_1_1_trial_function#typedef-trialfunctiontype) >::[ShapeFunctionMatrixType](classmodel_1_1_trial_function#typedef-shapefunctionmatrixtype) | **[ShapeFunctionMatrixType](classmodel_1_1_trial_function#typedef-shapefunctionmatrixtype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< [TrialFunctionType](classmodel_1_1_trial_function#typedef-trialfunctiontype) >::[ShapeFunctionGradMatrixType](classmodel_1_1_trial_function#typedef-shapefunctiongradmatrixtype) | **[ShapeFunctionGradMatrixType](classmodel_1_1_trial_function#typedef-shapefunctiongradmatrixtype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< [TrialFunctionType](classmodel_1_1_trial_function#typedef-trialfunctiontype) >::[ShapeFunctionDefMatrixType](classmodel_1_1_trial_function#typedef-shapefunctiondefmatrixtype) | **[ShapeFunctionDefMatrixType](classmodel_1_1_trial_function#typedef-shapefunctiondefmatrixtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[TrialFunction](classmodel_1_1_trial_function#function-trialfunction)**([FiniteElementType](classmodel_1_1_trial_function#typedef-finiteelementtype) & fe)<br>[A](class_a) const reference of the [FiniteElement](classmodel_1_1_finite_element) over which *this is constructed.  |
| | **[TrialFunction](classmodel_1_1_trial_function#function-trialfunction)**(const [TrialFunctionType](classmodel_1_1_trial_function#typedef-trialfunctiontype) & other) =delete |
| | **[TrialFunction](classmodel_1_1_trial_function#function-trialfunction)**([TrialFunctionType](classmodel_1_1_trial_function#typedef-trialfunctiontype) && other) =default |
| [FiniteElementType](classmodel_1_1_trial_function#typedef-finiteelementtype) & | **[fe](classmodel_1_1_trial_function#function-fe)**() const |
| [TrialFunctionType](classmodel_1_1_trial_function#typedef-trialfunctiontype) & | **[operator=](classmodel_1_1_trial_function#function-operator=)**(const double & c) |
| [TrialFunctionType](classmodel_1_1_trial_function#typedef-trialfunctiontype) & | **[setConstant](classmodel_1_1_trial_function#function-setconstant)**(const Eigen::Matrix< double, _nComponents, 1 > & c) |
| [TrialFunctionType](classmodel_1_1_trial_function#typedef-trialfunctiontype) & | **[operator=](classmodel_1_1_trial_function#function-operator=)**(const Eigen::VectorXd & temp) |
| [TrialFunctionType](classmodel_1_1_trial_function#typedef-trialfunctiontype) & | **[operator+=](classmodel_1_1_trial_function#function-operator+=)**(const Eigen::VectorXd & temp) |
| [TrialFunctionType](classmodel_1_1_trial_function#typedef-trialfunctiontype) & | **[operator-=](classmodel_1_1_trial_function#function-operator-=)**(const Eigen::VectorXd & temp) |
| size_t | **[gSize](classmodel_1_1_trial_function#function-gsize)**() const |
| size_t | **[elementSize](classmodel_1_1_trial_function#function-elementsize)**() const |
| size_t | **[nodeSize](classmodel_1_1_trial_function#function-nodesize)**() const |
| const [NodeType](classmodel_1_1_trial_function#typedef-nodetype) & | **[node](classmodel_1_1_trial_function#function-node)**(const size_t & n) const |
| template <typename Condition \> <br>void | **[addDirichletCondition](classmodel_1_1_trial_function#function-adddirichletcondition)**(const size_t & nodeListID, const Condition & cond, const std::array< bool, [dofPerNode](classmodel_1_1_trial_function#variable-dofpernode) > & constrainDof) |
| void | **[clearDirichletConditions](classmodel_1_1_trial_function#function-cleardirichletconditions)**() |
| [DirichletConditionContainerType](classmodel_1_1_trial_function#typedef-dirichletconditioncontainertype) & | **[dirichletConditions](classmodel_1_1_trial_function#function-dirichletconditions)**() const |
| [DirichletNodeMapType](classmodel_1_1_trial_function#typedef-dirichletnodemaptype) & | **[dirichletNodeMap](classmodel_1_1_trial_function#function-dirichletnodemap)**() const |
| const Eigen::Matrix< double, Eigen::Dynamic, 1 > & | **[dofVector](classmodel_1_1_trial_function#function-dofvector)**() const |
| Eigen::Matrix< double, [dofPerNode](classmodel_1_1_trial_function#variable-dofpernode), 1 > | **[dofs](classmodel_1_1_trial_function#function-dofs)**(const [NodeType](classmodel_1_1_trial_function#typedef-nodetype) & node) const |
| Eigen::Matrix< double, [dofPerNode](classmodel_1_1_trial_function#variable-dofpernode), 1 > | **[dofs](classmodel_1_1_trial_function#function-dofs)**(const size_t & gID) const |
| Eigen::Matrix< double, [dofPerElement](classmodel_1_1_trial_function#variable-dofperelement), 1 > | **[dofs](classmodel_1_1_trial_function#function-dofs)**(const [ElementType](classmodel_1_1_trial_function#typedef-elementtype) & ele) const |
| [ShapeFunctionMatrixType](classmodel_1_1_trial_function#typedef-shapefunctionmatrixtype) | **[sfm](classmodel_1_1_trial_function#function-sfm)**(const [ElementType](classmodel_1_1_trial_function#typedef-elementtype) & ele, const [BaryType](classmodel_1_1_trial_function#typedef-barytype) & bary) |
| [ShapeFunctionGradMatrixType](classmodel_1_1_trial_function#typedef-shapefunctiongradmatrixtype) | **[sfmGrad](classmodel_1_1_trial_function#function-sfmgrad)**(const [ElementType](classmodel_1_1_trial_function#typedef-elementtype) & ele, const [BaryType](classmodel_1_1_trial_function#typedef-barytype) & bary) |
| [ShapeFunctionDefMatrixType](classmodel_1_1_trial_function#typedef-shapefunctiondefmatrixtype) | **[sfmDef](classmodel_1_1_trial_function#function-sfmdef)**(const [ElementType](classmodel_1_1_trial_function#typedef-elementtype) & ele, const [BaryType](classmodel_1_1_trial_function#typedef-barytype) & bary) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[rows](classmodel_1_1_trial_function#variable-rows)**  |
| constexpr static int | **[cols](classmodel_1_1_trial_function#variable-cols)**  |
| constexpr static int | **[dim](classmodel_1_1_trial_function#variable-dim)**  |
| constexpr static int | **[nodesPerElement](classmodel_1_1_trial_function#variable-nodesperelement)**  |
| constexpr static int | **[dofPerNode](classmodel_1_1_trial_function#variable-dofpernode)**  |
| constexpr static int | **[dofPerElement](classmodel_1_1_trial_function#variable-dofperelement)**  |

## Additional inherited members

**Public Functions inherited from [model::TrialExpressionBase< TrialFunction< _name, _nComponents, _FiniteElementType > >](structmodel_1_1_trial_expression_base)**

|                | Name           |
| -------------- | -------------- |
| | **[TrialExpressionBase](structmodel_1_1_trial_expression_base#function-trialexpressionbase)**() =default |
| | **[TrialExpressionBase](structmodel_1_1_trial_expression_base#function-trialexpressionbase)**(const [TrialExpressionBase](structmodel_1_1_trial_expression_base)< Derived > & other) =delete |
| | **[TrialExpressionBase](structmodel_1_1_trial_expression_base#function-trialexpressionbase)**([TrialExpressionBase](structmodel_1_1_trial_expression_base)< Derived > && other) =default |
| Derived & | **[derived](structmodel_1_1_trial_expression_base#function-derived)**() |
| Derived * | **[p_derived](structmodel_1_1_trial_expression_base#function-p-derived)**() |
| const Derived & | **[derived](structmodel_1_1_trial_expression_base#function-derived)**() const |
| const Derived * | **[p_derived](structmodel_1_1_trial_expression_base#function-p-derived)**() const |
| | **[operator const Derived &](structmodel_1_1_trial_expression_base#function-operator-const-derived-&)**() const |
| [TrialDomainView](structmodel_1_1_trial_domain_view)< Derived, 0 > | **[onDomain](structmodel_1_1_trial_expression_base#function-ondomain)**() const |
| [TrialDomainView](structmodel_1_1_trial_domain_view)< Derived, 1 > | **[onBoundary](structmodel_1_1_trial_expression_base#function-onboundary)**() const |

**Public Functions inherited from [model::InstanceCount< TrialFunction< _name, _nComponents, _FiniteElementType > >](classmodel_1_1_instance_count)**

|                | Name           |
| -------------- | -------------- |
| | **[InstanceCount](classmodel_1_1_instance_count#function-instancecount)**() |
| | **[InstanceCount](classmodel_1_1_instance_count#function-instancecount)**(const [InstanceCount](classmodel_1_1_instance_count) & ) |
| | **[~InstanceCount](classmodel_1_1_instance_count#function-~instancecount)**() |
| size_t & | **[counter](classmodel_1_1_instance_count#function-counter)**() |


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

[A](class_a) const reference of the [FiniteElement](classmodel_1_1_finite_element) over which *this is constructed. 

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


the total number of dof of this [TrialFunction](classmodel_1_1_trial_function)


### function elementSize

```cpp
inline size_t elementSize() const
```


the number of elements in the [FiniteElement](classmodel_1_1_finite_element)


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


nodeListIDID of the [FiniteElement](classmodel_1_1_finite_element) nodeList to which this [DirichletCondition](structmodel_1_1_dirichlet_condition) applies 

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


[A](class_a) map of the nodes having a [DirichletCondition](structmodel_1_1_dirichlet_condition). The key is the global ID of the node (gID), and the value is an array of bool indicating which component is constrained.


### function dofVector

```cpp
inline const Eigen::Matrix< double, Eigen::Dynamic, 1 > & dofVector() const
```


[A](class_a) column vector of the DOFs of *this.


### function dofs

```cpp
inline Eigen::Matrix< double, dofPerNode, 1 > dofs(
    const NodeType & node
) const
```


nodethe FEM node 

[A](class_a) vector of the degrees of freedom of the node


### function dofs

```cpp
inline Eigen::Matrix< double, dofPerNode, 1 > dofs(
    const size_t & gID
) const
```


nodethe FEM node 

[A](class_a) vector of the degrees of freedom of the node


### function dofs

```cpp
inline Eigen::Matrix< double, dofPerElement, 1 > dofs(
    const ElementType & ele
) const
```


elethe element 

[A](class_a) vector of the degrees of freedom of *this on ele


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

Updated on 2026-07-29 at 15:47:13 +0000
