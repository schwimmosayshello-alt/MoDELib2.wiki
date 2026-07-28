---
title: model::LatticeVector

---

# model::LatticeVector



 [More...](#detailed-description)


`#include <LatticeVector.h>`

Inherits from [model::LatticeVectorBase< dim >](Classes/classmodel_1_1_lattice_vector_base.md), Eigen::Matrix< LatticeCore< dim >::IntScalarType, dim, 1 >

Inherited by [model::LatticeDirection< dim >](Classes/structmodel_1_1_lattice_direction.md), [model::LatticeDirection< dim >](Classes/structmodel_1_1_lattice_direction.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [Lattice](Classes/classmodel_1_1_lattice.md)< dim > | **[LatticeType](Classes/classmodel_1_1_lattice_vector.md#typedef-latticetype)**  |
| typedef Eigen::Matrix< long int, dim, 1 > | **[BaseType](Classes/classmodel_1_1_lattice_vector.md#typedef-basetype)**  |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDimD](Classes/classmodel_1_1_lattice_vector.md#typedef-vectordimd)**  |
| typedef Eigen::Matrix< long int, dim, 1 > | **[VectorDimI](Classes/classmodel_1_1_lattice_vector.md#typedef-vectordimi)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDimD](Classes/classmodel_1_1_lattice_vector.md#typedef-matrixdimd)**  |
| typedef [LatticeVector](Classes/classmodel_1_1_lattice_vector.md)< dim > | **[LatticeVectorType](Classes/classmodel_1_1_lattice_vector.md#typedef-latticevectortype)**  |
| typedef [ReciprocalLatticeVector](Classes/classmodel_1_1_reciprocal_lattice_vector.md)< dim > | **[ReciprocalLatticeVectorType](Classes/classmodel_1_1_lattice_vector.md#typedef-reciprocallatticevectortype)**  |
| typedef [ReciprocalLatticeDirection](Classes/structmodel_1_1_reciprocal_lattice_direction.md)< dim > | **[ReciprocalLatticeDirectionType](Classes/classmodel_1_1_lattice_vector.md#typedef-reciprocallatticedirectiontype)**  |
| typedef [LatticeCore](Classes/structmodel_1_1_lattice_core.md)< dim >::[VectorDimD](Classes/classmodel_1_1_lattice_vector.md#typedef-vectordimd) | **[VectorDimD](Classes/classmodel_1_1_lattice_vector.md#typedef-vectordimd)**  |
| typedef [LatticeCore](Classes/structmodel_1_1_lattice_core.md)< dim >::[MatrixDimD](Classes/classmodel_1_1_lattice_vector.md#typedef-matrixdimd) | **[MatrixDimD](Classes/classmodel_1_1_lattice_vector.md#typedef-matrixdimd)**  |
| typedef [LatticeCore](Classes/structmodel_1_1_lattice_core.md)< dim >::[VectorDimI](Classes/classmodel_1_1_lattice_vector.md#typedef-vectordimi) | **[VectorDimI](Classes/classmodel_1_1_lattice_vector.md#typedef-vectordimi)**  |
| typedef [LatticeCore](Classes/structmodel_1_1_lattice_core.md)< dim >::[MatrixDimI](Classes/classmodel_1_1_lattice_vector_base.md#typedef-matrixdimi) | **[MatrixDimI](Classes/classmodel_1_1_lattice_vector.md#typedef-matrixdimi)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [BaseType](Classes/classmodel_1_1_lattice_vector.md#typedef-basetype) & | **[base](Classes/classmodel_1_1_lattice_vector.md#function-base)**() |
| const [BaseType](Classes/classmodel_1_1_lattice_vector.md#typedef-basetype) & | **[base](Classes/classmodel_1_1_lattice_vector.md#function-base)**() const |
| | **[LatticeVector](Classes/classmodel_1_1_lattice_vector.md#function-latticevector)**(const [LatticeType](Classes/classmodel_1_1_lattice_vector.md#typedef-latticetype) & lat) |
| | **[LatticeVector](Classes/classmodel_1_1_lattice_vector.md#function-latticevector)**(const [VectorDimD](Classes/classmodel_1_1_lattice_vector.md#typedef-vectordimd) & d, const [LatticeType](Classes/classmodel_1_1_lattice_vector.md#typedef-latticetype) & lat) |
| | **[LatticeVector](Classes/classmodel_1_1_lattice_vector.md#function-latticevector)**(const [VectorDimI](Classes/classmodel_1_1_lattice_vector.md#typedef-vectordimi) & d, const [LatticeType](Classes/classmodel_1_1_lattice_vector.md#typedef-latticetype) & lat) |
| [LatticeVectorType](Classes/classmodel_1_1_lattice_vector.md#typedef-latticevectortype) | **[operator+](Classes/classmodel_1_1_lattice_vector.md#function-operator+)**(const [LatticeVectorType](Classes/classmodel_1_1_lattice_vector.md#typedef-latticevectortype) & other) const |
| [LatticeVectorType](Classes/classmodel_1_1_lattice_vector.md#typedef-latticevectortype) & | **[operator+=](Classes/classmodel_1_1_lattice_vector.md#function-operator+=)**(const [LatticeVectorType](Classes/classmodel_1_1_lattice_vector.md#typedef-latticevectortype) & other) |
| [LatticeVectorType](Classes/classmodel_1_1_lattice_vector.md#typedef-latticevectortype) | **[operator-](Classes/classmodel_1_1_lattice_vector.md#function-operator-)**(const [LatticeVectorType](Classes/classmodel_1_1_lattice_vector.md#typedef-latticevectortype) & other) const |
| [LatticeVectorType](Classes/classmodel_1_1_lattice_vector.md#typedef-latticevectortype) & | **[operator-=](Classes/classmodel_1_1_lattice_vector.md#function-operator-=)**(const [LatticeVectorType](Classes/classmodel_1_1_lattice_vector.md#typedef-latticevectortype) & other) |
| [LatticeVectorType](Classes/classmodel_1_1_lattice_vector.md#typedef-latticevectortype) | **[operator*](Classes/classmodel_1_1_lattice_vector.md#function-operator*)**(const long int & scalar) const |
| long int | **[dot](Classes/classmodel_1_1_lattice_vector.md#function-dot)**(const [ReciprocalLatticeVectorType](Classes/classmodel_1_1_lattice_vector.md#typedef-reciprocallatticevectortype) & other) const |
| [ReciprocalLatticeDirectionType](Classes/classmodel_1_1_lattice_vector.md#typedef-reciprocallatticedirectiontype) | **[cross](Classes/classmodel_1_1_lattice_vector.md#function-cross)**(const [LatticeVectorType](Classes/classmodel_1_1_lattice_vector.md#typedef-latticevectortype) & other) const |
| [VectorDimD](Classes/classmodel_1_1_lattice_vector.md#typedef-vectordimd) | **[cartesian](Classes/classmodel_1_1_lattice_vector.md#function-cartesian)**() const |
| | **[LatticeVector](Classes/classmodel_1_1_lattice_vector.md#function-latticevector)**(const [Lattice](Classes/classmodel_1_1_lattice.md)< dim > & lat) |
| | **[LatticeVector](Classes/classmodel_1_1_lattice_vector.md#function-latticevector)**(const [VectorDimD](Classes/classmodel_1_1_lattice_vector.md#typedef-vectordimd) & d, const [Lattice](Classes/classmodel_1_1_lattice.md)< dim > & lat) |
| template <typename OtherDerived \> <br>| **[LatticeVector](Classes/classmodel_1_1_lattice_vector.md#function-latticevector)**(const Eigen::MatrixBase< OtherDerived > & other, const [Lattice](Classes/classmodel_1_1_lattice.md)< dim > & lat) |
| [VectorDimI](Classes/classmodel_1_1_lattice_vector.md#typedef-vectordimi) | **[d2contra](Classes/classmodel_1_1_lattice_vector.md#function-d2contra)**(const [VectorDimD](Classes/classmodel_1_1_lattice_vector.md#typedef-vectordimd) & d, const [LatticeType](Classes/classmodel_1_1_lattice_vector.md#typedef-latticetype) & lat) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr double | **[roundTol](Classes/classmodel_1_1_lattice_vector.md#variable-roundtol)**  |
| const [LatticeType](Classes/classmodel_1_1_lattice_vector.md#typedef-latticetype) & | **[lattice](Classes/classmodel_1_1_lattice_vector.md#variable-lattice)**  |

## Additional inherited members

**Public Types inherited from [model::LatticeVectorBase< dim >](Classes/classmodel_1_1_lattice_vector_base.md)**

|                | Name           |
| -------------- | -------------- |
| typedef [LatticeCore](Classes/structmodel_1_1_lattice_core.md)< dim >::[IntScalarType](Classes/classmodel_1_1_lattice_vector_base.md#typedef-intscalartype) | **[IntScalarType](Classes/classmodel_1_1_lattice_vector_base.md#typedef-intscalartype)**  |

**Public Functions inherited from [model::LatticeVectorBase< dim >](Classes/classmodel_1_1_lattice_vector_base.md)**

|                | Name           |
| -------------- | -------------- |
| | **[LatticeVectorBase](Classes/classmodel_1_1_lattice_vector_base.md#function-latticevectorbase)**(const [Lattice](Classes/classmodel_1_1_lattice.md)< dim > & lat) |
| | **[LatticeVectorBase](Classes/classmodel_1_1_lattice_vector_base.md#function-latticevectorbase)**(const [VectorDimD](Classes/classmodel_1_1_lattice_vector_base.md#typedef-vectordimd) & d, const [Lattice](Classes/classmodel_1_1_lattice.md)< dim > & lat) |
| template <typename OtherDerived \> <br>| **[LatticeVectorBase](Classes/classmodel_1_1_lattice_vector_base.md#function-latticevectorbase)**(const Eigen::MatrixBase< OtherDerived > & other, const [Lattice](Classes/classmodel_1_1_lattice.md)< dim > & lat) |
| | **[LatticeVectorBase](Classes/classmodel_1_1_lattice_vector_base.md#function-latticevectorbase)**(const [LatticeVectorBase](Classes/classmodel_1_1_lattice_vector_base.md)< dim > & other) =default |
| | **[LatticeVectorBase](Classes/classmodel_1_1_lattice_vector_base.md#function-latticevectorbase)**([LatticeVectorBase](Classes/classmodel_1_1_lattice_vector_base.md)< dim > && other) =default |
| [LatticeVectorBase](Classes/classmodel_1_1_lattice_vector_base.md)< dim > & | **[operator=](Classes/classmodel_1_1_lattice_vector_base.md#function-operator=)**(const [LatticeVectorBase](Classes/classmodel_1_1_lattice_vector_base.md)< dim > & other) |
| [LatticeVectorBase](Classes/classmodel_1_1_lattice_vector_base.md)< dim > & | **[operator=](Classes/classmodel_1_1_lattice_vector_base.md#function-operator=)**([LatticeVectorBase](Classes/classmodel_1_1_lattice_vector_base.md)< dim > && other) |


## Detailed Description

```cpp
template <int dim>
class model::LatticeVector;
```

## Public Types Documentation

### typedef LatticeType

```cpp
typedef Lattice<dim> model::LatticeVector< dim >::LatticeType;
```


### typedef BaseType

```cpp
typedef Eigen::Matrix<long int,dim,1> model::LatticeVector< dim >::BaseType;
```


### typedef VectorDimD

```cpp
typedef Eigen::Matrix< double,dim,1> model::LatticeVector< dim >::VectorDimD;
```


### typedef VectorDimI

```cpp
typedef Eigen::Matrix<long int,dim,1> model::LatticeVector< dim >::VectorDimI;
```


### typedef MatrixDimD

```cpp
typedef Eigen::Matrix<double,dim,dim> model::LatticeVector< dim >::MatrixDimD;
```


### typedef LatticeVectorType

```cpp
typedef LatticeVector<dim> model::LatticeVector< dim >::LatticeVectorType;
```


### typedef ReciprocalLatticeVectorType

```cpp
typedef ReciprocalLatticeVector<dim> model::LatticeVector< dim >::ReciprocalLatticeVectorType;
```


### typedef ReciprocalLatticeDirectionType

```cpp
typedef ReciprocalLatticeDirection<dim> model::LatticeVector< dim >::ReciprocalLatticeDirectionType;
```


### typedef VectorDimD

```cpp
typedef LatticeCore<dim>::VectorDimD model::LatticeVector< dim >::VectorDimD;
```


### typedef MatrixDimD

```cpp
typedef LatticeCore<dim>::MatrixDimD model::LatticeVector< dim >::MatrixDimD;
```


### typedef VectorDimI

```cpp
typedef LatticeCore<dim>::VectorDimI model::LatticeVector< dim >::VectorDimI;
```


### typedef MatrixDimI

```cpp
typedef LatticeCore<dim>::MatrixDimI model::LatticeVector< dim >::MatrixDimI;
```


## Public Functions Documentation

### function base

```cpp
BaseType & base()
```


### function base

```cpp
const BaseType & base() const
```


### function LatticeVector

```cpp
LatticeVector(
    const LatticeType & lat
)
```


dvector in real space Constructs *this by mapping d to the lattice

dvector in real space Constructs *this by mapping d to the lattice


### function LatticeVector

```cpp
LatticeVector(
    const VectorDimD & d,
    const LatticeType & lat
)
```


dvector in real space Constructs *this by mapping d to the lattice

dvector in real space Constructs *this by mapping d to the lattice


### function LatticeVector

```cpp
LatticeVector(
    const VectorDimI & d,
    const LatticeType & lat
)
```


dvector in real space Constructs *this by mapping d to the lattice


### function operator+

```cpp
LatticeVectorType operator+(
    const LatticeVectorType & other
) const
```


### function operator+=

```cpp
LatticeVectorType & operator+=(
    const LatticeVectorType & other
)
```


### function operator-

```cpp
LatticeVectorType operator-(
    const LatticeVectorType & other
) const
```


### function operator-=

```cpp
LatticeVectorType & operator-=(
    const LatticeVectorType & other
)
```


### function operator*

```cpp
LatticeVectorType operator*(
    const long int & scalar
) const
```


### function dot

```cpp
long int dot(
    const ReciprocalLatticeVectorType & other
) const
```


### function cross

```cpp
ReciprocalLatticeDirectionType cross(
    const LatticeVectorType & other
) const
```


### function cartesian

```cpp
VectorDimD cartesian() const
```


### function LatticeVector

```cpp
LatticeVector(
    const Lattice< dim > & lat
)
```


### function LatticeVector

```cpp
LatticeVector(
    const VectorDimD & d,
    const Lattice< dim > & lat
)
```


### function LatticeVector

```cpp
template <typename OtherDerived >
inline LatticeVector(
    const Eigen::MatrixBase< OtherDerived > & other,
    const Lattice< dim > & lat
)
```


dvector in real space Constructs *this by mapping d to the lattice


### function d2contra

```cpp
static VectorDimI d2contra(
    const VectorDimD & d,
    const LatticeType & lat
)
```


## Public Attributes Documentation

### variable roundTol

```cpp
static constexpr double roundTol =FLT_EPSILON;
```


### variable lattice

```cpp
const LatticeType & lattice;
```


-------------------------------

Updated on 2026-07-28 at 15:02:37 +0000