---

![Diagram](images/structmodel_1_1_lattice_plane_key__coll__graph.jpg)
title: model::LatticePlaneKey

---

# model::LatticePlaneKey



 [More...](#detailed-description)


`#include <LatticePlane.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef long int | **[LongIntType](structmodel_1_1_lattice_plane_key#typedef-longinttype)**  |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDimD](structmodel_1_1_lattice_plane_key#typedef-vectordimd)**  |
| typedef Eigen::Matrix< [LongIntType](structmodel_1_1_lattice_plane_key#typedef-longinttype), dim, 1 > | **[VectorDimI](structmodel_1_1_lattice_plane_key#typedef-vectordimi)**  |
| typedef std::array< [LongIntType](structmodel_1_1_lattice_plane_key#typedef-longinttype), dim+2 > | **[ArrayType](structmodel_1_1_lattice_plane_key#typedef-arraytype)**  |
| typedef long int | **[LongIntType](structmodel_1_1_lattice_plane_key#typedef-longinttype)**  |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDimD](structmodel_1_1_lattice_plane_key#typedef-vectordimd)**  |
| typedef Eigen::Matrix< [LongIntType](structmodel_1_1_lattice_plane_key#typedef-longinttype), dim, 1 > | **[VectorDimI](structmodel_1_1_lattice_plane_key#typedef-vectordimi)**  |
| typedef std::array< [LongIntType](structmodel_1_1_lattice_plane_key#typedef-longinttype), dim+2 > | **[ArrayType](structmodel_1_1_lattice_plane_key#typedef-arraytype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [ArrayType](structmodel_1_1_lattice_plane_key#typedef-arraytype) | **[hr2array](structmodel_1_1_lattice_plane_key#function-hr2array)**(const [VectorDimI](structmodel_1_1_lattice_plane_key#typedef-vectordimi) & r, const [LongIntType](structmodel_1_1_lattice_plane_key#typedef-longinttype) & h, const [LongIntType](structmodel_1_1_lattice_plane_key#typedef-longinttype) & latticeID) |
| int | **[sgn](structmodel_1_1_lattice_plane_key#function-sgn)**(const [LongIntType](structmodel_1_1_lattice_plane_key#typedef-longinttype) & val) |
| [ArrayType](structmodel_1_1_lattice_plane_key#typedef-arraytype) | **[correct_h_sign](structmodel_1_1_lattice_plane_key#function-correct-h-sign)**([VectorDimI](structmodel_1_1_lattice_plane_key#typedef-vectordimi) r, [LongIntType](structmodel_1_1_lattice_plane_key#typedef-longinttype) h, const [LongIntType](structmodel_1_1_lattice_plane_key#typedef-longinttype) & latticeID) |
| [ArrayType](structmodel_1_1_lattice_plane_key#typedef-arraytype) | **[hr2array](structmodel_1_1_lattice_plane_key#function-hr2array)**(const [VectorDimI](structmodel_1_1_lattice_plane_key#typedef-vectordimi) & r, const [LongIntType](structmodel_1_1_lattice_plane_key#typedef-longinttype) & h, const [LongIntType](structmodel_1_1_lattice_plane_key#typedef-longinttype) & latticeID) |
| int | **[sgn](structmodel_1_1_lattice_plane_key#function-sgn)**(const [LongIntType](structmodel_1_1_lattice_plane_key#typedef-longinttype) & val) |
| [ArrayType](structmodel_1_1_lattice_plane_key#typedef-arraytype) | **[correct_h_sign](structmodel_1_1_lattice_plane_key#function-correct-h-sign)**([VectorDimI](structmodel_1_1_lattice_plane_key#typedef-vectordimi) r, [LongIntType](structmodel_1_1_lattice_plane_key#typedef-longinttype) h, const [LongIntType](structmodel_1_1_lattice_plane_key#typedef-longinttype) & latticeID) |
| | **[LatticePlaneKey](structmodel_1_1_lattice_plane_key#function-latticeplanekey)**(const [VectorDimI](structmodel_1_1_lattice_plane_key#typedef-vectordimi) & r, const [LongIntType](structmodel_1_1_lattice_plane_key#typedef-longinttype) & h, const [LongIntType](structmodel_1_1_lattice_plane_key#typedef-longinttype) & latticeID) |
| | **[LatticePlaneKey](structmodel_1_1_lattice_plane_key#function-latticeplanekey)**(const [VectorDimD](structmodel_1_1_lattice_plane_key#typedef-vectordimd) & P, const [ReciprocalLatticeDirection](structmodel_1_1_reciprocal_lattice_direction)< dim > & r) |
| | **[LatticePlaneKey](structmodel_1_1_lattice_plane_key#function-latticeplanekey)**(const [LatticeVector](classmodel_1_1_lattice_vector)< dim > & L, const [ReciprocalLatticeDirection](structmodel_1_1_reciprocal_lattice_direction)< dim > & r) |
| | **[LatticePlaneKey](structmodel_1_1_lattice_plane_key#function-latticeplanekey)**(const long int & hin, const [ReciprocalLatticeDirection](structmodel_1_1_reciprocal_lattice_direction)< dim > & r) |
| [VectorDimI](structmodel_1_1_lattice_plane_key#typedef-vectordimi) | **[reciprocalDirectionComponents](structmodel_1_1_lattice_plane_key#function-reciprocaldirectioncomponents)**() const |
| const [LongIntType](structmodel_1_1_lattice_plane_key#typedef-longinttype) & | **[planeIndex](structmodel_1_1_lattice_plane_key#function-planeindex)**() const |
| const [LongIntType](structmodel_1_1_lattice_plane_key#typedef-longinttype) & | **[latticeID](structmodel_1_1_lattice_plane_key#function-latticeid)**() const |
| bool | **[operator<](structmodel_1_1_lattice_plane_key#function-operator<)**(const [LatticePlaneKey](structmodel_1_1_lattice_plane_key)< dim > & other) const |
| | **[LatticePlaneKey](structmodel_1_1_lattice_plane_key#function-latticeplanekey)**(const [VectorDimI](structmodel_1_1_lattice_plane_key#typedef-vectordimi) & r, const [LongIntType](structmodel_1_1_lattice_plane_key#typedef-longinttype) & h, const [LongIntType](structmodel_1_1_lattice_plane_key#typedef-longinttype) & latticeID) |
| | **[LatticePlaneKey](structmodel_1_1_lattice_plane_key#function-latticeplanekey)**(const [VectorDimD](structmodel_1_1_lattice_plane_key#typedef-vectordimd) & P, const [ReciprocalLatticeDirection](structmodel_1_1_reciprocal_lattice_direction)< dim > & r) |
| | **[LatticePlaneKey](structmodel_1_1_lattice_plane_key#function-latticeplanekey)**(const [LatticeVector](classmodel_1_1_lattice_vector)< dim > & L, const [ReciprocalLatticeDirection](structmodel_1_1_reciprocal_lattice_direction)< dim > & r) |
| | **[LatticePlaneKey](structmodel_1_1_lattice_plane_key#function-latticeplanekey)**(const long int & hin, const [ReciprocalLatticeDirection](structmodel_1_1_reciprocal_lattice_direction)< dim > & r) |
| Eigen::Map< const [VectorDimI](structmodel_1_1_lattice_plane_key#typedef-vectordimi) > | **[reciprocalDirectionComponents](structmodel_1_1_lattice_plane_key#function-reciprocaldirectioncomponents)**() const |
| const [LongIntType](structmodel_1_1_lattice_plane_key#typedef-longinttype) & | **[planeIndex](structmodel_1_1_lattice_plane_key#function-planeindex)**() const |
| const [LongIntType](structmodel_1_1_lattice_plane_key#typedef-longinttype) & | **[latticeID](structmodel_1_1_lattice_plane_key#function-latticeid)**() const |
| bool | **[operator<](structmodel_1_1_lattice_plane_key#function-operator<)**(const [LatticePlaneKey](structmodel_1_1_lattice_plane_key)< dim > & other) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [ArrayType](structmodel_1_1_lattice_plane_key#typedef-arraytype) | **[array](structmodel_1_1_lattice_plane_key#variable-array)**  |

## Friends

|                | Name           |
| -------------- | -------------- |
| T & | **[operator<<](structmodel_1_1_lattice_plane_key#friend-operator<<)**(T & os, const [LatticePlaneKey](structmodel_1_1_lattice_plane_key)< dim > & key)  |
| T & | **[operator<<](structmodel_1_1_lattice_plane_key#friend-operator<<)**(T & os, const [LatticePlaneKey](structmodel_1_1_lattice_plane_key)< dim > & key)  |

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

Updated on 2026-08-12 at 16:12:46 +0000
