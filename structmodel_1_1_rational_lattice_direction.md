---

![Diagram](images/structmodel_1_1_rational_lattice_direction__coll__graph.jpg)
title: model::RationalLatticeDirection

---

# model::RationalLatticeDirection



 [More...](#detailed-description)


`#include <RationalLatticeDirection.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [ReciprocalLatticeVector](classmodel_1_1_reciprocal_lattice_vector)< dim > | **[ReciprocalLatticeVectorType](structmodel_1_1_rational_lattice_direction#typedef-reciprocallatticevectortype)**  |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDimD](structmodel_1_1_rational_lattice_direction#typedef-vectordimd)**  |
| typedef Eigen::Matrix< long int, dim, 1 > | **[VectorDimI](structmodel_1_1_rational_lattice_direction#typedef-vectordimi)**  |
| typedef [LatticeCore](structmodel_1_1_lattice_core)< dim >::[IntScalarType](structmodel_1_1_rational_lattice_direction#typedef-intscalartype) | **[IntScalarType](structmodel_1_1_rational_lattice_direction#typedef-intscalartype)**  |
| typedef [LatticeCore](structmodel_1_1_lattice_core)< dim >::[VectorDimD](structmodel_1_1_rational_lattice_direction#typedef-vectordimd) | **[VectorDimD](structmodel_1_1_rational_lattice_direction#typedef-vectordimd)**  |
| typedef [LatticeCore](structmodel_1_1_lattice_core)< dim >::[MatrixDimD](structmodel_1_1_rational_lattice_direction#typedef-matrixdimd) | **[MatrixDimD](structmodel_1_1_rational_lattice_direction#typedef-matrixdimd)**  |
| typedef [LatticeCore](structmodel_1_1_lattice_core)< dim >::[VectorDimI](structmodel_1_1_rational_lattice_direction#typedef-vectordimi) | **[VectorDimI](structmodel_1_1_rational_lattice_direction#typedef-vectordimi)**  |
| typedef [LatticeCore](structmodel_1_1_lattice_core)< dim >::[MatrixDimI](structmodel_1_1_rational_lattice_direction#typedef-matrixdimi) | **[MatrixDimI](structmodel_1_1_rational_lattice_direction#typedef-matrixdimi)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[RationalLatticeDirection](structmodel_1_1_rational_lattice_direction#function-rationallatticedirection)**(const [Rational](classmodel_1_1_rational) & _rat, const [LatticeDirection](structmodel_1_1_lattice_direction)< dim > & _dir) |
| | **[RationalLatticeDirection](structmodel_1_1_rational_lattice_direction#function-rationallatticedirection)**(const [Rational](classmodel_1_1_rational) & _rat, const [LatticeVector](classmodel_1_1_lattice_vector)< dim > & v) |
| | **[RationalLatticeDirection](structmodel_1_1_rational_lattice_direction#function-rationallatticedirection)**(const [LatticeVector](classmodel_1_1_lattice_vector)< dim > & v) |
| [VectorDimD](structmodel_1_1_rational_lattice_direction#typedef-vectordimd) | **[cartesian](structmodel_1_1_rational_lattice_direction#function-cartesian)**() const |
| [Rational](classmodel_1_1_rational) | **[dot](structmodel_1_1_rational_lattice_direction#function-dot)**(const [ReciprocalLatticeVector](classmodel_1_1_reciprocal_lattice_vector)< dim > & other) const |
| [RationalLatticeDirection](structmodel_1_1_rational_lattice_direction)< dim > | **[operator*](structmodel_1_1_rational_lattice_direction#function-operator*)**(const long int & scalar) const |
| [RationalLatticeDirection](structmodel_1_1_rational_lattice_direction)< dim > | **[operator/](structmodel_1_1_rational_lattice_direction#function-operator/)**(const long int & scalar) const |
| [RationalLatticeDirection](structmodel_1_1_rational_lattice_direction)< dim > | **[operator+](structmodel_1_1_rational_lattice_direction#function-operator+)**(const [RationalLatticeDirection](structmodel_1_1_rational_lattice_direction)< dim > & other) const |
| [RationalLatticeDirection](structmodel_1_1_rational_lattice_direction)< dim > | **[operator-](structmodel_1_1_rational_lattice_direction#function-operator-)**(const [RationalLatticeDirection](structmodel_1_1_rational_lattice_direction)< dim > & other) const |
| [RationalLatticeDirection](structmodel_1_1_rational_lattice_direction)< dim > | **[operator+](structmodel_1_1_rational_lattice_direction#function-operator+)**(const [LatticeVector](classmodel_1_1_lattice_vector)< dim > & other) const |
| [RationalLatticeDirection](structmodel_1_1_rational_lattice_direction)< dim > | **[operator-](structmodel_1_1_rational_lattice_direction#function-operator-)**(const [LatticeVector](classmodel_1_1_lattice_vector)< dim > & other) const |
| double | **[squaredNorm](structmodel_1_1_rational_lattice_direction#function-squarednorm)**() const |
| | **[RationalLatticeDirection](structmodel_1_1_rational_lattice_direction#function-rationallatticedirection)**(const [Rational](classmodel_1_1_rational)< [IntScalarType](structmodel_1_1_rational_lattice_direction#typedef-intscalartype) > & _rat, const [LatticeDirection](structmodel_1_1_lattice_direction)< dim > & _dir) |
| | **[RationalLatticeDirection](structmodel_1_1_rational_lattice_direction#function-rationallatticedirection)**(const [Rational](classmodel_1_1_rational)< [IntScalarType](structmodel_1_1_rational_lattice_direction#typedef-intscalartype) > & _rat, const [LatticeVector](classmodel_1_1_lattice_vector)< dim > & v) |
| | **[RationalLatticeDirection](structmodel_1_1_rational_lattice_direction#function-rationallatticedirection)**(const [LatticeVector](classmodel_1_1_lattice_vector)< dim > & v) |
| | **[RationalLatticeDirection](structmodel_1_1_rational_lattice_direction#function-rationallatticedirection)**(const [RationalLatticeDirection](structmodel_1_1_rational_lattice_direction)< dim > & other) =default |
| | **[RationalLatticeDirection](structmodel_1_1_rational_lattice_direction#function-rationallatticedirection)**([RationalLatticeDirection](structmodel_1_1_rational_lattice_direction)< dim > && other) =default |
| [VectorDimD](structmodel_1_1_rational_lattice_direction#typedef-vectordimd) | **[cartesian](structmodel_1_1_rational_lattice_direction#function-cartesian)**() const |
| [Rational](classmodel_1_1_rational)< [IntScalarType](structmodel_1_1_rational_lattice_direction#typedef-intscalartype) > | **[dot](structmodel_1_1_rational_lattice_direction#function-dot)**(const [ReciprocalLatticeVector](classmodel_1_1_reciprocal_lattice_vector)< dim > & other) const |
| [RationalLatticeDirection](structmodel_1_1_rational_lattice_direction)< dim > | **[operator*](structmodel_1_1_rational_lattice_direction#function-operator*)**(const [IntScalarType](structmodel_1_1_rational_lattice_direction#typedef-intscalartype) & scalar) const |
| [RationalLatticeDirection](structmodel_1_1_rational_lattice_direction)< dim > | **[operator/](structmodel_1_1_rational_lattice_direction#function-operator/)**(const [IntScalarType](structmodel_1_1_rational_lattice_direction#typedef-intscalartype) & scalar) const |
| [RationalLatticeDirection](structmodel_1_1_rational_lattice_direction)< dim > | **[operator+](structmodel_1_1_rational_lattice_direction#function-operator+)**(const [RationalLatticeDirection](structmodel_1_1_rational_lattice_direction)< dim > & other) const |
| [RationalLatticeDirection](structmodel_1_1_rational_lattice_direction)< dim > | **[operator-](structmodel_1_1_rational_lattice_direction#function-operator-)**(const [RationalLatticeDirection](structmodel_1_1_rational_lattice_direction)< dim > & other) const |
| [RationalLatticeDirection](structmodel_1_1_rational_lattice_direction)< dim > | **[operator+](structmodel_1_1_rational_lattice_direction#function-operator+)**(const [LatticeVector](classmodel_1_1_lattice_vector)< dim > & other) const |
| [RationalLatticeDirection](structmodel_1_1_rational_lattice_direction)< dim > | **[operator-](structmodel_1_1_rational_lattice_direction#function-operator-)**(const [LatticeVector](classmodel_1_1_lattice_vector)< dim > & other) const |
| double | **[squaredNorm](structmodel_1_1_rational_lattice_direction#function-squarednorm)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [Rational](classmodel_1_1_rational) | **[rat](structmodel_1_1_rational_lattice_direction#variable-rat)**  |
| const [LatticeDirection](structmodel_1_1_lattice_direction)< dim > | **[dir](structmodel_1_1_rational_lattice_direction#variable-dir)**  |
| const [Rational](classmodel_1_1_rational)< [IntScalarType](structmodel_1_1_rational_lattice_direction#typedef-intscalartype) > | **[rat](structmodel_1_1_rational_lattice_direction#variable-rat)**  |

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

Updated on 2026-08-12 at 15:47:53 +0000
