---

![Diagram](images/structmodel_1_1_trial_expression_base__inherit__graph.jpg)
title: model::TrialExpressionBase
summary: A class template that provides the base for all the expressions involving a TrialFunction. The expression-template mechanism is based on the CRTP pattern. 

---

# model::TrialExpressionBase



[A](class_a) class template that provides the base for all the expressions involving a [TrialFunction](). The expression-template mechanism is based on the [CRTP]() pattern.  [More...](#detailed-description)


`#include <TrialExpressionBase.h>`

Inherited by [model::TrialDef< TrialFunctionType >](structmodel_1_1_trial_def), [model::TrialFunction< 'd', mSize, FiniteElementType >](classmodel_1_1_trial_function), [model::TrialFunction< 'z', dim, FiniteElementType >](classmodel_1_1_trial_function), [model::TrialFunction< 'i', iSize, FiniteElementType >](classmodel_1_1_trial_function), [model::TrialFunction< 'm', mSize, FiniteElementType >](classmodel_1_1_trial_function), [model::TrialFunction< 'u', dim, FiniteElementType >](classmodel_1_1_trial_function), [model::TrialGrad< MobileTrialType >](classmodel_1_1_trial_grad), [model::TrialGrad< TrialFunctionType >](classmodel_1_1_trial_grad), [model::TrialProd< CconstantType, TrialDefType >](structmodel_1_1_trial_prod), [model::TrialProd< FluxMatrix< dim >, MobileGradType >](structmodel_1_1_trial_prod)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[TrialExpressionBase](structmodel_1_1_trial_expression_base#function-trialexpressionbase)**() =default |
| | **[TrialExpressionBase](structmodel_1_1_trial_expression_base#function-trialexpressionbase)**(const [TrialExpressionBase](structmodel_1_1_trial_expression_base)< Derived > & other) =delete |
| | **[TrialExpressionBase](structmodel_1_1_trial_expression_base#function-trialexpressionbase)**([TrialExpressionBase](structmodel_1_1_trial_expression_base)< Derived > && other) =default |
| Derived & | **[derived](structmodel_1_1_trial_expression_base#function-derived)**() |
| Derived * | **[p_derived](structmodel_1_1_trial_expression_base#function-p-derived)**() |
| const Derived & | **[derived](structmodel_1_1_trial_expression_base#function-derived)**() const |
| const Derived * | **[p_derived](structmodel_1_1_trial_expression_base#function-p-derived)**() const |
| | **[operator const Derived &](structmodel_1_1_trial_expression_base#function-operator-const-derived-&)**() const |
| [TrialDomainView](structmodel_1_1_trial_domain_view)< Derived, 0 > | **[onDomain](structmodel_1_1_trial_expression_base#function-ondomain)**() const |
| [TrialDomainView](structmodel_1_1_trial_domain_view)< Derived, 1 > | **[onBoundary](structmodel_1_1_trial_expression_base#function-onboundary)**() const |

## Detailed Description

```cpp
template <typename Derived >
struct model::TrialExpressionBase;
```

[A](class_a) class template that provides the base for all the expressions involving a [TrialFunction](). The expression-template mechanism is based on the [CRTP]() pattern. 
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


### function onDomain

```cpp
inline TrialDomainView< Derived, 0 > onDomain() const
```


### function onBoundary

```cpp
inline TrialDomainView< Derived, 1 > onBoundary() const
```


-------------------------------

Updated on 2026-07-29 at 15:48:48 +0000
