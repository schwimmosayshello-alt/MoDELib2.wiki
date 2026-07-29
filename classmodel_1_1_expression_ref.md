---

![Diagram](images/classmodel_1_1_expression_ref__coll__graph.jpg)
title: model::ExpressionRef

---

# model::ExpressionRef



 [More...](#detailed-description)


`#include <ExpressionRef.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[ExpressionRef](classmodel_1_1_expression_ref#function-expressionref)**(const T & t) |
| | **[ExpressionRef](classmodel_1_1_expression_ref#function-expressionref)**(T && t) |
| const T & | **[operator()](classmodel_1_1_expression_ref#function-operator())**() const |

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

Updated on 2026-07-29 at 15:53:54 +0000
