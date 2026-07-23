---
title: model::ReciprocalLatticeVector< 3 >

---

# model::ReciprocalLatticeVector< 3 >






`#include <ReciprocalLatticeVector.h>`

Inherits from [model::ReciprocalLatticeVectorBase< 3 >](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md), Eigen::Matrix< LatticeCore< dim >::IntScalarType, dim, 1 >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [LatticeCore](Classes/structmodel_1_1_lattice_core.md)< 3 >::[VectorDimD](Classes/classmodel_1_1_reciprocal_lattice_vector_3_013_01_4.md#typedef-vectordimd) | **[VectorDimD](Classes/classmodel_1_1_reciprocal_lattice_vector_3_013_01_4.md#typedef-vectordimd)**  |
| typedef [LatticeCore](Classes/structmodel_1_1_lattice_core.md)< 3 >::[MatrixDimD](Classes/classmodel_1_1_reciprocal_lattice_vector_3_013_01_4.md#typedef-matrixdimd) | **[MatrixDimD](Classes/classmodel_1_1_reciprocal_lattice_vector_3_013_01_4.md#typedef-matrixdimd)**  |
| typedef [LatticeCore](Classes/structmodel_1_1_lattice_core.md)< 3 >::[VectorDimI](Classes/classmodel_1_1_reciprocal_lattice_vector_3_013_01_4.md#typedef-vectordimi) | **[VectorDimI](Classes/classmodel_1_1_reciprocal_lattice_vector_3_013_01_4.md#typedef-vectordimi)**  |
| typedef [LatticeCore](Classes/structmodel_1_1_lattice_core.md)< 3 >::[MatrixDimI](Classes/classmodel_1_1_reciprocal_lattice_vector_3_013_01_4.md#typedef-matrixdimi) | **[MatrixDimI](Classes/classmodel_1_1_reciprocal_lattice_vector_3_013_01_4.md#typedef-matrixdimi)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[ReciprocalLatticeVector](Classes/classmodel_1_1_reciprocal_lattice_vector_3_013_01_4.md#function-reciprocallatticevector)**(const [Lattice](Classes/classmodel_1_1_lattice.md)< 3 > & lat) |
| | **[ReciprocalLatticeVector](Classes/classmodel_1_1_reciprocal_lattice_vector_3_013_01_4.md#function-reciprocallatticevector)**(const [VectorDimD](Classes/classmodel_1_1_reciprocal_lattice_vector_3_013_01_4.md#typedef-vectordimd) & d, const [Lattice](Classes/classmodel_1_1_lattice.md)< 3 > & lat) |
| template <typename OtherDerived \> <br>| **[ReciprocalLatticeVector](Classes/classmodel_1_1_reciprocal_lattice_vector_3_013_01_4.md#function-reciprocallatticevector)**(const Eigen::MatrixBase< OtherDerived > & other, const [Lattice](Classes/classmodel_1_1_lattice.md)< 3 > & lat) |
| [LatticeDirection](Classes/structmodel_1_1_lattice_direction.md)< 3 > | **[cross](Classes/classmodel_1_1_reciprocal_lattice_vector_3_013_01_4.md#function-cross)**(const [ReciprocalLatticeVectorBase](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md)< 3 > & other) const |

## Additional inherited members

**Public Types inherited from [model::ReciprocalLatticeVectorBase< 3 >](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md)**

|                | Name           |
| -------------- | -------------- |
| typedef [LatticeCore](Classes/structmodel_1_1_lattice_core.md)< dim >::[IntScalarType](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#typedef-intscalartype) | **[IntScalarType](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#typedef-intscalartype)**  |

**Public Functions inherited from [model::ReciprocalLatticeVectorBase< 3 >](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md)**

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

**Public Attributes inherited from [model::ReciprocalLatticeVectorBase< 3 >](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md)**

|                | Name           |
| -------------- | -------------- |
| const [Lattice](Classes/classmodel_1_1_lattice.md)< dim > & | **[lattice](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#variable-lattice)**  |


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

Updated on 2026-07-23 at 17:57:58 +0000