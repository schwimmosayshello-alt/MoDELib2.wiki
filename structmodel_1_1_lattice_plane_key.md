---
title: model::LatticePlaneKey

---

# model::LatticePlaneKey



 [More...](#detailed-description)


`#include <LatticePlane.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef long int | **[LongIntType](Classes/structmodel_1_1_lattice_plane_key.md#typedef-longinttype)**  |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDimD](Classes/structmodel_1_1_lattice_plane_key.md#typedef-vectordimd)**  |
| typedef Eigen::Matrix< [LongIntType](Classes/structmodel_1_1_lattice_plane_key.md#typedef-longinttype), dim, 1 > | **[VectorDimI](Classes/structmodel_1_1_lattice_plane_key.md#typedef-vectordimi)**  |
| typedef std::array< [LongIntType](Classes/structmodel_1_1_lattice_plane_key.md#typedef-longinttype), dim+2 > | **[ArrayType](Classes/structmodel_1_1_lattice_plane_key.md#typedef-arraytype)**  |
| typedef long int | **[LongIntType](Classes/structmodel_1_1_lattice_plane_key.md#typedef-longinttype)**  |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDimD](Classes/structmodel_1_1_lattice_plane_key.md#typedef-vectordimd)**  |
| typedef Eigen::Matrix< [LongIntType](Classes/structmodel_1_1_lattice_plane_key.md#typedef-longinttype), dim, 1 > | **[VectorDimI](Classes/structmodel_1_1_lattice_plane_key.md#typedef-vectordimi)**  |
| typedef std::array< [LongIntType](Classes/structmodel_1_1_lattice_plane_key.md#typedef-longinttype), dim+2 > | **[ArrayType](Classes/structmodel_1_1_lattice_plane_key.md#typedef-arraytype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [ArrayType](Classes/structmodel_1_1_lattice_plane_key.md#typedef-arraytype) | **[hr2array](Classes/structmodel_1_1_lattice_plane_key.md#function-hr2array)**(const [VectorDimI](Classes/structmodel_1_1_lattice_plane_key.md#typedef-vectordimi) & r, const [LongIntType](Classes/structmodel_1_1_lattice_plane_key.md#typedef-longinttype) & h, const [LongIntType](Classes/structmodel_1_1_lattice_plane_key.md#typedef-longinttype) & latticeID) |
| int | **[sgn](Classes/structmodel_1_1_lattice_plane_key.md#function-sgn)**(const [LongIntType](Classes/structmodel_1_1_lattice_plane_key.md#typedef-longinttype) & val) |
| [ArrayType](Classes/structmodel_1_1_lattice_plane_key.md#typedef-arraytype) | **[correct_h_sign](Classes/structmodel_1_1_lattice_plane_key.md#function-correct-h-sign)**([VectorDimI](Classes/structmodel_1_1_lattice_plane_key.md#typedef-vectordimi) r, [LongIntType](Classes/structmodel_1_1_lattice_plane_key.md#typedef-longinttype) h, const [LongIntType](Classes/structmodel_1_1_lattice_plane_key.md#typedef-longinttype) & latticeID) |
| [ArrayType](Classes/structmodel_1_1_lattice_plane_key.md#typedef-arraytype) | **[hr2array](Classes/structmodel_1_1_lattice_plane_key.md#function-hr2array)**(const [VectorDimI](Classes/structmodel_1_1_lattice_plane_key.md#typedef-vectordimi) & r, const [LongIntType](Classes/structmodel_1_1_lattice_plane_key.md#typedef-longinttype) & h, const [LongIntType](Classes/structmodel_1_1_lattice_plane_key.md#typedef-longinttype) & latticeID) |
| int | **[sgn](Classes/structmodel_1_1_lattice_plane_key.md#function-sgn)**(const [LongIntType](Classes/structmodel_1_1_lattice_plane_key.md#typedef-longinttype) & val) |
| [ArrayType](Classes/structmodel_1_1_lattice_plane_key.md#typedef-arraytype) | **[correct_h_sign](Classes/structmodel_1_1_lattice_plane_key.md#function-correct-h-sign)**([VectorDimI](Classes/structmodel_1_1_lattice_plane_key.md#typedef-vectordimi) r, [LongIntType](Classes/structmodel_1_1_lattice_plane_key.md#typedef-longinttype) h, const [LongIntType](Classes/structmodel_1_1_lattice_plane_key.md#typedef-longinttype) & latticeID) |
| | **[LatticePlaneKey](Classes/structmodel_1_1_lattice_plane_key.md#function-latticeplanekey)**(const [VectorDimI](Classes/structmodel_1_1_lattice_plane_key.md#typedef-vectordimi) & r, const [LongIntType](Classes/structmodel_1_1_lattice_plane_key.md#typedef-longinttype) & h, const [LongIntType](Classes/structmodel_1_1_lattice_plane_key.md#typedef-longinttype) & latticeID) |
| | **[LatticePlaneKey](Classes/structmodel_1_1_lattice_plane_key.md#function-latticeplanekey)**(const [VectorDimD](Classes/structmodel_1_1_lattice_plane_key.md#typedef-vectordimd) & P, const [ReciprocalLatticeDirection](Classes/structmodel_1_1_reciprocal_lattice_direction.md)< dim > & r) |
| | **[LatticePlaneKey](Classes/structmodel_1_1_lattice_plane_key.md#function-latticeplanekey)**(const [LatticeVector](Classes/classmodel_1_1_lattice_vector.md)< dim > & L, const [ReciprocalLatticeDirection](Classes/structmodel_1_1_reciprocal_lattice_direction.md)< dim > & r) |
| | **[LatticePlaneKey](Classes/structmodel_1_1_lattice_plane_key.md#function-latticeplanekey)**(const long int & hin, const [ReciprocalLatticeDirection](Classes/structmodel_1_1_reciprocal_lattice_direction.md)< dim > & r) |
| [VectorDimI](Classes/structmodel_1_1_lattice_plane_key.md#typedef-vectordimi) | **[reciprocalDirectionComponents](Classes/structmodel_1_1_lattice_plane_key.md#function-reciprocaldirectioncomponents)**() const |
| const [LongIntType](Classes/structmodel_1_1_lattice_plane_key.md#typedef-longinttype) & | **[planeIndex](Classes/structmodel_1_1_lattice_plane_key.md#function-planeindex)**() const |
| const [LongIntType](Classes/structmodel_1_1_lattice_plane_key.md#typedef-longinttype) & | **[latticeID](Classes/structmodel_1_1_lattice_plane_key.md#function-latticeid)**() const |
| bool | **[operator<](Classes/structmodel_1_1_lattice_plane_key.md#function-operator<)**(const [LatticePlaneKey](Classes/structmodel_1_1_lattice_plane_key.md)< dim > & other) const |
| | **[LatticePlaneKey](Classes/structmodel_1_1_lattice_plane_key.md#function-latticeplanekey)**(const [VectorDimI](Classes/structmodel_1_1_lattice_plane_key.md#typedef-vectordimi) & r, const [LongIntType](Classes/structmodel_1_1_lattice_plane_key.md#typedef-longinttype) & h, const [LongIntType](Classes/structmodel_1_1_lattice_plane_key.md#typedef-longinttype) & latticeID) |
| | **[LatticePlaneKey](Classes/structmodel_1_1_lattice_plane_key.md#function-latticeplanekey)**(const [VectorDimD](Classes/structmodel_1_1_lattice_plane_key.md#typedef-vectordimd) & P, const [ReciprocalLatticeDirection](Classes/structmodel_1_1_reciprocal_lattice_direction.md)< dim > & r) |
| | **[LatticePlaneKey](Classes/structmodel_1_1_lattice_plane_key.md#function-latticeplanekey)**(const [LatticeVector](Classes/classmodel_1_1_lattice_vector.md)< dim > & L, const [ReciprocalLatticeDirection](Classes/structmodel_1_1_reciprocal_lattice_direction.md)< dim > & r) |
| | **[LatticePlaneKey](Classes/structmodel_1_1_lattice_plane_key.md#function-latticeplanekey)**(const long int & hin, const [ReciprocalLatticeDirection](Classes/structmodel_1_1_reciprocal_lattice_direction.md)< dim > & r) |
| Eigen::Map< const [VectorDimI](Classes/structmodel_1_1_lattice_plane_key.md#typedef-vectordimi) > | **[reciprocalDirectionComponents](Classes/structmodel_1_1_lattice_plane_key.md#function-reciprocaldirectioncomponents)**() const |
| const [LongIntType](Classes/structmodel_1_1_lattice_plane_key.md#typedef-longinttype) & | **[planeIndex](Classes/structmodel_1_1_lattice_plane_key.md#function-planeindex)**() const |
| const [LongIntType](Classes/structmodel_1_1_lattice_plane_key.md#typedef-longinttype) & | **[latticeID](Classes/structmodel_1_1_lattice_plane_key.md#function-latticeid)**() const |
| bool | **[operator<](Classes/structmodel_1_1_lattice_plane_key.md#function-operator<)**(const [LatticePlaneKey](Classes/structmodel_1_1_lattice_plane_key.md)< dim > & other) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [ArrayType](Classes/structmodel_1_1_lattice_plane_key.md#typedef-arraytype) | **[array](Classes/structmodel_1_1_lattice_plane_key.md#variable-array)**  |

## Friends

|                | Name           |
| -------------- | -------------- |
| T & | **[operator<<](Classes/structmodel_1_1_lattice_plane_key.md#friend-operator<<)**(T & os, const [LatticePlaneKey](Classes/structmodel_1_1_lattice_plane_key.md)< dim > & key)  |
| T & | **[operator<<](Classes/structmodel_1_1_lattice_plane_key.md#friend-operator<<)**(T & os, const [LatticePlaneKey](Classes/structmodel_1_1_lattice_plane_key.md)< dim > & key)  |

## Detailed Description

```cpp
template <int dim>
struct model::LatticePlaneKey;
```

## Public Types Documentation

### typedef LongIntType

```cpp
typedef long int model::LatticePlaneKey< dim >::LongIntType;
```


### typedef VectorDimD

```cpp
typedef Eigen::Matrix<double,dim,1> model::LatticePlaneKey< dim >::VectorDimD;
```


### typedef VectorDimI

```cpp
typedef Eigen::Matrix<LongIntType,dim,1> model::LatticePlaneKey< dim >::VectorDimI;
```


### typedef ArrayType

```cpp
typedef std::array<LongIntType,dim+2> model::LatticePlaneKey< dim >::ArrayType;
```


### typedef LongIntType

```cpp
typedef long int model::LatticePlaneKey< dim >::LongIntType;
```


### typedef VectorDimD

```cpp
typedef Eigen::Matrix<double,dim,1> model::LatticePlaneKey< dim >::VectorDimD;
```


### typedef VectorDimI

```cpp
typedef Eigen::Matrix<LongIntType,dim,1> model::LatticePlaneKey< dim >::VectorDimI;
```


### typedef ArrayType

```cpp
typedef std::array<LongIntType,dim+2> model::LatticePlaneKey< dim >::ArrayType;
```


## Public Functions Documentation

### function hr2array

```cpp
static ArrayType hr2array(
    const VectorDimI & r,
    const LongIntType & h,
    const LongIntType & latticeID
)
```


### function sgn

```cpp
static int sgn(
    const LongIntType & val
)
```


### function correct_h_sign

```cpp
static ArrayType correct_h_sign(
    VectorDimI r,
    LongIntType h,
    const LongIntType & latticeID
)
```


### function hr2array

```cpp
static ArrayType hr2array(
    const VectorDimI & r,
    const LongIntType & h,
    const LongIntType & latticeID
)
```


### function sgn

```cpp
static int sgn(
    const LongIntType & val
)
```


### function correct_h_sign

```cpp
static ArrayType correct_h_sign(
    VectorDimI r,
    LongIntType h,
    const LongIntType & latticeID
)
```


### function LatticePlaneKey

```cpp
LatticePlaneKey(
    const VectorDimI & r,
    const LongIntType & h,
    const LongIntType & latticeID
)
```


### function LatticePlaneKey

```cpp
LatticePlaneKey(
    const VectorDimD & P,
    const ReciprocalLatticeDirection< dim > & r
)
```


### function LatticePlaneKey

```cpp
LatticePlaneKey(
    const LatticeVector< dim > & L,
    const ReciprocalLatticeDirection< dim > & r
)
```


### function LatticePlaneKey

```cpp
LatticePlaneKey(
    const long int & hin,
    const ReciprocalLatticeDirection< dim > & r
)
```


### function reciprocalDirectionComponents

```cpp
VectorDimI reciprocalDirectionComponents() const
```


### function planeIndex

```cpp
const LongIntType & planeIndex() const
```


### function latticeID

```cpp
const LongIntType & latticeID() const
```


### function operator<

```cpp
bool operator<(
    const LatticePlaneKey< dim > & other
) const
```


### function LatticePlaneKey

```cpp
LatticePlaneKey(
    const VectorDimI & r,
    const LongIntType & h,
    const LongIntType & latticeID
)
```


### function LatticePlaneKey

```cpp
LatticePlaneKey(
    const VectorDimD & P,
    const ReciprocalLatticeDirection< dim > & r
)
```


### function LatticePlaneKey

```cpp
LatticePlaneKey(
    const LatticeVector< dim > & L,
    const ReciprocalLatticeDirection< dim > & r
)
```


### function LatticePlaneKey

```cpp
LatticePlaneKey(
    const long int & hin,
    const ReciprocalLatticeDirection< dim > & r
)
```


### function reciprocalDirectionComponents

```cpp
Eigen::Map< const VectorDimI > reciprocalDirectionComponents() const
```


### function planeIndex

```cpp
const LongIntType & planeIndex() const
```


### function latticeID

```cpp
const LongIntType & latticeID() const
```


### function operator<

```cpp
bool operator<(
    const LatticePlaneKey< dim > & other
) const
```


## Public Attributes Documentation

### variable array

```cpp
const ArrayType array;
```


## Friends

### friend operator<<

```cpp
friend T & operator<<(
    T & os,

    const LatticePlaneKey< dim > & key
);
```


### friend operator<<

```cpp
friend T & operator<<(
    T & os,

    const LatticePlaneKey< dim > & key
);
```


-------------------------------

Updated on 2026-07-23 at 17:57:58 +0000