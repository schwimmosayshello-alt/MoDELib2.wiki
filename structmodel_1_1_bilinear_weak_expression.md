---
title: model::BilinearWeakExpression

---

# model::BilinearWeakExpression



 [More...](#detailed-description)


`#include <BilinearWeakExpression.h>`

Inherited by [model::BilinearWeakForm< MobileIncrementBilinearFormType, VolumeIntegrationDomainType >](Classes/structmodel_1_1_bilinear_weak_form.md), [model::BilinearWeakForm< BilinearFormType, IntegrationDomainType >](Classes/structmodel_1_1_bilinear_weak_form.md), [model::BilinearWeakForm< MobileBilinearFormType, VolumeIntegrationDomainType >](Classes/structmodel_1_1_bilinear_weak_form.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| Derived & | **[derived](Classes/structmodel_1_1_bilinear_weak_expression.md#function-derived)**() |
| Derived * | **[p_derived](Classes/structmodel_1_1_bilinear_weak_expression.md#function-p-derived)**() |
| const Derived & | **[derived](Classes/structmodel_1_1_bilinear_weak_expression.md#function-derived)**() const |
| const Derived * | **[p_derived](Classes/structmodel_1_1_bilinear_weak_expression.md#function-p-derived)**() const |
| | **[operator const Derived &](Classes/structmodel_1_1_bilinear_weak_expression.md#function-operator-const-derived-&)**() const |

## Detailed Description

```cpp
template <typename Derived >
struct model::BilinearWeakExpression;
```

## Public Functions Documentation

### function derived

```cpp
inline Derived & derived()
```


[A](Classes/class_a.md) reference to the Derived object


### function p_derived

```cpp
inline Derived * p_derived()
```


[A](Classes/class_a.md) pointer to the Derived object


### function derived

```cpp
inline const Derived & derived() const
```


[A](Classes/class_a.md) const reference to the Derived object


### function p_derived

```cpp
inline const Derived * p_derived() const
```


[A](Classes/class_a.md) pointer to the const Derived object


### function operator const Derived &

```cpp
inline operator const Derived &() const
```


the const Derived object (cast operator)


-------------------------------

Updated on 2026-07-19 at 19:11:57 +0000