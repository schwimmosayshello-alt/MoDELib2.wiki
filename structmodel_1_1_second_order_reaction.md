---

![Diagram](images/structmodel_1_1_second_order_reaction__inherit__graph.jpg)
title: model::SecondOrderReaction

---

# model::SecondOrderReaction



 [More...](#detailed-description)


`#include <SecondOrderReaction.h>`

Inherits from [model::EvalFunction< SecondOrderReaction< TrialFunctionType > >](structmodel_1_1_eval_function)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [EvalExpression](structmodel_1_1_eval_expression)< TrialFunctionType > | **[EvalFunctionType](structmodel_1_1_second_order_reaction#typedef-evalfunctiontype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[SecondOrderReaction](structmodel_1_1_second_order_reaction#function-secondorderreaction)**(const TrialFunctionType & c_in, const [ClusterDynamicsParameters](structmodel_1_1_cluster_dynamics_parameters)< [dim](structmodel_1_1_second_order_reaction#variable-dim) > & cdp_in) |
| template <typename ElementType ,typename BaryType \> <br>const Eigen::Matrix< double, [rows](structmodel_1_1_second_order_reaction#variable-rows), [cols](structmodel_1_1_second_order_reaction#variable-cols) > | **[operator()](structmodel_1_1_second_order_reaction#function-operator())**(const ElementType & ele, const BaryType & bary) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[rows](structmodel_1_1_second_order_reaction#variable-rows)**  |
| constexpr static int | **[cols](structmodel_1_1_second_order_reaction#variable-cols)**  |
| constexpr static int | **[dim](structmodel_1_1_second_order_reaction#variable-dim)**  |
| constexpr static int | **[mSize](structmodel_1_1_second_order_reaction#variable-msize)**  |
| const [ClusterDynamicsParameters](structmodel_1_1_cluster_dynamics_parameters)< [dim](structmodel_1_1_second_order_reaction#variable-dim) > & | **[cdp](structmodel_1_1_second_order_reaction#variable-cdp)**  |
| const TrialFunctionType & | **[c](structmodel_1_1_second_order_reaction#variable-c)**  |
| const [EvalFunctionType](structmodel_1_1_second_order_reaction#typedef-evalfunctiontype) | **[ce](structmodel_1_1_second_order_reaction#variable-ce)**  |
| const Eigen::Matrix< double, [rows](structmodel_1_1_second_order_reaction#variable-rows), 1 > | **[inFactors](structmodel_1_1_second_order_reaction#variable-infactors)**  |
| const Eigen::Matrix< double, [rows](structmodel_1_1_second_order_reaction#variable-rows), 1 > | **[outFactors](structmodel_1_1_second_order_reaction#variable-outfactors)**  |

## Additional inherited members

**Public Functions inherited from [model::EvalFunction< SecondOrderReaction< TrialFunctionType > >](structmodel_1_1_eval_function)**

|                | Name           |
| -------------- | -------------- |
| Derived & | **[derived](structmodel_1_1_eval_function#function-derived)**() |
| Derived * | **[p_derived](structmodel_1_1_eval_function#function-p-derived)**() |
| const Derived & | **[derived](structmodel_1_1_eval_function#function-derived)**() const |
| const Derived * | **[p_derived](structmodel_1_1_eval_function#function-p-derived)**() const |
| | **[operator const Derived &](structmodel_1_1_eval_function#function-operator-const-derived-&)**() const |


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

the current stiffness [C](class_c), which in general is a funciton of C0 and grad(u)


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

Updated on 2026-07-29 at 15:48:48 +0000
