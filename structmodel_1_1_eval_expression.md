---

![Diagram](images/structmodel_1_1_eval_expression__inherit__graph.jpg)
title: model::EvalExpression

---

# model::EvalExpression



 [More...](#detailed-description)


`#include <EvalExpression.h>`

Inherits from [model::EvalFunction< EvalExpression< TrialExpressionType > >](structmodel_1_1_eval_function)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef TrialExpressionType::TrialFunctionType | **[TrialFunctionType](structmodel_1_1_eval_expression#typedef-trialfunctiontype)**  |
| typedef Eigen::Matrix< double, [rows](structmodel_1_1_eval_expression#variable-rows), 1 > | **[EvalMatrixType](structmodel_1_1_eval_expression#typedef-evalmatrixtype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< [TrialFunctionType](structmodel_1_1_eval_expression#typedef-trialfunctiontype) >::[ElementType](structmodel_1_1_eval_expression#typedef-elementtype) | **[ElementType](structmodel_1_1_eval_expression#typedef-elementtype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< [TrialFunctionType](structmodel_1_1_eval_expression#typedef-trialfunctiontype) >::[BaryType](structmodel_1_1_eval_expression#typedef-barytype) | **[BaryType](structmodel_1_1_eval_expression#typedef-barytype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< [TrialFunctionType](structmodel_1_1_eval_expression#typedef-trialfunctiontype) >::[NodeType](structmodel_1_1_eval_expression#typedef-nodetype) | **[NodeType](structmodel_1_1_eval_expression#typedef-nodetype)**  |
| typedef [TrialBase](classmodel_1_1_trial_base)< [TrialFunctionType](structmodel_1_1_eval_expression#typedef-trialfunctiontype) > | **[TrialBaseType](structmodel_1_1_eval_expression#typedef-trialbasetype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[EvalExpression](structmodel_1_1_eval_expression#function-evalexpression)**(const TrialExpressionType & te) |
| | **[EvalExpression](structmodel_1_1_eval_expression#function-evalexpression)**(TrialExpressionType && te) |
| [EvalMatrixType](structmodel_1_1_eval_expression#typedef-evalmatrixtype) | **[operator()](structmodel_1_1_eval_expression#function-operator())**(const [ElementType](structmodel_1_1_eval_expression#typedef-elementtype) & ele, const [BaryType](structmodel_1_1_eval_expression#typedef-barytype) & bary) const |
| [EvalMatrixType](structmodel_1_1_eval_expression#typedef-evalmatrixtype) | **[operator()](structmodel_1_1_eval_expression#function-operator())**(const Eigen::Matrix< double, [dim](structmodel_1_1_eval_expression#variable-dim), 1 > & P, const [Simplex](classmodel_1_1_simplex)< [dim](structmodel_1_1_eval_expression#variable-dim), [dim](structmodel_1_1_eval_expression#variable-dim) > *const guess) const |
| [EvalMatrixType](structmodel_1_1_eval_expression#typedef-evalmatrixtype) | **[operator()](structmodel_1_1_eval_expression#function-operator())**(const Eigen::Matrix< double, [dim](structmodel_1_1_eval_expression#variable-dim), 1 > & P) const |
| [EvalMatrixType](structmodel_1_1_eval_expression#typedef-evalmatrixtype) | **[operator()](structmodel_1_1_eval_expression#function-operator())**(const [NodeType](structmodel_1_1_eval_expression#typedef-nodetype) & node) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[rows](structmodel_1_1_eval_expression#variable-rows)**  |
| constexpr static int | **[cols](structmodel_1_1_eval_expression#variable-cols)**  |
| constexpr static int | **[dim](structmodel_1_1_eval_expression#variable-dim)**  |
| [ExpressionRef](classmodel_1_1_expression_ref)< TrialExpressionType > | **[trialExp](structmodel_1_1_eval_expression#variable-trialexp)**  |

## Additional inherited members

**Public Functions inherited from [model::EvalFunction< EvalExpression< TrialExpressionType > >](structmodel_1_1_eval_function)**

|                | Name           |
| -------------- | -------------- |
| Derived & | **[derived](structmodel_1_1_eval_function#function-derived)**() |
| Derived * | **[p_derived](structmodel_1_1_eval_function#function-p-derived)**() |
| const Derived & | **[derived](structmodel_1_1_eval_function#function-derived)**() const |
| const Derived * | **[p_derived](structmodel_1_1_eval_function#function-p-derived)**() const |
| | **[operator const Derived &](structmodel_1_1_eval_function#function-operator-const-derived-&)**() const |


## Detailed Description

```cpp
template <typename TrialExpressionType >
struct model::EvalExpression;
```

## Public Types Documentation

### typedef TrialFunctionType

```cpp
typedef TrialExpressionType::TrialFunctionType model::EvalExpression< TrialExpressionType >::TrialFunctionType;
```


### typedef EvalMatrixType

```cpp
typedef Eigen::Matrix<double,rows,1> model::EvalExpression< TrialExpressionType >::EvalMatrixType;
```


### typedef ElementType

```cpp
typedef TypeTraits<TrialFunctionType>::ElementType model::EvalExpression< TrialExpressionType >::ElementType;
```


### typedef BaryType

```cpp
typedef TypeTraits<TrialFunctionType>::BaryType model::EvalExpression< TrialExpressionType >::BaryType;
```


### typedef NodeType

```cpp
typedef TypeTraits<TrialFunctionType>::NodeType model::EvalExpression< TrialExpressionType >::NodeType;
```


### typedef TrialBaseType

```cpp
typedef TrialBase<TrialFunctionType> model::EvalExpression< TrialExpressionType >::TrialBaseType;
```


## Public Functions Documentation

### function EvalExpression

```cpp
inline EvalExpression(
    const TrialExpressionType & te
)
```


### function EvalExpression

```cpp
inline EvalExpression(
    TrialExpressionType && te
)
```


### function operator()

```cpp
inline EvalMatrixType operator()(
    const ElementType & ele,
    const BaryType & bary
) const
```


elethe element 

barythe vector of barycentric coordinates 

the value of trialExp in the element ele at baricentric coordinate bary.


### function operator()

```cpp
inline EvalMatrixType operator()(
    const Eigen::Matrix< double, dim, 1 > & P,
    const Simplex< dim, dim > *const guess
) const
```


Pthe position vector 

guessthe [Simplex](classmodel_1_1_simplex) where the search starts 

the value of trialExp expression at position P. If P is ouside the mesh, a zero matrix is returned.


### function operator()

```cpp
inline EvalMatrixType operator()(
    const Eigen::Matrix< double, dim, 1 > & P
) const
```


Pthe position vector 

the value of trialExp expression at position P. The search P starts by default in the first simplex of the mesh. If P is ouside the mesh, a zero matrix is returned.


### function operator()

```cpp
inline EvalMatrixType operator()(
    const NodeType & node
) const
```


nodethe node 

the average value of trialExp at the node


## Public Attributes Documentation

### variable rows

```cpp
static constexpr static int rows =TrialExpressionType::rows;
```


### variable cols

```cpp
static constexpr static int cols =TrialExpressionType::cols;
```


### variable dim

```cpp
static constexpr static int dim =TypeTraits<TrialFunctionType>::dim;
```


### variable trialExp

```cpp
ExpressionRef< TrialExpressionType > trialExp;
```


-------------------------------

Updated on 2026-08-04 at 19:38:12 +0000
