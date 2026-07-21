---
title: model::TrialDomainView

---

# model::TrialDomainView



 [More...](#detailed-description)


`#include <TrialDomainView.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[TrialDomainView](Classes/structmodel_1_1_trial_domain_view.md#function-trialdomainview)**(const [EvalExpression](Classes/structmodel_1_1_eval_expression.md)< EvalType > & ee) |
| | **[TrialDomainView](Classes/structmodel_1_1_trial_domain_view.md#function-trialdomainview)**([EvalExpression](Classes/structmodel_1_1_eval_expression.md)< EvalType > && ee) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [ExpressionRef](Classes/classmodel_1_1_expression_ref.md)< [EvalExpression](Classes/structmodel_1_1_eval_expression.md)< EvalType > > | **[evalExp](Classes/structmodel_1_1_trial_domain_view.md#variable-evalexp)**  |

## Detailed Description

```cpp
template <typename EvalType ,
int DimMinusDomainDim>
struct model::TrialDomainView;
```

## Public Functions Documentation

### function TrialDomainView

```cpp
inline TrialDomainView(
    const EvalExpression< EvalType > & ee
)
```


### function TrialDomainView

```cpp
inline TrialDomainView(
    EvalExpression< EvalType > && ee
)
```


## Public Attributes Documentation

### variable evalExp

```cpp
ExpressionRef< EvalExpression< EvalType > > evalExp;
```


-------------------------------

Updated on 2026-07-21 at 19:11:21 +0000