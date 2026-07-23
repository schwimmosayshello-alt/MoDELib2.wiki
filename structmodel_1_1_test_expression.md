---
title: model::TestExpression

---

# model::TestExpression



 [More...](#detailed-description)


`#include <TestExpression.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [TestExpression](Classes/structmodel_1_1_test_expression.md)< TrialExpressionType > | **[TestExpressionType](Classes/structmodel_1_1_test_expression.md#typedef-testexpressiontype)**  |
| typedef TrialExpressionType::ShapeFunctionMatrixType | **[ShapeFunctionMatrixType](Classes/structmodel_1_1_test_expression.md#typedef-shapefunctionmatrixtype)**  |
| typedef TrialExpressionType::BaryType | **[BaryType](Classes/structmodel_1_1_test_expression.md#typedef-barytype)**  |
| typedef TrialExpressionType::ElementType | **[ElementType](Classes/structmodel_1_1_test_expression.md#typedef-elementtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[TestExpression](Classes/structmodel_1_1_test_expression.md#function-testexpression)**(const TrialExpressionType & trialExp_in) |
| | **[TestExpression](Classes/structmodel_1_1_test_expression.md#function-testexpression)**(TrialExpressionType && trialExp_in) |
| [ShapeFunctionMatrixType](Classes/structmodel_1_1_test_expression.md#typedef-shapefunctionmatrixtype) | **[sfm](Classes/structmodel_1_1_test_expression.md#function-sfm)**(const [ElementType](Classes/structmodel_1_1_test_expression.md#typedef-elementtype) & ele, const [BaryType](Classes/structmodel_1_1_test_expression.md#typedef-barytype) & bary) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [ExpressionRef](Classes/classmodel_1_1_expression_ref.md)< TrialExpressionType > | **[trialExp](Classes/structmodel_1_1_test_expression.md#variable-trialexp)**  |

## Detailed Description

```cpp
template <typename TrialExpressionType >
struct model::TestExpression;
```

## Public Types Documentation

### typedef TestExpressionType

```cpp
typedef TestExpression<TrialExpressionType> model::TestExpression< TrialExpressionType >::TestExpressionType;
```


### typedef ShapeFunctionMatrixType

```cpp
typedef TrialExpressionType::ShapeFunctionMatrixType model::TestExpression< TrialExpressionType >::ShapeFunctionMatrixType;
```


### typedef BaryType

```cpp
typedef TrialExpressionType::BaryType model::TestExpression< TrialExpressionType >::BaryType;
```


### typedef ElementType

```cpp
typedef TrialExpressionType::ElementType model::TestExpression< TrialExpressionType >::ElementType;
```


## Public Functions Documentation

### function TestExpression

```cpp
inline TestExpression(
    const TrialExpressionType & trialExp_in
)
```


### function TestExpression

```cpp
inline TestExpression(
    TrialExpressionType && trialExp_in
)
```


### function sfm

```cpp
inline ShapeFunctionMatrixType sfm(
    const ElementType & ele,
    const BaryType & bary
) const
```


elea finite element 

barythe vector of barycentric coordinates 

The matrix of shape functions for the element, evaluated at bary.


## Public Attributes Documentation

### variable trialExp

```cpp
ExpressionRef< TrialExpressionType > trialExp;
```


-------------------------------

Updated on 2026-07-23 at 17:34:06 +0000