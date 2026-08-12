---

![Diagram](images/classmodel_1_1_reciprocal_lattice_vector_base__inherit__graph.jpg)
title: model::ReciprocalLatticeVectorBase

---

# model::ReciprocalLatticeVectorBase



 [More...](#detailed-description)


`#include <ReciprocalLatticeVector.h>`

Inherits from Eigen::Matrix< LatticeCore< dim >::IntScalarType, dim, 1 >

Inherited by [model::ReciprocalLatticeVector< dim >](classmodel_1_1_reciprocal_lattice_vector)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [LatticeCore](structmodel_1_1_lattice_core)< dim >::[IntScalarType](classmodel_1_1_reciprocal_lattice_vector_base#typedef-intscalartype) | **[IntScalarType](classmodel_1_1_reciprocal_lattice_vector_base#typedef-intscalartype)**  |
| typedef [LatticeCore](structmodel_1_1_lattice_core)< dim >::[VectorDimD](classmodel_1_1_reciprocal_lattice_vector_base#typedef-vectordimd) | **[VectorDimD](classmodel_1_1_reciprocal_lattice_vector_base#typedef-vectordimd)**  |
| typedef [LatticeCore](structmodel_1_1_lattice_core)< dim >::[MatrixDimD](classmodel_1_1_reciprocal_lattice_vector_base#typedef-matrixdimd) | **[MatrixDimD](classmodel_1_1_reciprocal_lattice_vector_base#typedef-matrixdimd)**  |
| typedef [LatticeCore](structmodel_1_1_lattice_core)< dim >::[VectorDimI](classmodel_1_1_reciprocal_lattice_vector_base#typedef-vectordimi) | **[VectorDimI](classmodel_1_1_reciprocal_lattice_vector_base#typedef-vectordimi)**  |
| typedef [LatticeCore](structmodel_1_1_lattice_core)< dim >::[MatrixDimI](classmodel_1_1_reciprocal_lattice_vector_base#typedef-matrixdimi) | **[MatrixDimI](classmodel_1_1_reciprocal_lattice_vector_base#typedef-matrixdimi)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[ReciprocalLatticeVectorBase](classmodel_1_1_reciprocal_lattice_vector_base#function-reciprocallatticevectorbase)**(const [Lattice](classmodel_1_1_lattice)< dim > & lat) |
| | **[ReciprocalLatticeVectorBase](classmodel_1_1_reciprocal_lattice_vector_base#function-reciprocallatticevectorbase)**(const [VectorDimD](classmodel_1_1_reciprocal_lattice_vector_base#typedef-vectordimd) & d, const [Lattice](classmodel_1_1_lattice)< dim > & lat) |
| template <typename OtherDerived \> <br>| **[ReciprocalLatticeVectorBase](classmodel_1_1_reciprocal_lattice_vector_base#function-reciprocallatticevectorbase)**(const Eigen::MatrixBase< OtherDerived > & other, const [Lattice](classmodel_1_1_lattice)< dim > & lat) |
| | **[ReciprocalLatticeVectorBase](classmodel_1_1_reciprocal_lattice_vector_base#function-reciprocallatticevectorbase)**(const [ReciprocalLatticeVectorBase](classmodel_1_1_reciprocal_lattice_vector_base)< dim > & other) =default |
| | **[ReciprocalLatticeVectorBase](classmodel_1_1_reciprocal_lattice_vector_base#function-reciprocallatticevectorbase)**([ReciprocalLatticeVectorBase](classmodel_1_1_reciprocal_lattice_vector_base)< dim > && other) =default |
| [ReciprocalLatticeVectorBase](classmodel_1_1_reciprocal_lattice_vector_base)< dim > & | **[operator=](classmodel_1_1_reciprocal_lattice_vector_base#function-operator=)**(const [ReciprocalLatticeVectorBase](classmodel_1_1_reciprocal_lattice_vector_base)< dim > & other) |
| [ReciprocalLatticeVectorBase](classmodel_1_1_reciprocal_lattice_vector_base)< dim > & | **[operator=](classmodel_1_1_reciprocal_lattice_vector_base#function-operator=)**([ReciprocalLatticeVectorBase](classmodel_1_1_reciprocal_lattice_vector_base)< dim > && other) |
| [ReciprocalLatticeVectorBase](classmodel_1_1_reciprocal_lattice_vector_base)< dim > | **[operator+](classmodel_1_1_reciprocal_lattice_vector_base#function-operator+)**(const [ReciprocalLatticeVectorBase](classmodel_1_1_reciprocal_lattice_vector_base)< dim > & other) const |
| [ReciprocalLatticeVectorBase](classmodel_1_1_reciprocal_lattice_vector_base)< dim > & | **[operator+=](classmodel_1_1_reciprocal_lattice_vector_base#function-operator+=)**(const [ReciprocalLatticeVectorBase](classmodel_1_1_reciprocal_lattice_vector_base)< dim > & other) |
| [ReciprocalLatticeVectorBase](classmodel_1_1_reciprocal_lattice_vector_base)< dim > | **[operator-](classmodel_1_1_reciprocal_lattice_vector_base#function-operator-)**(const [ReciprocalLatticeVectorBase](classmodel_1_1_reciprocal_lattice_vector_base)< dim > & other) const |
| [ReciprocalLatticeVectorBase](classmodel_1_1_reciprocal_lattice_vector_base)< dim > & | **[operator-=](classmodel_1_1_reciprocal_lattice_vector_base#function-operator-=)**(const [ReciprocalLatticeVectorBase](classmodel_1_1_reciprocal_lattice_vector_base)< dim > & other) |
| [ReciprocalLatticeVectorBase](classmodel_1_1_reciprocal_lattice_vector_base)< dim > | **[operator*](classmodel_1_1_reciprocal_lattice_vector_base#function-operator*)**(const [IntScalarType](classmodel_1_1_reciprocal_lattice_vector_base#typedef-intscalartype) & scalar) const |
| [IntScalarType](classmodel_1_1_reciprocal_lattice_vector_base#typedef-intscalartype) | **[dot](classmodel_1_1_reciprocal_lattice_vector_base#function-dot)**(const [LatticeVector](classmodel_1_1_lattice_vector)< dim > & other) const |
| [VectorDimD](classmodel_1_1_reciprocal_lattice_vector_base#typedef-vectordimd) | **[cartesian](classmodel_1_1_reciprocal_lattice_vector_base#function-cartesian)**() const |
| double | **[planeSpacing](classmodel_1_1_reciprocal_lattice_vector_base#function-planespacing)**() const |
| [VectorDimD](classmodel_1_1_reciprocal_lattice_vector_base#typedef-vectordimd) | **[interplaneVector](classmodel_1_1_reciprocal_lattice_vector_base#function-interplanevector)**() const |
| [IntScalarType](classmodel_1_1_reciprocal_lattice_vector_base#typedef-intscalartype) | **[closestPlaneIndexOfPoint](classmodel_1_1_reciprocal_lattice_vector_base#function-closestplaneindexofpoint)**(const [VectorDimD](classmodel_1_1_reciprocal_lattice_vector_base#typedef-vectordimd) & P) const |
| [IntScalarType](classmodel_1_1_reciprocal_lattice_vector_base#typedef-intscalartype) | **[planeIndexOfPoint](classmodel_1_1_reciprocal_lattice_vector_base#function-planeindexofpoint)**(const [VectorDimD](classmodel_1_1_reciprocal_lattice_vector_base#typedef-vectordimd) & P) const |
| [IntScalarType](classmodel_1_1_reciprocal_lattice_vector_base#typedef-intscalartype) | **[planeIndexOfPoint](classmodel_1_1_reciprocal_lattice_vector_base#function-planeindexofpoint)**(const [LatticeVector](classmodel_1_1_lattice_vector)< dim > & P) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [Lattice](classmodel_1_1_lattice)< dim > & | **[lattice](classmodel_1_1_reciprocal_lattice_vector_base#variable-lattice)**  |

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

Updated on 2026-08-12 at 16:21:11 +0000
