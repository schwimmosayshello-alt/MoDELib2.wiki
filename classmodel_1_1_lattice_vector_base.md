---

![Diagram](images/classmodel_1_1_lattice_vector_base__inherit__graph.jpg)
title: model::LatticeVectorBase

---

# model::LatticeVectorBase



 [More...](#detailed-description)


`#include <LatticeVector.h>`

Inherits from Eigen::Matrix< LatticeCore< dim >::IntScalarType, dim, 1 >

Inherited by [model::LatticeVector< DislocationSegmentType::dim >](classmodel_1_1_lattice_vector), [model::LatticeVector< dim >](classmodel_1_1_lattice_vector)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [LatticeCore](structmodel_1_1_lattice_core)< dim >::[IntScalarType](classmodel_1_1_lattice_vector_base#typedef-intscalartype) | **[IntScalarType](classmodel_1_1_lattice_vector_base#typedef-intscalartype)**  |
| typedef [LatticeCore](structmodel_1_1_lattice_core)< dim >::[VectorDimD](classmodel_1_1_lattice_vector_base#typedef-vectordimd) | **[VectorDimD](classmodel_1_1_lattice_vector_base#typedef-vectordimd)**  |
| typedef [LatticeCore](structmodel_1_1_lattice_core)< dim >::[MatrixDimD](classmodel_1_1_lattice_vector_base#typedef-matrixdimd) | **[MatrixDimD](classmodel_1_1_lattice_vector_base#typedef-matrixdimd)**  |
| typedef [LatticeCore](structmodel_1_1_lattice_core)< dim >::[VectorDimI](classmodel_1_1_lattice_vector_base#typedef-vectordimi) | **[VectorDimI](classmodel_1_1_lattice_vector_base#typedef-vectordimi)**  |
| typedef [LatticeCore](structmodel_1_1_lattice_core)< dim >::[MatrixDimI](classmodel_1_1_lattice_vector_base#typedef-matrixdimi) | **[MatrixDimI](classmodel_1_1_lattice_vector_base#typedef-matrixdimi)**  |

## Public Functions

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

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [Lattice](classmodel_1_1_lattice)< dim > & | **[lattice](classmodel_1_1_lattice_vector_base#variable-lattice)**  |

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

Updated on 2026-08-12 at 16:27:00 +0000
