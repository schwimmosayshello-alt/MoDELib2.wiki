---

![Diagram](images/structmodel_1_1_bilinear_weak_expression__inherit__graph.jpg)
title: model::BilinearWeakExpression

---

# model::BilinearWeakExpression



 [More...](#detailed-description)


`#include <BilinearWeakExpression.h>`

Inherited by [model::BilinearWeakForm< MobileIncrementBilinearFormType, VolumeIntegrationDomainType >](structmodel_1_1_bilinear_weak_form), [model::BilinearWeakForm< BilinearFormType, IntegrationDomainType >](structmodel_1_1_bilinear_weak_form), [model::BilinearWeakForm< MobileBilinearFormType, VolumeIntegrationDomainType >](structmodel_1_1_bilinear_weak_form)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| Derived & | **[derived](structmodel_1_1_bilinear_weak_expression#function-derived)**() |
| Derived * | **[p_derived](structmodel_1_1_bilinear_weak_expression#function-p-derived)**() |
| const Derived & | **[derived](structmodel_1_1_bilinear_weak_expression#function-derived)**() const |
| const Derived * | **[p_derived](structmodel_1_1_bilinear_weak_expression#function-p-derived)**() const |
| | **[operator const Derived &](structmodel_1_1_bilinear_weak_expression#function-operator-const-derived-&)**() const |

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


A reference to the Derived object


### function p_derived

```cpp
inline Derived * p_derived()
```


A pointer to the Derived object


### function derived

```cpp
inline const Derived & derived() const
```


A const reference to the Derived object


### function p_derived

```cpp
inline const Derived * p_derived() const
```


A pointer to the const Derived object


### function operator const Derived &

```cpp
inline operator const Derived &() const
```


the const Derived object (cast operator)


-------------------------------

Updated on 2026-08-12 at 16:21:11 +0000
