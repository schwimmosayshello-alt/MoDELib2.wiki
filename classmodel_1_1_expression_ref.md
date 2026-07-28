---
title: model::ExpressionRef

---

# model::ExpressionRef



 [More...](#detailed-description)


`#include <ExpressionRef.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[ExpressionRef](Classes/classmodel_1_1_expression_ref.md#function-expressionref)**(const T & t) |
| | **[ExpressionRef](Classes/classmodel_1_1_expression_ref.md#function-expressionref)**(T && t) |
| const T & | **[operator()](Classes/classmodel_1_1_expression_ref.md#function-operator())**() const |

## Detailed Description

```cpp
template <typename T >
class model::ExpressionRef;
```

## Public Functions Documentation

### function ExpressionRef

```cpp
inline ExpressionRef(
    const T & t
)
```


### function ExpressionRef

```cpp
inline ExpressionRef(
    T && t
)
```


### function operator()

```cpp
inline const T & operator()() const
```


-------------------------------

Updated on 2026-07-28 at 15:02:37 +0000