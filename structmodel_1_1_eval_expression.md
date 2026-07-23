---
title: model::EvalExpression

---

# model::EvalExpression



 [More...](#detailed-description)


`#include <EvalExpression.h>`

Inherits from [model::EvalFunction< EvalExpression< TrialExpressionType > >](Classes/structmodel_1_1_eval_function.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef TrialExpressionType::TrialFunctionType | **[TrialFunctionType](Classes/structmodel_1_1_eval_expression.md#typedef-trialfunctiontype)**  |
| typedef Eigen::Matrix< double, [rows](Classes/structmodel_1_1_eval_expression.md#variable-rows), 1 > | **[EvalMatrixType](Classes/structmodel_1_1_eval_expression.md#typedef-evalmatrixtype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< [TrialFunctionType](Classes/structmodel_1_1_eval_expression.md#typedef-trialfunctiontype) >::[ElementType](Classes/structmodel_1_1_eval_expression.md#typedef-elementtype) | **[ElementType](Classes/structmodel_1_1_eval_expression.md#typedef-elementtype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< [TrialFunctionType](Classes/structmodel_1_1_eval_expression.md#typedef-trialfunctiontype) >::[BaryType](Classes/structmodel_1_1_eval_expression.md#typedef-barytype) | **[BaryType](Classes/structmodel_1_1_eval_expression.md#typedef-barytype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< [TrialFunctionType](Classes/structmodel_1_1_eval_expression.md#typedef-trialfunctiontype) >::[NodeType](Classes/structmodel_1_1_eval_expression.md#typedef-nodetype) | **[NodeType](Classes/structmodel_1_1_eval_expression.md#typedef-nodetype)**  |
| typedef [TrialBase](Classes/classmodel_1_1_trial_base.md)< [TrialFunctionType](Classes/structmodel_1_1_eval_expression.md#typedef-trialfunctiontype) > | **[TrialBaseType](Classes/structmodel_1_1_eval_expression.md#typedef-trialbasetype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[EvalExpression](Classes/structmodel_1_1_eval_expression.md#function-evalexpression)**(const TrialExpressionType & te) |
| | **[EvalExpression](Classes/structmodel_1_1_eval_expression.md#function-evalexpression)**(TrialExpressionType && te) |
| [EvalMatrixType](Classes/structmodel_1_1_eval_expression.md#typedef-evalmatrixtype) | **[operator()](Classes/structmodel_1_1_eval_expression.md#function-operator())**(const [ElementType](Classes/structmodel_1_1_eval_expression.md#typedef-elementtype) & ele, const [BaryType](Classes/structmodel_1_1_eval_expression.md#typedef-barytype) & bary) const |
| [EvalMatrixType](Classes/structmodel_1_1_eval_expression.md#typedef-evalmatrixtype) | **[operator()](Classes/structmodel_1_1_eval_expression.md#function-operator())**(const Eigen::Matrix< double, [dim](Classes/structmodel_1_1_eval_expression.md#variable-dim), 1 > & P, const [Simplex](Classes/classmodel_1_1_simplex.md)< [dim](Classes/structmodel_1_1_eval_expression.md#variable-dim), [dim](Classes/structmodel_1_1_eval_expression.md#variable-dim) > *const guess) const |
| [EvalMatrixType](Classes/structmodel_1_1_eval_expression.md#typedef-evalmatrixtype) | **[operator()](Classes/structmodel_1_1_eval_expression.md#function-operator())**(const Eigen::Matrix< double, [dim](Classes/structmodel_1_1_eval_expression.md#variable-dim), 1 > & P) const |
| [EvalMatrixType](Classes/structmodel_1_1_eval_expression.md#typedef-evalmatrixtype) | **[operator()](Classes/structmodel_1_1_eval_expression.md#function-operator())**(const [NodeType](Classes/structmodel_1_1_eval_expression.md#typedef-nodetype) & node) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[rows](Classes/structmodel_1_1_eval_expression.md#variable-rows)**  |
| constexpr static int | **[cols](Classes/structmodel_1_1_eval_expression.md#variable-cols)**  |
| constexpr static int | **[dim](Classes/structmodel_1_1_eval_expression.md#variable-dim)**  |
| [ExpressionRef](Classes/classmodel_1_1_expression_ref.md)< TrialExpressionType > | **[trialExp](Classes/structmodel_1_1_eval_expression.md#variable-trialexp)**  |

## Additional inherited members

**Public Functions inherited from [model::EvalFunction< EvalExpression< TrialExpressionType > >](Classes/structmodel_1_1_eval_function.md)**

|                | Name           |
| -------------- | -------------- |
| Derived & | **[derived](Classes/structmodel_1_1_eval_function.md#function-derived)**() |
| Derived * | **[p_derived](Classes/structmodel_1_1_eval_function.md#function-p-derived)**() |
| const Derived & | **[derived](Classes/structmodel_1_1_eval_function.md#function-derived)**() const |
| const Derived * | **[p_derived](Classes/structmodel_1_1_eval_function.md#function-p-derived)**() const |
| | **[operator const Derived &](Classes/structmodel_1_1_eval_function.md#function-operator-const-derived-&)**() const |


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

guessthe [Simplex](Classes/classmodel_1_1_simplex.md) where the search starts 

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

Updated on 2026-07-23 at 17:38:50 +0000