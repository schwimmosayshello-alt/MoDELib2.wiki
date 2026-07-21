---
title: model::LatticeVector< 3 >

---

# model::LatticeVector< 3 >






`#include <LatticeVector.h>`

Inherits from [model::LatticeVectorBase< 3 >](Classes/classmodel_1_1_lattice_vector_base.md), Eigen::Matrix< LatticeCore< dim >::IntScalarType, dim, 1 >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [LatticeCore](Classes/structmodel_1_1_lattice_core.md)< 3 >::[VectorDimD](Classes/classmodel_1_1_lattice_vector_3_013_01_4.md#typedef-vectordimd) | **[VectorDimD](Classes/classmodel_1_1_lattice_vector_3_013_01_4.md#typedef-vectordimd)**  |
| typedef [LatticeCore](Classes/structmodel_1_1_lattice_core.md)< 3 >::[MatrixDimD](Classes/classmodel_1_1_lattice_vector_3_013_01_4.md#typedef-matrixdimd) | **[MatrixDimD](Classes/classmodel_1_1_lattice_vector_3_013_01_4.md#typedef-matrixdimd)**  |
| typedef [LatticeCore](Classes/structmodel_1_1_lattice_core.md)< 3 >::[VectorDimI](Classes/classmodel_1_1_lattice_vector_3_013_01_4.md#typedef-vectordimi) | **[VectorDimI](Classes/classmodel_1_1_lattice_vector_3_013_01_4.md#typedef-vectordimi)**  |
| typedef [LatticeCore](Classes/structmodel_1_1_lattice_core.md)< 3 >::[MatrixDimI](Classes/classmodel_1_1_lattice_vector_3_013_01_4.md#typedef-matrixdimi) | **[MatrixDimI](Classes/classmodel_1_1_lattice_vector_3_013_01_4.md#typedef-matrixdimi)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[LatticeVector](Classes/classmodel_1_1_lattice_vector_3_013_01_4.md#function-latticevector)**(const [Lattice](Classes/classmodel_1_1_lattice.md)< 3 > & lat) |
| | **[LatticeVector](Classes/classmodel_1_1_lattice_vector_3_013_01_4.md#function-latticevector)**(const [VectorDimD](Classes/classmodel_1_1_lattice_vector_3_013_01_4.md#typedef-vectordimd) & d, const [Lattice](Classes/classmodel_1_1_lattice.md)< 3 > & lat) |
| template <typename OtherDerived \> <br>| **[LatticeVector](Classes/classmodel_1_1_lattice_vector_3_013_01_4.md#function-latticevector)**(const Eigen::MatrixBase< OtherDerived > & other, const [Lattice](Classes/classmodel_1_1_lattice.md)< 3 > & lat) |
| [ReciprocalLatticeDirection](Classes/structmodel_1_1_reciprocal_lattice_direction.md)< 3 > | **[cross](Classes/classmodel_1_1_lattice_vector_3_013_01_4.md#function-cross)**(const [LatticeVector](Classes/classmodel_1_1_lattice_vector.md)< 3 > & other) const |

## Additional inherited members

**Public Types inherited from [model::LatticeVectorBase< 3 >](Classes/classmodel_1_1_lattice_vector_base.md)**

|                | Name           |
| -------------- | -------------- |
| typedef [LatticeCore](Classes/structmodel_1_1_lattice_core.md)< dim >::[IntScalarType](Classes/classmodel_1_1_lattice_vector_base.md#typedef-intscalartype) | **[IntScalarType](Classes/classmodel_1_1_lattice_vector_base.md#typedef-intscalartype)**  |

**Public Functions inherited from [model::LatticeVectorBase< 3 >](Classes/classmodel_1_1_lattice_vector_base.md)**

|                | Name           |
| -------------- | -------------- |
| | **[LatticeVectorBase](Classes/classmodel_1_1_lattice_vector_base.md#function-latticevectorbase)**(const [Lattice](Classes/classmodel_1_1_lattice.md)< dim > & lat) |
| | **[LatticeVectorBase](Classes/classmodel_1_1_lattice_vector_base.md#function-latticevectorbase)**(const [VectorDimD](Classes/classmodel_1_1_lattice_vector_base.md#typedef-vectordimd) & d, const [Lattice](Classes/classmodel_1_1_lattice.md)< dim > & lat) |
| template <typename OtherDerived \> <br>| **[LatticeVectorBase](Classes/classmodel_1_1_lattice_vector_base.md#function-latticevectorbase)**(const Eigen::MatrixBase< OtherDerived > & other, const [Lattice](Classes/classmodel_1_1_lattice.md)< dim > & lat) |
| | **[LatticeVectorBase](Classes/classmodel_1_1_lattice_vector_base.md#function-latticevectorbase)**(const [LatticeVectorBase](Classes/classmodel_1_1_lattice_vector_base.md)< dim > & other) =default |
| | **[LatticeVectorBase](Classes/classmodel_1_1_lattice_vector_base.md#function-latticevectorbase)**([LatticeVectorBase](Classes/classmodel_1_1_lattice_vector_base.md)< dim > && other) =default |
| [LatticeVectorBase](Classes/classmodel_1_1_lattice_vector_base.md)< dim > & | **[operator=](Classes/classmodel_1_1_lattice_vector_base.md#function-operator=)**(const [LatticeVectorBase](Classes/classmodel_1_1_lattice_vector_base.md)< dim > & other) |
| [LatticeVectorBase](Classes/classmodel_1_1_lattice_vector_base.md)< dim > & | **[operator=](Classes/classmodel_1_1_lattice_vector_base.md#function-operator=)**([LatticeVectorBase](Classes/classmodel_1_1_lattice_vector_base.md)< dim > && other) |
| [LatticeVectorBase](Classes/classmodel_1_1_lattice_vector_base.md)< dim > | **[operator+](Classes/classmodel_1_1_lattice_vector_base.md#function-operator+)**(const [LatticeVectorBase](Classes/classmodel_1_1_lattice_vector_base.md)< dim > & other) const |
| [LatticeVectorBase](Classes/classmodel_1_1_lattice_vector_base.md)< dim > & | **[operator+=](Classes/classmodel_1_1_lattice_vector_base.md#function-operator+=)**(const [LatticeVectorBase](Classes/classmodel_1_1_lattice_vector_base.md)< dim > & other) |
| [LatticeVectorBase](Classes/classmodel_1_1_lattice_vector_base.md)< dim > | **[operator-](Classes/classmodel_1_1_lattice_vector_base.md#function-operator-)**(const [LatticeVectorBase](Classes/classmodel_1_1_lattice_vector_base.md)< dim > & other) const |
| [LatticeVectorBase](Classes/classmodel_1_1_lattice_vector_base.md)< dim > & | **[operator-=](Classes/classmodel_1_1_lattice_vector_base.md#function-operator-=)**(const [LatticeVectorBase](Classes/classmodel_1_1_lattice_vector_base.md)< dim > & other) |
| [LatticeVectorBase](Classes/classmodel_1_1_lattice_vector_base.md)< dim > | **[operator*](Classes/classmodel_1_1_lattice_vector_base.md#function-operator*)**(const [IntScalarType](Classes/classmodel_1_1_lattice_vector_base.md#typedef-intscalartype) & scalar) const |
| [IntScalarType](Classes/classmodel_1_1_lattice_vector_base.md#typedef-intscalartype) | **[dot](Classes/classmodel_1_1_lattice_vector_base.md#function-dot)**(const [ReciprocalLatticeVectorBase](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md)< dim > & other) const |
| [VectorDimD](Classes/classmodel_1_1_lattice_vector_base.md#typedef-vectordimd) | **[cartesian](Classes/classmodel_1_1_lattice_vector_base.md#function-cartesian)**() const |

**Public Attributes inherited from [model::LatticeVectorBase< 3 >](Classes/classmodel_1_1_lattice_vector_base.md)**

|                | Name           |
| -------------- | -------------- |
| const [Lattice](Classes/classmodel_1_1_lattice.md)< dim > & | **[lattice](Classes/classmodel_1_1_lattice_vector_base.md#variable-lattice)**  |


## Public Types Documentation

### typedef VectorDimD

```cpp
typedef LatticeCore<3>::VectorDimD model::LatticeVector< 3 >::VectorDimD;
```


### typedef MatrixDimD

```cpp
typedef LatticeCore<3>::MatrixDimD model::LatticeVector< 3 >::MatrixDimD;
```


### typedef VectorDimI

```cpp
typedef LatticeCore<3>::VectorDimI model::LatticeVector< 3 >::VectorDimI;
```


### typedef MatrixDimI

```cpp
typedef LatticeCore<3>::MatrixDimI model::LatticeVector< 3 >::MatrixDimI;
```


## Public Functions Documentation

### function LatticeVector

```cpp
LatticeVector(
    const Lattice< 3 > & lat
)
```


dvector in real space Constructs *this by mapping d to the lattice


### function LatticeVector

```cpp
LatticeVector(
    const VectorDimD & d,
    const Lattice< 3 > & lat
)
```


dvector in real space Constructs *this by mapping d to the lattice


### function LatticeVector

```cpp
template <typename OtherDerived >
inline LatticeVector(
    const Eigen::MatrixBase< OtherDerived > & other,
    const Lattice< 3 > & lat
)
```


dvector in real space Constructs *this by mapping d to the lattice


### function cross

```cpp
ReciprocalLatticeDirection< 3 > cross(
    const LatticeVector< 3 > & other
) const
```


-------------------------------

Updated on 2026-07-21 at 19:11:21 +0000