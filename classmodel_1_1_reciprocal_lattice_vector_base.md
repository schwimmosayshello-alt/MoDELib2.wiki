---
title: model::ReciprocalLatticeVectorBase

---

# model::ReciprocalLatticeVectorBase



 [More...](#detailed-description)


`#include <ReciprocalLatticeVector.h>`

Inherits from Eigen::Matrix< LatticeCore< dim >::IntScalarType, dim, 1 >

Inherited by [model::ReciprocalLatticeVector< dim >](Classes/classmodel_1_1_reciprocal_lattice_vector.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [LatticeCore](Classes/structmodel_1_1_lattice_core.md)< dim >::[IntScalarType](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#typedef-intscalartype) | **[IntScalarType](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#typedef-intscalartype)**  |
| typedef [LatticeCore](Classes/structmodel_1_1_lattice_core.md)< dim >::[VectorDimD](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#typedef-vectordimd) | **[VectorDimD](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#typedef-vectordimd)**  |
| typedef [LatticeCore](Classes/structmodel_1_1_lattice_core.md)< dim >::[MatrixDimD](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#typedef-matrixdimd) | **[MatrixDimD](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#typedef-matrixdimd)**  |
| typedef [LatticeCore](Classes/structmodel_1_1_lattice_core.md)< dim >::[VectorDimI](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#typedef-vectordimi) | **[VectorDimI](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#typedef-vectordimi)**  |
| typedef [LatticeCore](Classes/structmodel_1_1_lattice_core.md)< dim >::[MatrixDimI](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#typedef-matrixdimi) | **[MatrixDimI](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#typedef-matrixdimi)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[ReciprocalLatticeVectorBase](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#function-reciprocallatticevectorbase)**(const [Lattice](Classes/classmodel_1_1_lattice.md)< dim > & lat) |
| | **[ReciprocalLatticeVectorBase](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#function-reciprocallatticevectorbase)**(const [VectorDimD](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#typedef-vectordimd) & d, const [Lattice](Classes/classmodel_1_1_lattice.md)< dim > & lat) |
| template <typename OtherDerived \> <br>| **[ReciprocalLatticeVectorBase](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#function-reciprocallatticevectorbase)**(const Eigen::MatrixBase< OtherDerived > & other, const [Lattice](Classes/classmodel_1_1_lattice.md)< dim > & lat) |
| | **[ReciprocalLatticeVectorBase](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#function-reciprocallatticevectorbase)**(const [ReciprocalLatticeVectorBase](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md)< dim > & other) =default |
| | **[ReciprocalLatticeVectorBase](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#function-reciprocallatticevectorbase)**([ReciprocalLatticeVectorBase](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md)< dim > && other) =default |
| [ReciprocalLatticeVectorBase](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md)< dim > & | **[operator=](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#function-operator=)**(const [ReciprocalLatticeVectorBase](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md)< dim > & other) |
| [ReciprocalLatticeVectorBase](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md)< dim > & | **[operator=](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#function-operator=)**([ReciprocalLatticeVectorBase](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md)< dim > && other) |
| [ReciprocalLatticeVectorBase](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md)< dim > | **[operator+](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#function-operator+)**(const [ReciprocalLatticeVectorBase](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md)< dim > & other) const |
| [ReciprocalLatticeVectorBase](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md)< dim > & | **[operator+=](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#function-operator+=)**(const [ReciprocalLatticeVectorBase](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md)< dim > & other) |
| [ReciprocalLatticeVectorBase](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md)< dim > | **[operator-](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#function-operator-)**(const [ReciprocalLatticeVectorBase](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md)< dim > & other) const |
| [ReciprocalLatticeVectorBase](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md)< dim > & | **[operator-=](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#function-operator-=)**(const [ReciprocalLatticeVectorBase](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md)< dim > & other) |
| [ReciprocalLatticeVectorBase](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md)< dim > | **[operator*](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#function-operator*)**(const [IntScalarType](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#typedef-intscalartype) & scalar) const |
| [IntScalarType](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#typedef-intscalartype) | **[dot](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#function-dot)**(const [LatticeVector](Classes/classmodel_1_1_lattice_vector.md)< dim > & other) const |
| [VectorDimD](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#typedef-vectordimd) | **[cartesian](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#function-cartesian)**() const |
| double | **[planeSpacing](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#function-planespacing)**() const |
| [VectorDimD](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#typedef-vectordimd) | **[interplaneVector](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#function-interplanevector)**() const |
| [IntScalarType](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#typedef-intscalartype) | **[closestPlaneIndexOfPoint](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#function-closestplaneindexofpoint)**(const [VectorDimD](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#typedef-vectordimd) & P) const |
| [IntScalarType](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#typedef-intscalartype) | **[planeIndexOfPoint](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#function-planeindexofpoint)**(const [VectorDimD](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#typedef-vectordimd) & P) const |
| [IntScalarType](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#typedef-intscalartype) | **[planeIndexOfPoint](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#function-planeindexofpoint)**(const [LatticeVector](Classes/classmodel_1_1_lattice_vector.md)< dim > & P) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [Lattice](Classes/classmodel_1_1_lattice.md)< dim > & | **[lattice](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#variable-lattice)**  |

## Detailed Description

```cpp
template <int dim>
class model::ReciprocalLatticeVectorBase;
```

## Public Types Documentation

### typedef IntScalarType

```cpp
typedef LatticeCore<dim>::IntScalarType model::ReciprocalLatticeVectorBase< dim >::IntScalarType;
```


### typedef VectorDimD

```cpp
typedef LatticeCore<dim>::VectorDimD model::ReciprocalLatticeVectorBase< dim >::VectorDimD;
```


### typedef MatrixDimD

```cpp
typedef LatticeCore<dim>::MatrixDimD model::ReciprocalLatticeVectorBase< dim >::MatrixDimD;
```


### typedef VectorDimI

```cpp
typedef LatticeCore<dim>::VectorDimI model::ReciprocalLatticeVectorBase< dim >::VectorDimI;
```


### typedef MatrixDimI

```cpp
typedef LatticeCore<dim>::MatrixDimI model::ReciprocalLatticeVectorBase< dim >::MatrixDimI;
```


## Public Functions Documentation

### function ReciprocalLatticeVectorBase

```cpp
ReciprocalLatticeVectorBase(
    const Lattice< dim > & lat
)
```


dvector in real space Constructs *this by mapping d to the lattice


### function ReciprocalLatticeVectorBase

```cpp
ReciprocalLatticeVectorBase(
    const VectorDimD & d,
    const Lattice< dim > & lat
)
```


dvector in real space Constructs *this by mapping d to the lattice


### function ReciprocalLatticeVectorBase

```cpp
template <typename OtherDerived >
inline ReciprocalLatticeVectorBase(
    const Eigen::MatrixBase< OtherDerived > & other,
    const Lattice< dim > & lat
)
```


dvector in real space Constructs *this by mapping d to the lattice


### function ReciprocalLatticeVectorBase

```cpp
ReciprocalLatticeVectorBase(
    const ReciprocalLatticeVectorBase< dim > & other
) =default
```


### function ReciprocalLatticeVectorBase

```cpp
ReciprocalLatticeVectorBase(
    ReciprocalLatticeVectorBase< dim > && other
) =default
```


### function operator=

```cpp
ReciprocalLatticeVectorBase< dim > & operator=(
    const ReciprocalLatticeVectorBase< dim > & other
)
```


### function operator=

```cpp
ReciprocalLatticeVectorBase< dim > & operator=(
    ReciprocalLatticeVectorBase< dim > && other
)
```


### function operator+

```cpp
ReciprocalLatticeVectorBase< dim > operator+(
    const ReciprocalLatticeVectorBase< dim > & other
) const
```


### function operator+=

```cpp
ReciprocalLatticeVectorBase< dim > & operator+=(
    const ReciprocalLatticeVectorBase< dim > & other
)
```


### function operator-

```cpp
ReciprocalLatticeVectorBase< dim > operator-(
    const ReciprocalLatticeVectorBase< dim > & other
) const
```


### function operator-=

```cpp
ReciprocalLatticeVectorBase< dim > & operator-=(
    const ReciprocalLatticeVectorBase< dim > & other
)
```


### function operator*

```cpp
ReciprocalLatticeVectorBase< dim > operator*(
    const IntScalarType & scalar
) const
```


### function dot

```cpp
IntScalarType dot(
    const LatticeVector< dim > & other
) const
```


### function cartesian

```cpp
VectorDimD cartesian() const
```


### function planeSpacing

```cpp
double planeSpacing() const
```


### function interplaneVector

```cpp
VectorDimD interplaneVector() const
```


### function closestPlaneIndexOfPoint

```cpp
IntScalarType closestPlaneIndexOfPoint(
    const VectorDimD & P
) const
```


### function planeIndexOfPoint

```cpp
IntScalarType planeIndexOfPoint(
    const VectorDimD & P
) const
```


### function planeIndexOfPoint

```cpp
IntScalarType planeIndexOfPoint(
    const LatticeVector< dim > & P
) const
```


## Public Attributes Documentation

### variable lattice

```cpp
const Lattice< dim > & lattice;
```


-------------------------------

Updated on 2026-07-23 at 17:57:58 +0000