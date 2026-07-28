---
title: model::RationalLatticeDirection

---

# model::RationalLatticeDirection



 [More...](#detailed-description)


`#include <RationalLatticeDirection.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [ReciprocalLatticeVector](Classes/classmodel_1_1_reciprocal_lattice_vector.md)< dim > | **[ReciprocalLatticeVectorType](Classes/structmodel_1_1_rational_lattice_direction.md#typedef-reciprocallatticevectortype)**  |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDimD](Classes/structmodel_1_1_rational_lattice_direction.md#typedef-vectordimd)**  |
| typedef Eigen::Matrix< long int, dim, 1 > | **[VectorDimI](Classes/structmodel_1_1_rational_lattice_direction.md#typedef-vectordimi)**  |
| typedef [LatticeCore](Classes/structmodel_1_1_lattice_core.md)< dim >::[IntScalarType](Classes/structmodel_1_1_rational_lattice_direction.md#typedef-intscalartype) | **[IntScalarType](Classes/structmodel_1_1_rational_lattice_direction.md#typedef-intscalartype)**  |
| typedef [LatticeCore](Classes/structmodel_1_1_lattice_core.md)< dim >::[VectorDimD](Classes/structmodel_1_1_rational_lattice_direction.md#typedef-vectordimd) | **[VectorDimD](Classes/structmodel_1_1_rational_lattice_direction.md#typedef-vectordimd)**  |
| typedef [LatticeCore](Classes/structmodel_1_1_lattice_core.md)< dim >::[MatrixDimD](Classes/structmodel_1_1_rational_lattice_direction.md#typedef-matrixdimd) | **[MatrixDimD](Classes/structmodel_1_1_rational_lattice_direction.md#typedef-matrixdimd)**  |
| typedef [LatticeCore](Classes/structmodel_1_1_lattice_core.md)< dim >::[VectorDimI](Classes/structmodel_1_1_rational_lattice_direction.md#typedef-vectordimi) | **[VectorDimI](Classes/structmodel_1_1_rational_lattice_direction.md#typedef-vectordimi)**  |
| typedef [LatticeCore](Classes/structmodel_1_1_lattice_core.md)< dim >::[MatrixDimI](Classes/structmodel_1_1_rational_lattice_direction.md#typedef-matrixdimi) | **[MatrixDimI](Classes/structmodel_1_1_rational_lattice_direction.md#typedef-matrixdimi)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[RationalLatticeDirection](Classes/structmodel_1_1_rational_lattice_direction.md#function-rationallatticedirection)**(const [Rational](Classes/classmodel_1_1_rational.md) & _rat, const [LatticeDirection](Classes/structmodel_1_1_lattice_direction.md)< dim > & _dir) |
| | **[RationalLatticeDirection](Classes/structmodel_1_1_rational_lattice_direction.md#function-rationallatticedirection)**(const [Rational](Classes/classmodel_1_1_rational.md) & _rat, const [LatticeVector](Classes/classmodel_1_1_lattice_vector.md)< dim > & v) |
| | **[RationalLatticeDirection](Classes/structmodel_1_1_rational_lattice_direction.md#function-rationallatticedirection)**(const [LatticeVector](Classes/classmodel_1_1_lattice_vector.md)< dim > & v) |
| [VectorDimD](Classes/structmodel_1_1_rational_lattice_direction.md#typedef-vectordimd) | **[cartesian](Classes/structmodel_1_1_rational_lattice_direction.md#function-cartesian)**() const |
| [Rational](Classes/classmodel_1_1_rational.md) | **[dot](Classes/structmodel_1_1_rational_lattice_direction.md#function-dot)**(const [ReciprocalLatticeVector](Classes/classmodel_1_1_reciprocal_lattice_vector.md)< dim > & other) const |
| [RationalLatticeDirection](Classes/structmodel_1_1_rational_lattice_direction.md)< dim > | **[operator*](Classes/structmodel_1_1_rational_lattice_direction.md#function-operator*)**(const long int & scalar) const |
| [RationalLatticeDirection](Classes/structmodel_1_1_rational_lattice_direction.md)< dim > | **[operator/](Classes/structmodel_1_1_rational_lattice_direction.md#function-operator/)**(const long int & scalar) const |
| [RationalLatticeDirection](Classes/structmodel_1_1_rational_lattice_direction.md)< dim > | **[operator+](Classes/structmodel_1_1_rational_lattice_direction.md#function-operator+)**(const [RationalLatticeDirection](Classes/structmodel_1_1_rational_lattice_direction.md)< dim > & other) const |
| [RationalLatticeDirection](Classes/structmodel_1_1_rational_lattice_direction.md)< dim > | **[operator-](Classes/structmodel_1_1_rational_lattice_direction.md#function-operator-)**(const [RationalLatticeDirection](Classes/structmodel_1_1_rational_lattice_direction.md)< dim > & other) const |
| [RationalLatticeDirection](Classes/structmodel_1_1_rational_lattice_direction.md)< dim > | **[operator+](Classes/structmodel_1_1_rational_lattice_direction.md#function-operator+)**(const [LatticeVector](Classes/classmodel_1_1_lattice_vector.md)< dim > & other) const |
| [RationalLatticeDirection](Classes/structmodel_1_1_rational_lattice_direction.md)< dim > | **[operator-](Classes/structmodel_1_1_rational_lattice_direction.md#function-operator-)**(const [LatticeVector](Classes/classmodel_1_1_lattice_vector.md)< dim > & other) const |
| double | **[squaredNorm](Classes/structmodel_1_1_rational_lattice_direction.md#function-squarednorm)**() const |
| | **[RationalLatticeDirection](Classes/structmodel_1_1_rational_lattice_direction.md#function-rationallatticedirection)**(const [Rational](Classes/classmodel_1_1_rational.md)< [IntScalarType](Classes/structmodel_1_1_rational_lattice_direction.md#typedef-intscalartype) > & _rat, const [LatticeDirection](Classes/structmodel_1_1_lattice_direction.md)< dim > & _dir) |
| | **[RationalLatticeDirection](Classes/structmodel_1_1_rational_lattice_direction.md#function-rationallatticedirection)**(const [Rational](Classes/classmodel_1_1_rational.md)< [IntScalarType](Classes/structmodel_1_1_rational_lattice_direction.md#typedef-intscalartype) > & _rat, const [LatticeVector](Classes/classmodel_1_1_lattice_vector.md)< dim > & v) |
| | **[RationalLatticeDirection](Classes/structmodel_1_1_rational_lattice_direction.md#function-rationallatticedirection)**(const [LatticeVector](Classes/classmodel_1_1_lattice_vector.md)< dim > & v) |
| | **[RationalLatticeDirection](Classes/structmodel_1_1_rational_lattice_direction.md#function-rationallatticedirection)**(const [RationalLatticeDirection](Classes/structmodel_1_1_rational_lattice_direction.md)< dim > & other) =default |
| | **[RationalLatticeDirection](Classes/structmodel_1_1_rational_lattice_direction.md#function-rationallatticedirection)**([RationalLatticeDirection](Classes/structmodel_1_1_rational_lattice_direction.md)< dim > && other) =default |
| [VectorDimD](Classes/structmodel_1_1_rational_lattice_direction.md#typedef-vectordimd) | **[cartesian](Classes/structmodel_1_1_rational_lattice_direction.md#function-cartesian)**() const |
| [Rational](Classes/classmodel_1_1_rational.md)< [IntScalarType](Classes/structmodel_1_1_rational_lattice_direction.md#typedef-intscalartype) > | **[dot](Classes/structmodel_1_1_rational_lattice_direction.md#function-dot)**(const [ReciprocalLatticeVector](Classes/classmodel_1_1_reciprocal_lattice_vector.md)< dim > & other) const |
| [RationalLatticeDirection](Classes/structmodel_1_1_rational_lattice_direction.md)< dim > | **[operator*](Classes/structmodel_1_1_rational_lattice_direction.md#function-operator*)**(const [IntScalarType](Classes/structmodel_1_1_rational_lattice_direction.md#typedef-intscalartype) & scalar) const |
| [RationalLatticeDirection](Classes/structmodel_1_1_rational_lattice_direction.md)< dim > | **[operator/](Classes/structmodel_1_1_rational_lattice_direction.md#function-operator/)**(const [IntScalarType](Classes/structmodel_1_1_rational_lattice_direction.md#typedef-intscalartype) & scalar) const |
| [RationalLatticeDirection](Classes/structmodel_1_1_rational_lattice_direction.md)< dim > | **[operator+](Classes/structmodel_1_1_rational_lattice_direction.md#function-operator+)**(const [RationalLatticeDirection](Classes/structmodel_1_1_rational_lattice_direction.md)< dim > & other) const |
| [RationalLatticeDirection](Classes/structmodel_1_1_rational_lattice_direction.md)< dim > | **[operator-](Classes/structmodel_1_1_rational_lattice_direction.md#function-operator-)**(const [RationalLatticeDirection](Classes/structmodel_1_1_rational_lattice_direction.md)< dim > & other) const |
| [RationalLatticeDirection](Classes/structmodel_1_1_rational_lattice_direction.md)< dim > | **[operator+](Classes/structmodel_1_1_rational_lattice_direction.md#function-operator+)**(const [LatticeVector](Classes/classmodel_1_1_lattice_vector.md)< dim > & other) const |
| [RationalLatticeDirection](Classes/structmodel_1_1_rational_lattice_direction.md)< dim > | **[operator-](Classes/structmodel_1_1_rational_lattice_direction.md#function-operator-)**(const [LatticeVector](Classes/classmodel_1_1_lattice_vector.md)< dim > & other) const |
| double | **[squaredNorm](Classes/structmodel_1_1_rational_lattice_direction.md#function-squarednorm)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [Rational](Classes/classmodel_1_1_rational.md) | **[rat](Classes/structmodel_1_1_rational_lattice_direction.md#variable-rat)**  |
| const [LatticeDirection](Classes/structmodel_1_1_lattice_direction.md)< dim > | **[dir](Classes/structmodel_1_1_rational_lattice_direction.md#variable-dir)**  |
| const [Rational](Classes/classmodel_1_1_rational.md)< [IntScalarType](Classes/structmodel_1_1_rational_lattice_direction.md#typedef-intscalartype) > | **[rat](Classes/structmodel_1_1_rational_lattice_direction.md#variable-rat)**  |

## Detailed Description

```cpp
template <int dim>
struct model::RationalLatticeDirection;
```

## Public Types Documentation

### typedef ReciprocalLatticeVectorType

```cpp
typedef ReciprocalLatticeVector<dim> model::RationalLatticeDirection< dim >::ReciprocalLatticeVectorType;
```


### typedef VectorDimD

```cpp
typedef Eigen::Matrix<double,dim,1> model::RationalLatticeDirection< dim >::VectorDimD;
```


### typedef VectorDimI

```cpp
typedef Eigen::Matrix<long int,dim,1> model::RationalLatticeDirection< dim >::VectorDimI;
```


### typedef IntScalarType

```cpp
typedef LatticeCore<dim>::IntScalarType model::RationalLatticeDirection< dim >::IntScalarType;
```


### typedef VectorDimD

```cpp
typedef LatticeCore<dim>::VectorDimD model::RationalLatticeDirection< dim >::VectorDimD;
```


### typedef MatrixDimD

```cpp
typedef LatticeCore<dim>::MatrixDimD model::RationalLatticeDirection< dim >::MatrixDimD;
```


### typedef VectorDimI

```cpp
typedef LatticeCore<dim>::VectorDimI model::RationalLatticeDirection< dim >::VectorDimI;
```


### typedef MatrixDimI

```cpp
typedef LatticeCore<dim>::MatrixDimI model::RationalLatticeDirection< dim >::MatrixDimI;
```


## Public Functions Documentation

### function RationalLatticeDirection

```cpp
RationalLatticeDirection(
    const Rational & _rat,
    const LatticeDirection< dim > & _dir
)
```


### function RationalLatticeDirection

```cpp
RationalLatticeDirection(
    const Rational & _rat,
    const LatticeVector< dim > & v
)
```


### function RationalLatticeDirection

```cpp
RationalLatticeDirection(
    const LatticeVector< dim > & v
)
```


### function cartesian

```cpp
VectorDimD cartesian() const
```


### function dot

```cpp
Rational dot(
    const ReciprocalLatticeVector< dim > & other
) const
```


### function operator*

```cpp
RationalLatticeDirection< dim > operator*(
    const long int & scalar
) const
```


### function operator/

```cpp
RationalLatticeDirection< dim > operator/(
    const long int & scalar
) const
```


### function operator+

```cpp
RationalLatticeDirection< dim > operator+(
    const RationalLatticeDirection< dim > & other
) const
```


### function operator-

```cpp
RationalLatticeDirection< dim > operator-(
    const RationalLatticeDirection< dim > & other
) const
```


### function operator+

```cpp
RationalLatticeDirection< dim > operator+(
    const LatticeVector< dim > & other
) const
```


### function operator-

```cpp
RationalLatticeDirection< dim > operator-(
    const LatticeVector< dim > & other
) const
```


### function squaredNorm

```cpp
double squaredNorm() const
```


### function RationalLatticeDirection

```cpp
RationalLatticeDirection(
    const Rational< IntScalarType > & _rat,
    const LatticeDirection< dim > & _dir
)
```


### function RationalLatticeDirection

```cpp
RationalLatticeDirection(
    const Rational< IntScalarType > & _rat,
    const LatticeVector< dim > & v
)
```


### function RationalLatticeDirection

```cpp
RationalLatticeDirection(
    const LatticeVector< dim > & v
)
```


### function RationalLatticeDirection

```cpp
RationalLatticeDirection(
    const RationalLatticeDirection< dim > & other
) =default
```


### function RationalLatticeDirection

```cpp
RationalLatticeDirection(
    RationalLatticeDirection< dim > && other
) =default
```


### function cartesian

```cpp
VectorDimD cartesian() const
```


### function dot

```cpp
Rational< IntScalarType > dot(
    const ReciprocalLatticeVector< dim > & other
) const
```


### function operator*

```cpp
RationalLatticeDirection< dim > operator*(
    const IntScalarType & scalar
) const
```


### function operator/

```cpp
RationalLatticeDirection< dim > operator/(
    const IntScalarType & scalar
) const
```


### function operator+

```cpp
RationalLatticeDirection< dim > operator+(
    const RationalLatticeDirection< dim > & other
) const
```


### function operator-

```cpp
RationalLatticeDirection< dim > operator-(
    const RationalLatticeDirection< dim > & other
) const
```


### function operator+

```cpp
RationalLatticeDirection< dim > operator+(
    const LatticeVector< dim > & other
) const
```


### function operator-

```cpp
RationalLatticeDirection< dim > operator-(
    const LatticeVector< dim > & other
) const
```


### function squaredNorm

```cpp
double squaredNorm() const
```


## Public Attributes Documentation

### variable rat

```cpp
const Rational rat;
```


### variable dir

```cpp
const LatticeDirection< dim > dir;
```


### variable rat

```cpp
const Rational< IntScalarType > rat;
```


-------------------------------

Updated on 2026-07-28 at 14:36:36 +0000