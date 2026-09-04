---

![Diagram](images/structmodel_1_1_inv_dscaling__inherit__graph.jpg)
title: model::InvDscaling

---

# model::InvDscaling



 [More...](#detailed-description)


`#include <ClusterDynamicsFEM.h>`

Inherits from [model::EvalFunction< InvDscaling< dim > >](structmodel_1_1_eval_function)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [DislocationDynamicsBase](structmodel_1_1_dislocation_dynamics_base)< dim >::[ElementType](structmodel_1_1_inv_dscaling#typedef-elementtype) | **[ElementType](structmodel_1_1_inv_dscaling#typedef-elementtype)**  |
| typedef Eigen::Matrix< double, dim+1, 1 > | **[BaryType](structmodel_1_1_inv_dscaling#typedef-barytype)**  |
| typedef Eigen::Matrix< double, [rows](structmodel_1_1_inv_dscaling#variable-rows), [cols](structmodel_1_1_inv_dscaling#variable-cols) > | **[MatrixType](structmodel_1_1_inv_dscaling#typedef-matrixtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[InvDscaling](structmodel_1_1_inv_dscaling#function-invdscaling)**(const [ClusterDynamicsParameters](structmodel_1_1_cluster_dynamics_parameters)< dim > & cdp_in) |
| const [MatrixType](structmodel_1_1_inv_dscaling#typedef-matrixtype) | **[operator()](structmodel_1_1_inv_dscaling#function-operator())**(const [ElementType](structmodel_1_1_inv_dscaling#typedef-elementtype) & elem, const [BaryType](structmodel_1_1_inv_dscaling#typedef-barytype) & bary) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[mSize](structmodel_1_1_inv_dscaling#variable-msize)**  |
| constexpr static int | **[rows](structmodel_1_1_inv_dscaling#variable-rows)**  |
| constexpr static int | **[cols](structmodel_1_1_inv_dscaling#variable-cols)**  |
| const [ClusterDynamicsParameters](structmodel_1_1_cluster_dynamics_parameters)< dim > & | **[cdp](structmodel_1_1_inv_dscaling#variable-cdp)**  |

## Additional inherited members

**Public Functions inherited from [model::EvalFunction< InvDscaling< dim > >](structmodel_1_1_eval_function)**

|                | Name           |
| -------------- | -------------- |
| Derived & | **[derived](structmodel_1_1_eval_function#function-derived)**() |
| Derived * | **[p_derived](structmodel_1_1_eval_function#function-p-derived)**() |
| const Derived & | **[derived](structmodel_1_1_eval_function#function-derived)**() const |
| const Derived * | **[p_derived](structmodel_1_1_eval_function#function-p-derived)**() const |
| | **[operator const Derived &](structmodel_1_1_eval_function#function-operator-const-derived-&)**() const |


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

Updated on 2026-09-04 at 15:28:05 +0000
