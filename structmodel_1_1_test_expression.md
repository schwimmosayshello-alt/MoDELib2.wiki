---

![Diagram](images/structmodel_1_1_test_expression__coll__graph.jpg)
title: model::TestExpression

---

# model::TestExpression



 [More...](#detailed-description)


`#include <TestExpression.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [TestExpression](structmodel_1_1_test_expression)< TrialExpressionType > | **[TestExpressionType](structmodel_1_1_test_expression#typedef-testexpressiontype)**  |
| typedef TrialExpressionType::ShapeFunctionMatrixType | **[ShapeFunctionMatrixType](structmodel_1_1_test_expression#typedef-shapefunctionmatrixtype)**  |
| typedef TrialExpressionType::BaryType | **[BaryType](structmodel_1_1_test_expression#typedef-barytype)**  |
| typedef TrialExpressionType::ElementType | **[ElementType](structmodel_1_1_test_expression#typedef-elementtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[TestExpression](structmodel_1_1_test_expression#function-testexpression)**(const TrialExpressionType & trialExp_in) |
| | **[TestExpression](structmodel_1_1_test_expression#function-testexpression)**(TrialExpressionType && trialExp_in) |
| [ShapeFunctionMatrixType](structmodel_1_1_test_expression#typedef-shapefunctionmatrixtype) | **[sfm](structmodel_1_1_test_expression#function-sfm)**(const [ElementType](structmodel_1_1_test_expression#typedef-elementtype) & ele, const [BaryType](structmodel_1_1_test_expression#typedef-barytype) & bary) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [ExpressionRef](classmodel_1_1_expression_ref)< TrialExpressionType > | **[trialExp](structmodel_1_1_test_expression#variable-trialexp)**  |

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

Updated on 2026-08-12 at 16:21:11 +0000
