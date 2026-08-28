---

![Diagram](images/classmodel_1_1_linear_weak_list__inherit__graph.jpg)
title: model::LinearWeakList

---

# model::LinearWeakList



 [More...](#detailed-description)


`#include <LinearWeakList.h>`

Inherits from [model::LinearWeakExpression< LinearWeakList< TestType, _IntegrationListType > >](structmodel_1_1_linear_weak_expression)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef TestType::TrialFunctionType | **[TrialFunctionType](classmodel_1_1_linear_weak_list#typedef-trialfunctiontype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[LinearWeakList](classmodel_1_1_linear_weak_list#function-linearweaklist)**(const [TestExpression](structmodel_1_1_test_expression)< TestType > & _testExp, const _IntegrationListType & _list) |
| | **[LinearWeakList](classmodel_1_1_linear_weak_list#function-linearweaklist)**([TestExpression](structmodel_1_1_test_expression)< TestType > && _testExp, const _IntegrationListType & _list) |
| Eigen::Matrix< double, Eigen::Dynamic, 1 > | **[globalVector](classmodel_1_1_linear_weak_list#function-globalvector)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[dim](classmodel_1_1_linear_weak_list#variable-dim)**  |
| [ExpressionRef](classmodel_1_1_expression_ref)< [TestExpression](structmodel_1_1_test_expression)< TestType > > | **[testExp](classmodel_1_1_linear_weak_list#variable-testexp)**  |
| const _IntegrationListType & | **[list](classmodel_1_1_linear_weak_list#variable-list)**  |

## Additional inherited members

**Public Functions inherited from [model::LinearWeakExpression< LinearWeakList< TestType, _IntegrationListType > >](structmodel_1_1_linear_weak_expression)**

|                | Name           |
| -------------- | -------------- |
| Derived & | **[derived](structmodel_1_1_linear_weak_expression#function-derived)**() |
| Derived * | **[p_derived](structmodel_1_1_linear_weak_expression#function-p-derived)**() |
| const Derived & | **[derived](structmodel_1_1_linear_weak_expression#function-derived)**() const |
| const Derived * | **[p_derived](structmodel_1_1_linear_weak_expression#function-p-derived)**() const |
| | **[operator const Derived &](structmodel_1_1_linear_weak_expression#function-operator-const-derived-&)**() const |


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

Updated on 2026-08-28 at 17:54:00 +0000
