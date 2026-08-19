---

![Diagram](images/classmodel_1_1_lattice_vector_3_013_01_4__inherit__graph.jpg)
title: model::LatticeVector< 3 >

---

# model::LatticeVector< 3 >






`#include <LatticeVector.h>`

Inherits from [model::LatticeVectorBase< 3 >](classmodel_1_1_lattice_vector_base), Eigen::Matrix< LatticeCore< dim >::IntScalarType, dim, 1 >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [LatticeCore](structmodel_1_1_lattice_core)< 3 >::[VectorDimD](classmodel_1_1_lattice_vector_3_013_01_4#typedef-vectordimd) | **[VectorDimD](classmodel_1_1_lattice_vector_3_013_01_4#typedef-vectordimd)**  |
| typedef [LatticeCore](structmodel_1_1_lattice_core)< 3 >::[MatrixDimD](classmodel_1_1_lattice_vector_3_013_01_4#typedef-matrixdimd) | **[MatrixDimD](classmodel_1_1_lattice_vector_3_013_01_4#typedef-matrixdimd)**  |
| typedef [LatticeCore](structmodel_1_1_lattice_core)< 3 >::[VectorDimI](classmodel_1_1_lattice_vector_3_013_01_4#typedef-vectordimi) | **[VectorDimI](classmodel_1_1_lattice_vector_3_013_01_4#typedef-vectordimi)**  |
| typedef [LatticeCore](structmodel_1_1_lattice_core)< 3 >::[MatrixDimI](classmodel_1_1_lattice_vector_3_013_01_4#typedef-matrixdimi) | **[MatrixDimI](classmodel_1_1_lattice_vector_3_013_01_4#typedef-matrixdimi)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[LatticeVector](classmodel_1_1_lattice_vector_3_013_01_4#function-latticevector)**(const [Lattice](classmodel_1_1_lattice)< 3 > & lat) |
| | **[LatticeVector](classmodel_1_1_lattice_vector_3_013_01_4#function-latticevector)**(const [VectorDimD](classmodel_1_1_lattice_vector_3_013_01_4#typedef-vectordimd) & d, const [Lattice](classmodel_1_1_lattice)< 3 > & lat) |
| template <typename OtherDerived \> <br>| **[LatticeVector](classmodel_1_1_lattice_vector_3_013_01_4#function-latticevector)**(const Eigen::MatrixBase< OtherDerived > & other, const [Lattice](classmodel_1_1_lattice)< 3 > & lat) |
| [ReciprocalLatticeDirection](structmodel_1_1_reciprocal_lattice_direction)< 3 > | **[cross](classmodel_1_1_lattice_vector_3_013_01_4#function-cross)**(const [LatticeVector](classmodel_1_1_lattice_vector)< 3 > & other) const |

## Additional inherited members

**Public Types inherited from [model::LatticeVectorBase< 3 >](classmodel_1_1_lattice_vector_base)**

|                | Name           |
| -------------- | -------------- |
| typedef [LatticeCore](structmodel_1_1_lattice_core)< dim >::[IntScalarType](classmodel_1_1_lattice_vector_base#typedef-intscalartype) | **[IntScalarType](classmodel_1_1_lattice_vector_base#typedef-intscalartype)**  |

**Public Functions inherited from [model::LatticeVectorBase< 3 >](classmodel_1_1_lattice_vector_base)**

|                | Name           |
| -------------- | -------------- |
| | **[LatticeVectorBase](classmodel_1_1_lattice_vector_base#function-latticevectorbase)**(const [Lattice](classmodel_1_1_lattice)< dim > & lat) |
| | **[LatticeVectorBase](classmodel_1_1_lattice_vector_base#function-latticevectorbase)**(const [VectorDimD](classmodel_1_1_lattice_vector_base#typedef-vectordimd) & d, const [Lattice](classmodel_1_1_lattice)< dim > & lat) |
| template <typename OtherDerived \> <br>| **[LatticeVectorBase](classmodel_1_1_lattice_vector_base#function-latticevectorbase)**(const Eigen::MatrixBase< OtherDerived > & other, const [Lattice](classmodel_1_1_lattice)< dim > & lat) |
| | **[LatticeVectorBase](classmodel_1_1_lattice_vector_base#function-latticevectorbase)**(const [LatticeVectorBase](classmodel_1_1_lattice_vector_base)< dim > & other) =default |
| | **[LatticeVectorBase](classmodel_1_1_lattice_vector_base#function-latticevectorbase)**([LatticeVectorBase](classmodel_1_1_lattice_vector_base)< dim > && other) =default |
| [LatticeVectorBase](classmodel_1_1_lattice_vector_base)< dim > & | **[operator=](classmodel_1_1_lattice_vector_base#function-operator=)**(const [LatticeVectorBase](classmodel_1_1_lattice_vector_base)< dim > & other) |
| [LatticeVectorBase](classmodel_1_1_lattice_vector_base)< dim > & | **[operator=](classmodel_1_1_lattice_vector_base#function-operator=)**([LatticeVectorBase](classmodel_1_1_lattice_vector_base)< dim > && other) |
| [LatticeVectorBase](classmodel_1_1_lattice_vector_base)< dim > | **[operator+](classmodel_1_1_lattice_vector_base#function-operator+)**(const [LatticeVectorBase](classmodel_1_1_lattice_vector_base)< dim > & other) const |
| [LatticeVectorBase](classmodel_1_1_lattice_vector_base)< dim > & | **[operator+=](classmodel_1_1_lattice_vector_base#function-operator+=)**(const [LatticeVectorBase](classmodel_1_1_lattice_vector_base)< dim > & other) |
| [LatticeVectorBase](classmodel_1_1_lattice_vector_base)< dim > | **[operator-](classmodel_1_1_lattice_vector_base#function-operator-)**(const [LatticeVectorBase](classmodel_1_1_lattice_vector_base)< dim > & other) const |
| [LatticeVectorBase](classmodel_1_1_lattice_vector_base)< dim > & | **[operator-=](classmodel_1_1_lattice_vector_base#function-operator-=)**(const [LatticeVectorBase](classmodel_1_1_lattice_vector_base)< dim > & other) |
| [LatticeVectorBase](classmodel_1_1_lattice_vector_base)< dim > | **[operator*](classmodel_1_1_lattice_vector_base#function-operator*)**(const [IntScalarType](classmodel_1_1_lattice_vector_base#typedef-intscalartype) & scalar) const |
| [IntScalarType](classmodel_1_1_lattice_vector_base#typedef-intscalartype) | **[dot](classmodel_1_1_lattice_vector_base#function-dot)**(const [ReciprocalLatticeVectorBase](classmodel_1_1_reciprocal_lattice_vector_base)< dim > & other) const |
| [VectorDimD](classmodel_1_1_lattice_vector_base#typedef-vectordimd) | **[cartesian](classmodel_1_1_lattice_vector_base#function-cartesian)**() const |

**Public Attributes inherited from [model::LatticeVectorBase< 3 >](classmodel_1_1_lattice_vector_base)**

|                | Name           |
| -------------- | -------------- |
| const [Lattice](classmodel_1_1_lattice)< dim > & | **[lattice](classmodel_1_1_lattice_vector_base#variable-lattice)**  |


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

Updated on 2026-08-19 at 15:33:35 +0000
