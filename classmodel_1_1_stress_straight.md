---

![Diagram](images/classmodel_1_1_stress_straight__coll__graph.jpg)
title: model::StressStraight

---

# model::StressStraight



 [More...](#detailed-description)


`#include <StressStraight.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< Scalar, dim, dim > | **[MatrixDim](classmodel_1_1_stress_straight#typedef-matrixdim)**  |
| typedef Eigen::Matrix< Scalar, dim, 1 > | **[VectorDim](classmodel_1_1_stress_straight#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[StressStraight](classmodel_1_1_stress_straight#function-stressstraight)**(const [PolycrystallineMaterialBase](structmodel_1_1_polycrystalline_material_base) & material_in, const [VectorDim](classmodel_1_1_stress_straight#typedef-vectordim) & _P0, const [VectorDim](classmodel_1_1_stress_straight#typedef-vectordim) & _P1, const [VectorDim](classmodel_1_1_stress_straight#typedef-vectordim) & _b, const double & EwaldLength_in) |
| [MatrixDim](classmodel_1_1_stress_straight#typedef-matrixdim) | **[nonSymmStress](classmodel_1_1_stress_straight#function-nonsymmstress)**(const [VectorDim](classmodel_1_1_stress_straight#typedef-vectordim) & x) const |
| [MatrixDim](classmodel_1_1_stress_straight#typedef-matrixdim) | **[stress](classmodel_1_1_stress_straight#function-stress)**(const [VectorDim](classmodel_1_1_stress_straight#typedef-vectordim) & x) const |
| [VectorDim](classmodel_1_1_stress_straight#typedef-vectordim) | **[displacement](classmodel_1_1_stress_straight#function-displacement)**(const [VectorDim](classmodel_1_1_stress_straight#typedef-vectordim) & x) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [PolycrystallineMaterialBase](structmodel_1_1_polycrystalline_material_base) & | **[material](classmodel_1_1_stress_straight#variable-material)**  |
| const [VectorDim](classmodel_1_1_stress_straight#typedef-vectordim) | **[P0](classmodel_1_1_stress_straight#variable-p0)**  |
| const [VectorDim](classmodel_1_1_stress_straight#typedef-vectordim) | **[P1](classmodel_1_1_stress_straight#variable-p1)**  |
| const [VectorDim](classmodel_1_1_stress_straight#typedef-vectordim) | **[b](classmodel_1_1_stress_straight#variable-b)**  |
| const [VectorDim](classmodel_1_1_stress_straight#typedef-vectordim) | **[chord](classmodel_1_1_stress_straight#variable-chord)**  |
| const double | **[length](classmodel_1_1_stress_straight#variable-length)**  |
| const [VectorDim](classmodel_1_1_stress_straight#typedef-vectordim) | **[t](classmodel_1_1_stress_straight#variable-t)**  |
| const double | **[EwaldLength](classmodel_1_1_stress_straight#variable-ewaldlength)**  |
| const [VectorDim](classmodel_1_1_stress_straight#typedef-vectordim) | **[bCt](classmodel_1_1_stress_straight#variable-bct)**  |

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

Updated on 2026-07-29 at 15:47:13 +0000
