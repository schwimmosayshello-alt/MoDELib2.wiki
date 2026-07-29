---

![Diagram](images/classmodel_1_1_spline_node_3_01_derived_00_01dim_00_010_00_01_hermite_01_4__coll__graph.jpg)
title: model::SplineNode< Derived, dim, 0, Hermite >

---

# model::SplineNode< Derived, dim, 0, Hermite >



 [More...](#detailed-description)


`#include <SplineNode.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [LoopNode](classmodel_1_1_loop_node)< Derived > | **[LoopNodeType](classmodel_1_1_spline_node_3_01_derived_00_01dim_00_010_00_01_hermite_01_4#typedef-loopnodetype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< Derived >::[LoopNetworkType](classmodel_1_1_spline_node_3_01_derived_00_01dim_00_010_00_01_hermite_01_4#typedef-loopnetworktype) | **[LoopNetworkType](classmodel_1_1_spline_node_3_01_derived_00_01dim_00_010_00_01_hermite_01_4#typedef-loopnetworktype)**  |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](classmodel_1_1_spline_node_3_01_derived_00_01dim_00_010_00_01_hermite_01_4#typedef-vectordim)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDim](classmodel_1_1_spline_node_3_01_derived_00_01dim_00_010_00_01_hermite_01_4#typedef-matrixdim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[SplineNode](classmodel_1_1_spline_node_3_01_derived_00_01dim_00_010_00_01_hermite_01_4#function-splinenode)**(const [VectorDim](classmodel_1_1_spline_node_3_01_derived_00_01dim_00_010_00_01_hermite_01_4#typedef-vectordim) & P_in) |
| void | **[set_P](classmodel_1_1_spline_node_3_01_derived_00_01dim_00_010_00_01_hermite_01_4#function-set-p)**(const [VectorDim](classmodel_1_1_spline_node_3_01_derived_00_01dim_00_010_00_01_hermite_01_4#typedef-vectordim) & P_in) |
| const [VectorDim](classmodel_1_1_spline_node_3_01_derived_00_01dim_00_010_00_01_hermite_01_4#typedef-vectordim) & | **[get_P](classmodel_1_1_spline_node_3_01_derived_00_01dim_00_010_00_01_hermite_01_4#function-get-p)**() const |
| const [VectorDim](classmodel_1_1_spline_node_3_01_derived_00_01dim_00_010_00_01_hermite_01_4#typedef-vectordim) & | **[get_deltaP](classmodel_1_1_spline_node_3_01_derived_00_01dim_00_010_00_01_hermite_01_4#function-get-deltap)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[corder](classmodel_1_1_spline_node_3_01_derived_00_01dim_00_010_00_01_hermite_01_4#variable-corder)**  |
| constexpr static int | **[NdofXnode](classmodel_1_1_spline_node_3_01_derived_00_01dim_00_010_00_01_hermite_01_4#variable-ndofxnode)**  |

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

Updated on 2026-07-29 at 15:56:19 +0000
