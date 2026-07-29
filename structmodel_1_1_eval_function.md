---

![Diagram](images/structmodel_1_1_eval_function__coll__graph.jpg)
title: model::EvalFunction

---

# model::EvalFunction



 [More...](#detailed-description)


`#include <EvalFunction.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| Derived & | **[derived](structmodel_1_1_eval_function#function-derived)**() |
| Derived * | **[p_derived](structmodel_1_1_eval_function#function-p-derived)**() |
| const Derived & | **[derived](structmodel_1_1_eval_function#function-derived)**() const |
| const Derived * | **[p_derived](structmodel_1_1_eval_function#function-p-derived)**() const |
| | **[operator const Derived &](structmodel_1_1_eval_function#function-operator-const-derived-&)**() const |

## Detailed Description

```cpp
template <typename Derived >
struct model::EvalFunction;
```

## Public Functions Documentation

### function derived

```cpp
inline Derived & derived()
```


[A](class_a) reference to the Derived object


### function p_derived

```cpp
inline Derived * p_derived()
```


[A](class_a) pointer to the Derived object


### function derived

```cpp
inline const Derived & derived() const
```


[A](class_a) const reference to the Derived object


### function p_derived

```cpp
inline const Derived * p_derived() const
```


[A](class_a) pointer to the const Derived object


### function operator const Derived &

```cpp
inline operator const Derived &() const
```


the const Derived object (cast operator)


-------------------------------

Updated on 2026-07-29 at 15:47:13 +0000
