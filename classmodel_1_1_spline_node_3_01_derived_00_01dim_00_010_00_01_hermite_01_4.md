---
title: model::SplineNode< Derived, dim, 0, Hermite >

---

# model::SplineNode< Derived, dim, 0, Hermite >



 [More...](#detailed-description)


`#include <SplineNode.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [LoopNode](Classes/classmodel_1_1_loop_node.md)< Derived > | **[LoopNodeType](Classes/classmodel_1_1_spline_node_3_01_derived_00_01dim_00_010_00_01_hermite_01_4.md#typedef-loopnodetype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< Derived >::[LoopNetworkType](Classes/classmodel_1_1_spline_node_3_01_derived_00_01dim_00_010_00_01_hermite_01_4.md#typedef-loopnetworktype) | **[LoopNetworkType](Classes/classmodel_1_1_spline_node_3_01_derived_00_01dim_00_010_00_01_hermite_01_4.md#typedef-loopnetworktype)**  |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](Classes/classmodel_1_1_spline_node_3_01_derived_00_01dim_00_010_00_01_hermite_01_4.md#typedef-vectordim)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDim](Classes/classmodel_1_1_spline_node_3_01_derived_00_01dim_00_010_00_01_hermite_01_4.md#typedef-matrixdim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[SplineNode](Classes/classmodel_1_1_spline_node_3_01_derived_00_01dim_00_010_00_01_hermite_01_4.md#function-splinenode)**(const [VectorDim](Classes/classmodel_1_1_spline_node_3_01_derived_00_01dim_00_010_00_01_hermite_01_4.md#typedef-vectordim) & P_in) |
| void | **[set_P](Classes/classmodel_1_1_spline_node_3_01_derived_00_01dim_00_010_00_01_hermite_01_4.md#function-set-p)**(const [VectorDim](Classes/classmodel_1_1_spline_node_3_01_derived_00_01dim_00_010_00_01_hermite_01_4.md#typedef-vectordim) & P_in) |
| const [VectorDim](Classes/classmodel_1_1_spline_node_3_01_derived_00_01dim_00_010_00_01_hermite_01_4.md#typedef-vectordim) & | **[get_P](Classes/classmodel_1_1_spline_node_3_01_derived_00_01dim_00_010_00_01_hermite_01_4.md#function-get-p)**() const |
| const [VectorDim](Classes/classmodel_1_1_spline_node_3_01_derived_00_01dim_00_010_00_01_hermite_01_4.md#typedef-vectordim) & | **[get_deltaP](Classes/classmodel_1_1_spline_node_3_01_derived_00_01dim_00_010_00_01_hermite_01_4.md#function-get-deltap)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[corder](Classes/classmodel_1_1_spline_node_3_01_derived_00_01dim_00_010_00_01_hermite_01_4.md#variable-corder)**  |
| constexpr static int | **[NdofXnode](Classes/classmodel_1_1_spline_node_3_01_derived_00_01dim_00_010_00_01_hermite_01_4.md#variable-ndofxnode)**  |

## Detailed Description

```cpp
template <typename Derived ,
short unsigned int dim>
class model::SplineNode< Derived, dim, 0, Hermite >;
```

## Public Types Documentation

### typedef LoopNodeType

```cpp
typedef LoopNode<Derived> model::SplineNode< Derived, dim, 0, Hermite >::LoopNodeType;
```


### typedef LoopNetworkType

```cpp
typedef TypeTraits<Derived>::LoopNetworkType model::SplineNode< Derived, dim, 0, Hermite >::LoopNetworkType;
```


### typedef VectorDim

```cpp
typedef Eigen::Matrix<double, dim, 1> model::SplineNode< Derived, dim, 0, Hermite >::VectorDim;
```


### typedef MatrixDim

```cpp
typedef Eigen::Matrix<double, dim, dim> model::SplineNode< Derived, dim, 0, Hermite >::MatrixDim;
```


## Public Functions Documentation

### function SplineNode

```cpp
inline SplineNode(
    const VectorDim & P_in
)
```


### function set_P

```cpp
inline void set_P(
    const VectorDim & P_in
)
```


### function get_P

```cpp
inline const VectorDim & get_P() const
```


### function get_deltaP

```cpp
inline const VectorDim & get_deltaP() const
```


## Public Attributes Documentation

### variable corder

```cpp
static constexpr static int corder =0;
```


### variable NdofXnode

```cpp
static constexpr static int NdofXnode =dim;
```


-------------------------------

Updated on 2026-07-23 at 17:57:58 +0000