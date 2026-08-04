---

![Diagram](images/classmodel_1_1_straight_dislocation_segment__coll__graph.jpg)
title: model::StraightDislocationSegment

---

# model::StraightDislocationSegment



 [More...](#detailed-description)


`#include <StraightDislocationSegment.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[StraightDislocationSegment](classmodel_1_1_straight_dislocation_segment#function-straightdislocationsegment)**(const [PolycrystallineMaterialBase](structmodel_1_1_polycrystalline_material_base) & mat, const VectorDim & _P0, const VectorDim & _P1, const VectorDim & _b, const double & _length, const VectorDim & _t, const double & EwaldLength_in) |
| void | **[updateGeometry](classmodel_1_1_straight_dislocation_segment#function-updategeometry)**() |
| MatrixDim | **[nonSymmStress](classmodel_1_1_straight_dislocation_segment#function-nonsymmstress)**(const VectorDim & x) const |
| MatrixDim | **[stress](classmodel_1_1_straight_dislocation_segment#function-stress)**(const VectorDim & x) const |
| VectorDim | **[displacement](classmodel_1_1_straight_dislocation_segment#function-displacement)**(const VectorDim & x) const |
| double | **[elasticInteractionEnergy](classmodel_1_1_straight_dislocation_segment#function-elasticinteractionenergy)**(const VectorDim & xA, const VectorDim & tA, const VectorDim & bA) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [PolycrystallineMaterialBase](structmodel_1_1_polycrystalline_material_base) & | **[material](classmodel_1_1_straight_dislocation_segment#variable-material)**  |
| const VectorDim & | **[P0](classmodel_1_1_straight_dislocation_segment#variable-p0)**  |
| const VectorDim & | **[P1](classmodel_1_1_straight_dislocation_segment#variable-p1)**  |
| const VectorDim & | **[b](classmodel_1_1_straight_dislocation_segment#variable-b)**  |
| const double & | **[length](classmodel_1_1_straight_dislocation_segment#variable-length)**  |
| const VectorDim & | **[t](classmodel_1_1_straight_dislocation_segment#variable-t)**  |
| const double & | **[EwaldLength](classmodel_1_1_straight_dislocation_segment#variable-ewaldlength)**  |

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

Updated on 2026-08-04 at 19:38:12 +0000
