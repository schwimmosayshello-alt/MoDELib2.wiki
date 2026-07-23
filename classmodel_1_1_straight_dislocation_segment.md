---
title: model::StraightDislocationSegment

---

# model::StraightDislocationSegment



 [More...](#detailed-description)


`#include <StraightDislocationSegment.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[StraightDislocationSegment](Classes/classmodel_1_1_straight_dislocation_segment.md#function-straightdislocationsegment)**(const [PolycrystallineMaterialBase](Classes/structmodel_1_1_polycrystalline_material_base.md) & mat, const VectorDim & _P0, const VectorDim & _P1, const VectorDim & _b, const double & _length, const VectorDim & _t, const double & EwaldLength_in) |
| void | **[updateGeometry](Classes/classmodel_1_1_straight_dislocation_segment.md#function-updategeometry)**() |
| MatrixDim | **[nonSymmStress](Classes/classmodel_1_1_straight_dislocation_segment.md#function-nonsymmstress)**(const VectorDim & x) const |
| MatrixDim | **[stress](Classes/classmodel_1_1_straight_dislocation_segment.md#function-stress)**(const VectorDim & x) const |
| VectorDim | **[displacement](Classes/classmodel_1_1_straight_dislocation_segment.md#function-displacement)**(const VectorDim & x) const |
| double | **[elasticInteractionEnergy](Classes/classmodel_1_1_straight_dislocation_segment.md#function-elasticinteractionenergy)**(const VectorDim & xA, const VectorDim & tA, const VectorDim & bA) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [PolycrystallineMaterialBase](Classes/structmodel_1_1_polycrystalline_material_base.md) & | **[material](Classes/classmodel_1_1_straight_dislocation_segment.md#variable-material)**  |
| const VectorDim & | **[P0](Classes/classmodel_1_1_straight_dislocation_segment.md#variable-p0)**  |
| const VectorDim & | **[P1](Classes/classmodel_1_1_straight_dislocation_segment.md#variable-p1)**  |
| const VectorDim & | **[b](Classes/classmodel_1_1_straight_dislocation_segment.md#variable-b)**  |
| const double & | **[length](Classes/classmodel_1_1_straight_dislocation_segment.md#variable-length)**  |
| const VectorDim & | **[t](Classes/classmodel_1_1_straight_dislocation_segment.md#variable-t)**  |
| const double & | **[EwaldLength](Classes/classmodel_1_1_straight_dislocation_segment.md#variable-ewaldlength)**  |

## Detailed Description

```cpp
template <int dim>
class model::StraightDislocationSegment;
```

## Public Functions Documentation

### function StraightDislocationSegment

```cpp
StraightDislocationSegment(
    const PolycrystallineMaterialBase & mat,
    const VectorDim & _P0,
    const VectorDim & _P1,
    const VectorDim & _b,
    const double & _length,
    const VectorDim & _t,
    const double & EwaldLength_in
)
```


_P0starting point of the segment 

_P0ending point of the segment 

_bBurgers vector of the segment


### function updateGeometry

```cpp
void updateGeometry()
```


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


### function elasticInteractionEnergy

```cpp
double elasticInteractionEnergy(
    const VectorDim & xA,
    const VectorDim & tA,
    const VectorDim & bA
) const
```


## Public Attributes Documentation

### variable material

```cpp
const PolycrystallineMaterialBase & material;
```


### variable P0

```cpp
const VectorDim & P0;
```


### variable P1

```cpp
const VectorDim & P1;
```


### variable b

```cpp
const VectorDim & b;
```


### variable length

```cpp
const double & length;
```


### variable t

```cpp
const VectorDim & t;
```


### variable EwaldLength

```cpp
const double & EwaldLength;
```


-------------------------------

Updated on 2026-07-23 at 17:34:06 +0000