---
title: model::LinearWeakList

---

# model::LinearWeakList



 [More...](#detailed-description)


`#include <LinearWeakList.h>`

Inherits from [model::LinearWeakExpression< LinearWeakList< TestType, _IntegrationListType > >](Classes/structmodel_1_1_linear_weak_expression.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef TestType::TrialFunctionType | **[TrialFunctionType](Classes/classmodel_1_1_linear_weak_list.md#typedef-trialfunctiontype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[LinearWeakList](Classes/classmodel_1_1_linear_weak_list.md#function-linearweaklist)**(const [TestExpression](Classes/structmodel_1_1_test_expression.md)< TestType > & _testExp, const _IntegrationListType & _list) |
| | **[LinearWeakList](Classes/classmodel_1_1_linear_weak_list.md#function-linearweaklist)**([TestExpression](Classes/structmodel_1_1_test_expression.md)< TestType > && _testExp, const _IntegrationListType & _list) |
| Eigen::Matrix< double, Eigen::Dynamic, 1 > | **[globalVector](Classes/classmodel_1_1_linear_weak_list.md#function-globalvector)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[dim](Classes/classmodel_1_1_linear_weak_list.md#variable-dim)**  |
| [ExpressionRef](Classes/classmodel_1_1_expression_ref.md)< [TestExpression](Classes/structmodel_1_1_test_expression.md)< TestType > > | **[testExp](Classes/classmodel_1_1_linear_weak_list.md#variable-testexp)**  |
| const _IntegrationListType & | **[list](Classes/classmodel_1_1_linear_weak_list.md#variable-list)**  |

## Additional inherited members

**Public Functions inherited from [model::LinearWeakExpression< LinearWeakList< TestType, _IntegrationListType > >](Classes/structmodel_1_1_linear_weak_expression.md)**

|                | Name           |
| -------------- | -------------- |
| Derived & | **[derived](Classes/structmodel_1_1_linear_weak_expression.md#function-derived)**() |
| Derived * | **[p_derived](Classes/structmodel_1_1_linear_weak_expression.md#function-p-derived)**() |
| const Derived & | **[derived](Classes/structmodel_1_1_linear_weak_expression.md#function-derived)**() const |
| const Derived * | **[p_derived](Classes/structmodel_1_1_linear_weak_expression.md#function-p-derived)**() const |
| | **[operator const Derived &](Classes/structmodel_1_1_linear_weak_expression.md#function-operator-const-derived-&)**() const |


## Detailed Description

```cpp
template <typename TestType ,
typename _IntegrationListType >
class model::LinearWeakList;
```

## Public Types Documentation

### typedef TrialFunctionType

```cpp
typedef TestType::TrialFunctionType model::LinearWeakList< TestType, _IntegrationListType >::TrialFunctionType;
```


## Public Functions Documentation

### function LinearWeakList

```cpp
inline LinearWeakList(
    const TestExpression< TestType > & _testExp,
    const _IntegrationListType & _list
)
```


### function LinearWeakList

```cpp
inline LinearWeakList(
    TestExpression< TestType > && _testExp,
    const _IntegrationListType & _list
)
```


### function globalVector

```cpp
inline Eigen::Matrix< double, Eigen::Dynamic, 1 > globalVector() const
```


## Public Attributes Documentation

### variable dim

```cpp
static constexpr static int dim =TrialFunctionType::dim;
```


### variable testExp

```cpp
ExpressionRef< TestExpression< TestType > > testExp;
```


### variable list

```cpp
const _IntegrationListType & list;
```


-------------------------------

Updated on 2026-07-27 at 18:56:10 +0000