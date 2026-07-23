---
title: model::SecondOrderReaction

---

# model::SecondOrderReaction



 [More...](#detailed-description)


`#include <SecondOrderReaction.h>`

Inherits from [model::EvalFunction< SecondOrderReaction< TrialFunctionType > >](Classes/structmodel_1_1_eval_function.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [EvalExpression](Classes/structmodel_1_1_eval_expression.md)< TrialFunctionType > | **[EvalFunctionType](Classes/structmodel_1_1_second_order_reaction.md#typedef-evalfunctiontype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[SecondOrderReaction](Classes/structmodel_1_1_second_order_reaction.md#function-secondorderreaction)**(const TrialFunctionType & c_in, const [ClusterDynamicsParameters](Classes/structmodel_1_1_cluster_dynamics_parameters.md)< [dim](Classes/structmodel_1_1_second_order_reaction.md#variable-dim) > & cdp_in) |
| template <typename ElementType ,typename BaryType \> <br>const Eigen::Matrix< double, [rows](Classes/structmodel_1_1_second_order_reaction.md#variable-rows), [cols](Classes/structmodel_1_1_second_order_reaction.md#variable-cols) > | **[operator()](Classes/structmodel_1_1_second_order_reaction.md#function-operator())**(const ElementType & ele, const BaryType & bary) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[rows](Classes/structmodel_1_1_second_order_reaction.md#variable-rows)**  |
| constexpr static int | **[cols](Classes/structmodel_1_1_second_order_reaction.md#variable-cols)**  |
| constexpr static int | **[dim](Classes/structmodel_1_1_second_order_reaction.md#variable-dim)**  |
| constexpr static int | **[mSize](Classes/structmodel_1_1_second_order_reaction.md#variable-msize)**  |
| const [ClusterDynamicsParameters](Classes/structmodel_1_1_cluster_dynamics_parameters.md)< [dim](Classes/structmodel_1_1_second_order_reaction.md#variable-dim) > & | **[cdp](Classes/structmodel_1_1_second_order_reaction.md#variable-cdp)**  |
| const TrialFunctionType & | **[c](Classes/structmodel_1_1_second_order_reaction.md#variable-c)**  |
| const [EvalFunctionType](Classes/structmodel_1_1_second_order_reaction.md#typedef-evalfunctiontype) | **[ce](Classes/structmodel_1_1_second_order_reaction.md#variable-ce)**  |
| const Eigen::Matrix< double, [rows](Classes/structmodel_1_1_second_order_reaction.md#variable-rows), 1 > | **[inFactors](Classes/structmodel_1_1_second_order_reaction.md#variable-infactors)**  |
| const Eigen::Matrix< double, [rows](Classes/structmodel_1_1_second_order_reaction.md#variable-rows), 1 > | **[outFactors](Classes/structmodel_1_1_second_order_reaction.md#variable-outfactors)**  |

## Additional inherited members

**Public Functions inherited from [model::EvalFunction< SecondOrderReaction< TrialFunctionType > >](Classes/structmodel_1_1_eval_function.md)**

|                | Name           |
| -------------- | -------------- |
| Derived & | **[derived](Classes/structmodel_1_1_eval_function.md#function-derived)**() |
| Derived * | **[p_derived](Classes/structmodel_1_1_eval_function.md#function-p-derived)**() |
| const Derived & | **[derived](Classes/structmodel_1_1_eval_function.md#function-derived)**() const |
| const Derived * | **[p_derived](Classes/structmodel_1_1_eval_function.md#function-p-derived)**() const |
| | **[operator const Derived &](Classes/structmodel_1_1_eval_function.md#function-operator-const-derived-&)**() const |


## Detailed Description

```cpp
template <typename TrialFunctionType >
struct model::SecondOrderReaction;
```

## Public Types Documentation

### typedef EvalFunctionType

```cpp
typedef EvalExpression<TrialFunctionType> model::SecondOrderReaction< TrialFunctionType >::EvalFunctionType;
```


## Public Functions Documentation

### function SecondOrderReaction

```cpp
inline SecondOrderReaction(
    const TrialFunctionType & c_in,
    const ClusterDynamicsParameters< dim > & cdp_in
)
```


### function operator()

```cpp
template <typename ElementType ,
typename BaryType >
inline const Eigen::Matrix< double, rows, cols > operator()(
    const ElementType & ele,
    const BaryType & bary
) const
```


elemthe element 

barythe barycentric cooridinate 

the current stiffness [C](Classes/class_c.md), which in general is a funciton of C0 and grad(u)


## Public Attributes Documentation

### variable rows

```cpp
static constexpr static int rows =TrialFunctionType::rows;
```


### variable cols

```cpp
static constexpr static int cols =rows;
```


### variable dim

```cpp
static constexpr static int dim =TrialFunctionType::dim;
```


### variable mSize

```cpp
static constexpr static int mSize =rows;
```


### variable cdp

```cpp
const ClusterDynamicsParameters< dim > & cdp;
```


### variable c

```cpp
const TrialFunctionType & c;
```


### variable ce

```cpp
const EvalFunctionType ce;
```


### variable inFactors

```cpp
const Eigen::Matrix< double, rows, 1 > inFactors;
```


### variable outFactors

```cpp
const Eigen::Matrix< double, rows, 1 > outFactors;
```


-------------------------------

Updated on 2026-07-23 at 17:34:06 +0000