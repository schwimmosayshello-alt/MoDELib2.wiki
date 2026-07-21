---
title: model::LatticeVectorBase

---

# model::LatticeVectorBase



 [More...](#detailed-description)


`#include <LatticeVector.h>`

Inherits from Eigen::Matrix< LatticeCore< dim >::IntScalarType, dim, 1 >

Inherited by [model::LatticeVector< DislocationSegmentType::dim >](Classes/classmodel_1_1_lattice_vector.md), [model::LatticeVector< dim >](Classes/classmodel_1_1_lattice_vector.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [LatticeCore](Classes/structmodel_1_1_lattice_core.md)< dim >::[IntScalarType](Classes/classmodel_1_1_lattice_vector_base.md#typedef-intscalartype) | **[IntScalarType](Classes/classmodel_1_1_lattice_vector_base.md#typedef-intscalartype)**  |
| typedef [LatticeCore](Classes/structmodel_1_1_lattice_core.md)< dim >::[VectorDimD](Classes/classmodel_1_1_lattice_vector_base.md#typedef-vectordimd) | **[VectorDimD](Classes/classmodel_1_1_lattice_vector_base.md#typedef-vectordimd)**  |
| typedef [LatticeCore](Classes/structmodel_1_1_lattice_core.md)< dim >::[MatrixDimD](Classes/classmodel_1_1_lattice_vector_base.md#typedef-matrixdimd) | **[MatrixDimD](Classes/classmodel_1_1_lattice_vector_base.md#typedef-matrixdimd)**  |
| typedef [LatticeCore](Classes/structmodel_1_1_lattice_core.md)< dim >::[VectorDimI](Classes/classmodel_1_1_lattice_vector_base.md#typedef-vectordimi) | **[VectorDimI](Classes/classmodel_1_1_lattice_vector_base.md#typedef-vectordimi)**  |
| typedef [LatticeCore](Classes/structmodel_1_1_lattice_core.md)< dim >::[MatrixDimI](Classes/classmodel_1_1_lattice_vector_base.md#typedef-matrixdimi) | **[MatrixDimI](Classes/classmodel_1_1_lattice_vector_base.md#typedef-matrixdimi)**  |

## Public Functions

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

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [Lattice](Classes/classmodel_1_1_lattice.md)< dim > & | **[lattice](Classes/classmodel_1_1_lattice_vector_base.md#variable-lattice)**  |

## Detailed Description

```cpp
template <int dim>
class model::LatticeVectorBase;
```

## Public Types Documentation

### typedef IntScalarType

```cpp
typedef LatticeCore<dim>::IntScalarType model::LatticeVectorBase< dim >::IntScalarType;
```


### typedef VectorDimD

```cpp
typedef LatticeCore<dim>::VectorDimD model::LatticeVectorBase< dim >::VectorDimD;
```


### typedef MatrixDimD

```cpp
typedef LatticeCore<dim>::MatrixDimD model::LatticeVectorBase< dim >::MatrixDimD;
```


### typedef VectorDimI

```cpp
typedef LatticeCore<dim>::VectorDimI model::LatticeVectorBase< dim >::VectorDimI;
```


### typedef MatrixDimI

```cpp
typedef LatticeCore<dim>::MatrixDimI model::LatticeVectorBase< dim >::MatrixDimI;
```


## Public Functions Documentation

### function LatticeVectorBase

```cpp
LatticeVectorBase(
    const Lattice< dim > & lat
)
```


dvector in real space Constructs *this by mapping d to the lattice


### function LatticeVectorBase

```cpp
LatticeVectorBase(
    const VectorDimD & d,
    const Lattice< dim > & lat
)
```


dvector in real space Constructs *this by mapping d to the lattice


### function LatticeVectorBase

```cpp
template <typename OtherDerived >
inline LatticeVectorBase(
    const Eigen::MatrixBase< OtherDerived > & other,
    const Lattice< dim > & lat
)
```


dvector in real space Constructs *this by mapping d to the lattice


### function LatticeVectorBase

```cpp
LatticeVectorBase(
    const LatticeVectorBase< dim > & other
) =default
```


### function LatticeVectorBase

```cpp
LatticeVectorBase(
    LatticeVectorBase< dim > && other
) =default
```


### function operator=

```cpp
LatticeVectorBase< dim > & operator=(
    const LatticeVectorBase< dim > & other
)
```


### function operator=

```cpp
LatticeVectorBase< dim > & operator=(
    LatticeVectorBase< dim > && other
)
```


### function operator+

```cpp
LatticeVectorBase< dim > operator+(
    const LatticeVectorBase< dim > & other
) const
```


### function operator+=

```cpp
LatticeVectorBase< dim > & operator+=(
    const LatticeVectorBase< dim > & other
)
```


### function operator-

```cpp
LatticeVectorBase< dim > operator-(
    const LatticeVectorBase< dim > & other
) const
```


### function operator-=

```cpp
LatticeVectorBase< dim > & operator-=(
    const LatticeVectorBase< dim > & other
)
```


### function operator*

```cpp
inline LatticeVectorBase< dim > operator*(
    const IntScalarType & scalar
) const
```


### function dot

```cpp
IntScalarType dot(
    const ReciprocalLatticeVectorBase< dim > & other
) const
```


### function cartesian

```cpp
VectorDimD cartesian() const
```


## Public Attributes Documentation

### variable lattice

```cpp
const Lattice< dim > & lattice;
```


-------------------------------

Updated on 2026-07-21 at 19:11:21 +0000