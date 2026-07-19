---
title: model::InvDscaling

---

# model::InvDscaling



 [More...](#detailed-description)


`#include <ClusterDynamicsFEM.h>`

Inherits from [model::EvalFunction< InvDscaling< dim > >](Classes/structmodel_1_1_eval_function.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [DislocationDynamicsBase](Classes/structmodel_1_1_dislocation_dynamics_base.md)< dim >::[ElementType](Classes/structmodel_1_1_inv_dscaling.md#typedef-elementtype) | **[ElementType](Classes/structmodel_1_1_inv_dscaling.md#typedef-elementtype)**  |
| typedef Eigen::Matrix< double, dim+1, 1 > | **[BaryType](Classes/structmodel_1_1_inv_dscaling.md#typedef-barytype)**  |
| typedef Eigen::Matrix< double, [rows](Classes/structmodel_1_1_inv_dscaling.md#variable-rows), [cols](Classes/structmodel_1_1_inv_dscaling.md#variable-cols) > | **[MatrixType](Classes/structmodel_1_1_inv_dscaling.md#typedef-matrixtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[InvDscaling](Classes/structmodel_1_1_inv_dscaling.md#function-invdscaling)**(const [ClusterDynamicsParameters](Classes/structmodel_1_1_cluster_dynamics_parameters.md)< dim > & cdp_in) |
| const [MatrixType](Classes/structmodel_1_1_inv_dscaling.md#typedef-matrixtype) | **[operator()](Classes/structmodel_1_1_inv_dscaling.md#function-operator())**(const [ElementType](Classes/structmodel_1_1_inv_dscaling.md#typedef-elementtype) & elem, const [BaryType](Classes/structmodel_1_1_inv_dscaling.md#typedef-barytype) & bary) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[mSize](Classes/structmodel_1_1_inv_dscaling.md#variable-msize)**  |
| constexpr static int | **[rows](Classes/structmodel_1_1_inv_dscaling.md#variable-rows)**  |
| constexpr static int | **[cols](Classes/structmodel_1_1_inv_dscaling.md#variable-cols)**  |
| const [ClusterDynamicsParameters](Classes/structmodel_1_1_cluster_dynamics_parameters.md)< dim > & | **[cdp](Classes/structmodel_1_1_inv_dscaling.md#variable-cdp)**  |

## Additional inherited members

**Public Functions inherited from [model::EvalFunction< InvDscaling< dim > >](Classes/structmodel_1_1_eval_function.md)**

|                | Name           |
| -------------- | -------------- |
| Derived & | **[derived](Classes/structmodel_1_1_eval_function.md#function-derived)**() |
| Derived * | **[p_derived](Classes/structmodel_1_1_eval_function.md#function-p-derived)**() |
| const Derived & | **[derived](Classes/structmodel_1_1_eval_function.md#function-derived)**() const |
| const Derived * | **[p_derived](Classes/structmodel_1_1_eval_function.md#function-p-derived)**() const |
| | **[operator const Derived &](Classes/structmodel_1_1_eval_function.md#function-operator-const-derived-&)**() const |


## Detailed Description

```cpp
template <int dim>
struct model::InvDscaling;
```

## Public Types Documentation

### typedef ElementType

```cpp
typedef DislocationDynamicsBase<dim>::ElementType model::InvDscaling< dim >::ElementType;
```


### typedef BaryType

```cpp
typedef Eigen::Matrix<double,dim+1,1> model::InvDscaling< dim >::BaryType;
```


### typedef MatrixType

```cpp
typedef Eigen::Matrix<double,rows,cols> model::InvDscaling< dim >::MatrixType;
```


## Public Functions Documentation

### function InvDscaling

```cpp
InvDscaling(
    const ClusterDynamicsParameters< dim > & cdp_in
)
```


### function operator()

```cpp
const MatrixType operator()(
    const ElementType & elem,
    const BaryType & bary
) const
```


## Public Attributes Documentation

### variable mSize

```cpp
static constexpr static int mSize =ClusterDynamicsParameters<dim>::mSize;
```


### variable rows

```cpp
static constexpr static int rows =mSize;
```


### variable cols

```cpp
static constexpr static int cols =rows;
```


### variable cdp

```cpp
const ClusterDynamicsParameters< dim > & cdp;
```


-------------------------------

Updated on 2026-07-19 at 19:11:57 +0000