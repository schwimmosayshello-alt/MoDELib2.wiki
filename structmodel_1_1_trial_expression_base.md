---
title: model::TrialExpressionBase
summary: A class template that provides the base for all the expressions involving a TrialFunction. The expression-template mechanism is based on the CRTP pattern. 

---

# model::TrialExpressionBase



[A](Classes/class_a.md) class template that provides the base for all the expressions involving a [TrialFunction](). The expression-template mechanism is based on the [CRTP]() pattern.  [More...](#detailed-description)


`#include <TrialExpressionBase.h>`

Inherited by [model::TrialDef< TrialFunctionType >](Classes/structmodel_1_1_trial_def.md), [model::TrialFunction< 'd', mSize, FiniteElementType >](Classes/classmodel_1_1_trial_function.md), [model::TrialFunction< 'z', dim, FiniteElementType >](Classes/classmodel_1_1_trial_function.md), [model::TrialFunction< 'i', iSize, FiniteElementType >](Classes/classmodel_1_1_trial_function.md), [model::TrialFunction< 'm', mSize, FiniteElementType >](Classes/classmodel_1_1_trial_function.md), [model::TrialFunction< 'u', dim, FiniteElementType >](Classes/classmodel_1_1_trial_function.md), [model::TrialGrad< MobileTrialType >](Classes/classmodel_1_1_trial_grad.md), [model::TrialGrad< TrialFunctionType >](Classes/classmodel_1_1_trial_grad.md), [model::TrialProd< CconstantType, TrialDefType >](Classes/structmodel_1_1_trial_prod.md), [model::TrialProd< FluxMatrix< dim >, MobileGradType >](Classes/structmodel_1_1_trial_prod.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[TrialExpressionBase](Classes/structmodel_1_1_trial_expression_base.md#function-trialexpressionbase)**() =default |
| | **[TrialExpressionBase](Classes/structmodel_1_1_trial_expression_base.md#function-trialexpressionbase)**(const [TrialExpressionBase](Classes/structmodel_1_1_trial_expression_base.md)< Derived > & other) =delete |
| | **[TrialExpressionBase](Classes/structmodel_1_1_trial_expression_base.md#function-trialexpressionbase)**([TrialExpressionBase](Classes/structmodel_1_1_trial_expression_base.md)< Derived > && other) =default |
| Derived & | **[derived](Classes/structmodel_1_1_trial_expression_base.md#function-derived)**() |
| Derived * | **[p_derived](Classes/structmodel_1_1_trial_expression_base.md#function-p-derived)**() |
| const Derived & | **[derived](Classes/structmodel_1_1_trial_expression_base.md#function-derived)**() const |
| const Derived * | **[p_derived](Classes/structmodel_1_1_trial_expression_base.md#function-p-derived)**() const |
| | **[operator const Derived &](Classes/structmodel_1_1_trial_expression_base.md#function-operator-const-derived-&)**() const |
| [TrialDomainView](Classes/structmodel_1_1_trial_domain_view.md)< Derived, 0 > | **[onDomain](Classes/structmodel_1_1_trial_expression_base.md#function-ondomain)**() const |
| [TrialDomainView](Classes/structmodel_1_1_trial_domain_view.md)< Derived, 1 > | **[onBoundary](Classes/structmodel_1_1_trial_expression_base.md#function-onboundary)**() const |

## Detailed Description

```cpp
template <typename Derived >
struct model::TrialExpressionBase;
```

[A](Classes/class_a.md) class template that provides the base for all the expressions involving a [TrialFunction](). The expression-template mechanism is based on the [CRTP]() pattern. 
## Public Functions Documentation

### function TrialExpressionBase

```cpp
TrialExpressionBase() =default
```


### function TrialExpressionBase

```cpp
TrialExpressionBase(
    const TrialExpressionBase< Derived > & other
) =delete
```


### function TrialExpressionBase

```cpp
TrialExpressionBase(
    TrialExpressionBase< Derived > && other
) =default
```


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


### function onDomain

```cpp
inline TrialDomainView< Derived, 0 > onDomain() const
```


### function onBoundary

```cpp
inline TrialDomainView< Derived, 1 > onBoundary() const
```


-------------------------------

Updated on 2026-07-28 at 14:36:35 +0000