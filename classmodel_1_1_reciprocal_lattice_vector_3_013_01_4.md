---

![Diagram](images/classmodel_1_1_reciprocal_lattice_vector_3_013_01_4__inherit__graph.jpg)
title: model::ReciprocalLatticeVector< 3 >

---

# model::ReciprocalLatticeVector< 3 >






`#include <ReciprocalLatticeVector.h>`

Inherits from [model::ReciprocalLatticeVectorBase< 3 >](classmodel_1_1_reciprocal_lattice_vector_base), Eigen::Matrix< LatticeCore< dim >::IntScalarType, dim, 1 >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [LatticeCore](structmodel_1_1_lattice_core)< 3 >::[VectorDimD](classmodel_1_1_reciprocal_lattice_vector_3_013_01_4#typedef-vectordimd) | **[VectorDimD](classmodel_1_1_reciprocal_lattice_vector_3_013_01_4#typedef-vectordimd)**  |
| typedef [LatticeCore](structmodel_1_1_lattice_core)< 3 >::[MatrixDimD](classmodel_1_1_reciprocal_lattice_vector_3_013_01_4#typedef-matrixdimd) | **[MatrixDimD](classmodel_1_1_reciprocal_lattice_vector_3_013_01_4#typedef-matrixdimd)**  |
| typedef [LatticeCore](structmodel_1_1_lattice_core)< 3 >::[VectorDimI](classmodel_1_1_reciprocal_lattice_vector_3_013_01_4#typedef-vectordimi) | **[VectorDimI](classmodel_1_1_reciprocal_lattice_vector_3_013_01_4#typedef-vectordimi)**  |
| typedef [LatticeCore](structmodel_1_1_lattice_core)< 3 >::[MatrixDimI](classmodel_1_1_reciprocal_lattice_vector_3_013_01_4#typedef-matrixdimi) | **[MatrixDimI](classmodel_1_1_reciprocal_lattice_vector_3_013_01_4#typedef-matrixdimi)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[ReciprocalLatticeVector](classmodel_1_1_reciprocal_lattice_vector_3_013_01_4#function-reciprocallatticevector)**(const [Lattice](classmodel_1_1_lattice)< 3 > & lat) |
| | **[ReciprocalLatticeVector](classmodel_1_1_reciprocal_lattice_vector_3_013_01_4#function-reciprocallatticevector)**(const [VectorDimD](classmodel_1_1_reciprocal_lattice_vector_3_013_01_4#typedef-vectordimd) & d, const [Lattice](classmodel_1_1_lattice)< 3 > & lat) |
| template <typename OtherDerived \> <br>| **[ReciprocalLatticeVector](classmodel_1_1_reciprocal_lattice_vector_3_013_01_4#function-reciprocallatticevector)**(const Eigen::MatrixBase< OtherDerived > & other, const [Lattice](classmodel_1_1_lattice)< 3 > & lat) |
| [LatticeDirection](structmodel_1_1_lattice_direction)< 3 > | **[cross](classmodel_1_1_reciprocal_lattice_vector_3_013_01_4#function-cross)**(const [ReciprocalLatticeVectorBase](classmodel_1_1_reciprocal_lattice_vector_base)< 3 > & other) const |

## Additional inherited members

**Public Types inherited from [model::ReciprocalLatticeVectorBase< 3 >](classmodel_1_1_reciprocal_lattice_vector_base)**

|                | Name           |
| -------------- | -------------- |
| typedef [LatticeCore](structmodel_1_1_lattice_core)< dim >::[IntScalarType](classmodel_1_1_reciprocal_lattice_vector_base#typedef-intscalartype) | **[IntScalarType](classmodel_1_1_reciprocal_lattice_vector_base#typedef-intscalartype)**  |

**Public Functions inherited from [model::ReciprocalLatticeVectorBase< 3 >](classmodel_1_1_reciprocal_lattice_vector_base)**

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

**Public Attributes inherited from [model::ReciprocalLatticeVectorBase< 3 >](classmodel_1_1_reciprocal_lattice_vector_base)**

|                | Name           |
| -------------- | -------------- |
| const [Lattice](classmodel_1_1_lattice)< dim > & | **[lattice](classmodel_1_1_reciprocal_lattice_vector_base#variable-lattice)**  |


## Public Types Documentation

### typedef VectorDimD

```cpp
typedef LatticeCore<3>::VectorDimD model::ReciprocalLatticeVector< 3 >::VectorDimD;
```


### typedef MatrixDimD

```cpp
typedef LatticeCore<3>::MatrixDimD model::ReciprocalLatticeVector< 3 >::MatrixDimD;
```


### typedef VectorDimI

```cpp
typedef LatticeCore<3>::VectorDimI model::ReciprocalLatticeVector< 3 >::VectorDimI;
```


### typedef MatrixDimI

```cpp
typedef LatticeCore<3>::MatrixDimI model::ReciprocalLatticeVector< 3 >::MatrixDimI;
```


## Public Functions Documentation

### function ReciprocalLatticeVector

```cpp
ReciprocalLatticeVector(
    const Lattice< 3 > & lat
)
```


dvector in real space Constructs *this by mapping d to the lattice


### function ReciprocalLatticeVector

```cpp
ReciprocalLatticeVector(
    const VectorDimD & d,
    const Lattice< 3 > & lat
)
```


dvector in real space Constructs *this by mapping d to the lattice


### function ReciprocalLatticeVector

```cpp
template <typename OtherDerived >
inline ReciprocalLatticeVector(
    const Eigen::MatrixBase< OtherDerived > & other,
    const Lattice< 3 > & lat
)
```


dvector in real space Constructs *this by mapping d to the lattice


### function cross

```cpp
LatticeDirection< 3 > cross(
    const ReciprocalLatticeVectorBase< 3 > & other
) const
```


-------------------------------

Updated on 2026-08-28 at 15:30:37 +0000
