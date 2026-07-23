---
title: model::StressStraight

---

# model::StressStraight



 [More...](#detailed-description)


`#include <StressStraight.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< Scalar, dim, dim > | **[MatrixDim](Classes/classmodel_1_1_stress_straight.md#typedef-matrixdim)**  |
| typedef Eigen::Matrix< Scalar, dim, 1 > | **[VectorDim](Classes/classmodel_1_1_stress_straight.md#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[StressStraight](Classes/classmodel_1_1_stress_straight.md#function-stressstraight)**(const [PolycrystallineMaterialBase](Classes/structmodel_1_1_polycrystalline_material_base.md) & material_in, const [VectorDim](Classes/classmodel_1_1_stress_straight.md#typedef-vectordim) & _P0, const [VectorDim](Classes/classmodel_1_1_stress_straight.md#typedef-vectordim) & _P1, const [VectorDim](Classes/classmodel_1_1_stress_straight.md#typedef-vectordim) & _b, const double & EwaldLength_in) |
| [MatrixDim](Classes/classmodel_1_1_stress_straight.md#typedef-matrixdim) | **[nonSymmStress](Classes/classmodel_1_1_stress_straight.md#function-nonsymmstress)**(const [VectorDim](Classes/classmodel_1_1_stress_straight.md#typedef-vectordim) & x) const |
| [MatrixDim](Classes/classmodel_1_1_stress_straight.md#typedef-matrixdim) | **[stress](Classes/classmodel_1_1_stress_straight.md#function-stress)**(const [VectorDim](Classes/classmodel_1_1_stress_straight.md#typedef-vectordim) & x) const |
| [VectorDim](Classes/classmodel_1_1_stress_straight.md#typedef-vectordim) | **[displacement](Classes/classmodel_1_1_stress_straight.md#function-displacement)**(const [VectorDim](Classes/classmodel_1_1_stress_straight.md#typedef-vectordim) & x) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [PolycrystallineMaterialBase](Classes/structmodel_1_1_polycrystalline_material_base.md) & | **[material](Classes/classmodel_1_1_stress_straight.md#variable-material)**  |
| const [VectorDim](Classes/classmodel_1_1_stress_straight.md#typedef-vectordim) | **[P0](Classes/classmodel_1_1_stress_straight.md#variable-p0)**  |
| const [VectorDim](Classes/classmodel_1_1_stress_straight.md#typedef-vectordim) | **[P1](Classes/classmodel_1_1_stress_straight.md#variable-p1)**  |
| const [VectorDim](Classes/classmodel_1_1_stress_straight.md#typedef-vectordim) | **[b](Classes/classmodel_1_1_stress_straight.md#variable-b)**  |
| const [VectorDim](Classes/classmodel_1_1_stress_straight.md#typedef-vectordim) | **[chord](Classes/classmodel_1_1_stress_straight.md#variable-chord)**  |
| const double | **[length](Classes/classmodel_1_1_stress_straight.md#variable-length)**  |
| const [VectorDim](Classes/classmodel_1_1_stress_straight.md#typedef-vectordim) | **[t](Classes/classmodel_1_1_stress_straight.md#variable-t)**  |
| const double | **[EwaldLength](Classes/classmodel_1_1_stress_straight.md#variable-ewaldlength)**  |
| const [VectorDim](Classes/classmodel_1_1_stress_straight.md#typedef-vectordim) | **[bCt](Classes/classmodel_1_1_stress_straight.md#variable-bct)**  |

## Detailed Description

```cpp
template <int dim,
typename Scalar  =double>
class model::StressStraight;
```

## Public Types Documentation

### typedef MatrixDim

```cpp
typedef Eigen::Matrix<Scalar,dim,dim> model::StressStraight< dim, Scalar >::MatrixDim;
```


### typedef VectorDim

```cpp
typedef Eigen::Matrix<Scalar,dim,1> model::StressStraight< dim, Scalar >::VectorDim;
```


## Public Functions Documentation

### function StressStraight

```cpp
StressStraight(
    const PolycrystallineMaterialBase & material_in,
    const VectorDim & _P0,
    const VectorDim & _P1,
    const VectorDim & _b,
    const double & EwaldLength_in
)
```


_P0starting point of the segment 

_P0ending point of the segment 

_bBurgers vector of the segment


### function nonSymmStress

```cpp
MatrixDim nonSymmStress(
    const VectorDim & x
) const
```


### function stress

```cpp
MatrixDim stress(
    const VectorDim & x
) const
```


### function displacement

```cpp
VectorDim displacement(
    const VectorDim & x
) const
```


the line-integral part of the displacement contribution of this straight segment. Note: the return value does NOT include the solid-angle contribution to the displacement field.


## Public Attributes Documentation

### variable material

```cpp
const PolycrystallineMaterialBase & material;
```


### variable P0

```cpp
const VectorDim P0;
```


### variable P1

```cpp
const VectorDim P1;
```


### variable b

```cpp
const VectorDim b;
```


### variable chord

```cpp
const VectorDim chord;
```


### variable length

```cpp
const double length;
```


### variable t

```cpp
const VectorDim t;
```


### variable EwaldLength

```cpp
const double EwaldLength;
```


### variable bCt

```cpp
const VectorDim bCt;
```


-------------------------------

Updated on 2026-07-23 at 17:34:06 +0000