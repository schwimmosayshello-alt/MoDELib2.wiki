---

![Diagram](images/structmodel_1_1_trial_domain_view__coll__graph.jpg)
title: model::TrialDomainView

---

# model::TrialDomainView



 [More...](#detailed-description)


`#include <TrialDomainView.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[TrialDomainView](structmodel_1_1_trial_domain_view#function-trialdomainview)**(const [EvalExpression](structmodel_1_1_eval_expression)< EvalType > & ee) |
| | **[TrialDomainView](structmodel_1_1_trial_domain_view#function-trialdomainview)**([EvalExpression](structmodel_1_1_eval_expression)< EvalType > && ee) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [ExpressionRef](classmodel_1_1_expression_ref)< [EvalExpression](structmodel_1_1_eval_expression)< EvalType > > | **[evalExp](structmodel_1_1_trial_domain_view#variable-evalexp)**  |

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

Updated on 2026-07-29 at 15:53:54 +0000
