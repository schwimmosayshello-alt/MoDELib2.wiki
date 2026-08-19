---

![Diagram](images/structmodel_1_1_flux_matrix__inherit__graph.jpg)
title: model::FluxMatrix

---

# model::FluxMatrix



 [More...](#detailed-description)


`#include <ClusterDynamicsFEM.h>`

Inherits from [model::EvalFunction< FluxMatrix< dim > >](structmodel_1_1_eval_function)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [DislocationDynamicsBase](structmodel_1_1_dislocation_dynamics_base)< dim >::[ElementType](structmodel_1_1_flux_matrix#typedef-elementtype) | **[ElementType](structmodel_1_1_flux_matrix#typedef-elementtype)**  |
| typedef Eigen::Matrix< double, dim+1, 1 > | **[BaryType](structmodel_1_1_flux_matrix#typedef-barytype)**  |
| typedef Eigen::Matrix< double, [rows](structmodel_1_1_flux_matrix#variable-rows), [cols](structmodel_1_1_flux_matrix#variable-cols) > | **[MatrixType](structmodel_1_1_flux_matrix#typedef-matrixtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[FluxMatrix](structmodel_1_1_flux_matrix#function-fluxmatrix)**(const [ClusterDynamicsParameters](structmodel_1_1_cluster_dynamics_parameters)< dim > & cdp_in) |
| const [MatrixType](structmodel_1_1_flux_matrix#typedef-matrixtype) | **[operator()](structmodel_1_1_flux_matrix#function-operator())**(const [ElementType](structmodel_1_1_flux_matrix#typedef-elementtype) & elem, const [BaryType](structmodel_1_1_flux_matrix#typedef-barytype) & bary) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[mSize](structmodel_1_1_flux_matrix#variable-msize)**  |
| constexpr static int | **[rows](structmodel_1_1_flux_matrix#variable-rows)**  |
| constexpr static int | **[cols](structmodel_1_1_flux_matrix#variable-cols)**  |
| const [ClusterDynamicsParameters](structmodel_1_1_cluster_dynamics_parameters)< dim > & | **[cdp](structmodel_1_1_flux_matrix#variable-cdp)**  |

## Additional inherited members

**Public Functions inherited from [model::EvalFunction< FluxMatrix< dim > >](structmodel_1_1_eval_function)**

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
struct model::FluxMatrix;
```

## Public Types Documentation

### typedef ElementType

```cpp
typedef DislocationDynamicsBase<dim>::ElementType model::FluxMatrix< dim >::ElementType;
```


### typedef BaryType

```cpp
typedef Eigen::Matrix<double,dim+1,1> model::FluxMatrix< dim >::BaryType;
```


### typedef MatrixType

```cpp
typedef Eigen::Matrix<double,rows,cols> model::FluxMatrix< dim >::MatrixType;
```


## Public Functions Documentation

### function FluxMatrix

```cpp
FluxMatrix(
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
static constexpr static int rows =dim*mSize;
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

Updated on 2026-08-19 at 15:33:35 +0000
