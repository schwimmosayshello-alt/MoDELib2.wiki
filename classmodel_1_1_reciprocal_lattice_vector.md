---
title: model::ReciprocalLatticeVector

---

# model::ReciprocalLatticeVector



 [More...](#detailed-description)


`#include <ReciprocalLatticeVector.h>`

Inherits from [model::ReciprocalLatticeVectorBase< dim >](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md), Eigen::Matrix< LatticeCore< dim >::IntScalarType, dim, 1 >

Inherited by [model::ReciprocalLatticeDirection< 3 >](Classes/structmodel_1_1_reciprocal_lattice_direction.md), [model::ReciprocalLatticeDirection< 3 >](Classes/structmodel_1_1_reciprocal_lattice_direction.md), [model::ReciprocalLatticeDirection< dim >](Classes/structmodel_1_1_reciprocal_lattice_direction.md), [model::ReciprocalLatticeDirection< dim >](Classes/structmodel_1_1_reciprocal_lattice_direction.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< long int, dim, 1 > | **[BaseType](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-basetype)**  |
| typedef [Lattice](Classes/classmodel_1_1_lattice.md)< dim > | **[LatticeType](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-latticetype)**  |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDimD](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-vectordimd)**  |
| typedef Eigen::Matrix< long int, dim, 1 > | **[VectorDimI](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-vectordimi)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDimD](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-matrixdimd)**  |
| typedef [ReciprocalLatticeVector](Classes/classmodel_1_1_reciprocal_lattice_vector.md)< dim > | **[ReciprocalLatticeVectorType](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-reciprocallatticevectortype)**  |
| typedef [LatticeVector](Classes/classmodel_1_1_lattice_vector.md)< dim > | **[LatticeVectorType](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-latticevectortype)**  |
| typedef [LatticeDirection](Classes/structmodel_1_1_lattice_direction.md)< dim > | **[LatticeDirectionType](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-latticedirectiontype)**  |
| typedef [LatticeCore](Classes/structmodel_1_1_lattice_core.md)< dim >::[VectorDimD](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-vectordimd) | **[VectorDimD](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-vectordimd)**  |
| typedef [LatticeCore](Classes/structmodel_1_1_lattice_core.md)< dim >::[MatrixDimD](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-matrixdimd) | **[MatrixDimD](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-matrixdimd)**  |
| typedef [LatticeCore](Classes/structmodel_1_1_lattice_core.md)< dim >::[VectorDimI](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-vectordimi) | **[VectorDimI](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-vectordimi)**  |
| typedef [LatticeCore](Classes/structmodel_1_1_lattice_core.md)< dim >::[MatrixDimI](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#typedef-matrixdimi) | **[MatrixDimI](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-matrixdimi)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [BaseType](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-basetype) & | **[base](Classes/classmodel_1_1_reciprocal_lattice_vector.md#function-base)**() |
| const [BaseType](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-basetype) & | **[base](Classes/classmodel_1_1_reciprocal_lattice_vector.md#function-base)**() const |
| | **[ReciprocalLatticeVector](Classes/classmodel_1_1_reciprocal_lattice_vector.md#function-reciprocallatticevector)**(const [LatticeType](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-latticetype) & lat) |
| | **[ReciprocalLatticeVector](Classes/classmodel_1_1_reciprocal_lattice_vector.md#function-reciprocallatticevector)**(const [VectorDimD](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-vectordimd) & d, const [LatticeType](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-latticetype) & lat) |
| | **[ReciprocalLatticeVector](Classes/classmodel_1_1_reciprocal_lattice_vector.md#function-reciprocallatticevector)**(const [VectorDimI](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-vectordimi) & d, const [LatticeType](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-latticetype) & lat) |
| [ReciprocalLatticeVectorType](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-reciprocallatticevectortype) | **[operator+](Classes/classmodel_1_1_reciprocal_lattice_vector.md#function-operator+)**(const [ReciprocalLatticeVectorType](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-reciprocallatticevectortype) & other) const |
| [ReciprocalLatticeVectorType](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-reciprocallatticevectortype) & | **[operator+=](Classes/classmodel_1_1_reciprocal_lattice_vector.md#function-operator+=)**(const [ReciprocalLatticeVectorType](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-reciprocallatticevectortype) & other) |
| [ReciprocalLatticeVectorType](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-reciprocallatticevectortype) | **[operator-](Classes/classmodel_1_1_reciprocal_lattice_vector.md#function-operator-)**(const [ReciprocalLatticeVectorType](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-reciprocallatticevectortype) & other) const |
| [ReciprocalLatticeVectorType](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-reciprocallatticevectortype) & | **[operator-=](Classes/classmodel_1_1_reciprocal_lattice_vector.md#function-operator-=)**(const [ReciprocalLatticeVectorType](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-reciprocallatticevectortype) & other) |
| [ReciprocalLatticeVectorType](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-reciprocallatticevectortype) | **[operator*](Classes/classmodel_1_1_reciprocal_lattice_vector.md#function-operator*)**(const long int & scalar) const |
| long int | **[dot](Classes/classmodel_1_1_reciprocal_lattice_vector.md#function-dot)**(const [LatticeVectorType](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-latticevectortype) & other) const |
| [LatticeDirectionType](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-latticedirectiontype) | **[cross](Classes/classmodel_1_1_reciprocal_lattice_vector.md#function-cross)**(const [ReciprocalLatticeVectorType](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-reciprocallatticevectortype) & other) const |
| [VectorDimD](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-vectordimd) | **[cartesian](Classes/classmodel_1_1_reciprocal_lattice_vector.md#function-cartesian)**() const |
| double | **[planeSpacing](Classes/classmodel_1_1_reciprocal_lattice_vector.md#function-planespacing)**() const |
| [VectorDimD](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-vectordimd) | **[interplaneVector](Classes/classmodel_1_1_reciprocal_lattice_vector.md#function-interplanevector)**() const |
| long int | **[closestPlaneIndexOfPoint](Classes/classmodel_1_1_reciprocal_lattice_vector.md#function-closestplaneindexofpoint)**(const [VectorDimD](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-vectordimd) & P) const |
| long int | **[planeIndexOfPoint](Classes/classmodel_1_1_reciprocal_lattice_vector.md#function-planeindexofpoint)**(const [VectorDimD](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-vectordimd) & P) const |
| long int | **[planeIndexOfPoint](Classes/classmodel_1_1_reciprocal_lattice_vector.md#function-planeindexofpoint)**(const [LatticeVector](Classes/classmodel_1_1_lattice_vector.md)< dim > & P) const |
| | **[ReciprocalLatticeVector](Classes/classmodel_1_1_reciprocal_lattice_vector.md#function-reciprocallatticevector)**(const [Lattice](Classes/classmodel_1_1_lattice.md)< dim > & lat) |
| | **[ReciprocalLatticeVector](Classes/classmodel_1_1_reciprocal_lattice_vector.md#function-reciprocallatticevector)**(const [VectorDimD](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-vectordimd) & d, const [Lattice](Classes/classmodel_1_1_lattice.md)< dim > & lat) |
| template <typename OtherDerived \> <br>| **[ReciprocalLatticeVector](Classes/classmodel_1_1_reciprocal_lattice_vector.md#function-reciprocallatticevector)**(const Eigen::MatrixBase< OtherDerived > & other, const [Lattice](Classes/classmodel_1_1_lattice.md)< dim > & lat) |
| [VectorDimI](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-vectordimi) | **[d2cov](Classes/classmodel_1_1_reciprocal_lattice_vector.md#function-d2cov)**(const [VectorDimD](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-vectordimd) & d, const [LatticeType](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-latticetype) & lat) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr double | **[roundTol](Classes/classmodel_1_1_reciprocal_lattice_vector.md#variable-roundtol)**  |
| const [LatticeType](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-latticetype) & | **[lattice](Classes/classmodel_1_1_reciprocal_lattice_vector.md#variable-lattice)**  |

## Additional inherited members

**Public Types inherited from [model::ReciprocalLatticeVectorBase< dim >](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md)**

|                | Name           |
| -------------- | -------------- |
| typedef [LatticeCore](Classes/structmodel_1_1_lattice_core.md)< dim >::[IntScalarType](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#typedef-intscalartype) | **[IntScalarType](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#typedef-intscalartype)**  |

**Public Functions inherited from [model::ReciprocalLatticeVectorBase< dim >](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md)**

|                | Name           |
| -------------- | -------------- |
| | **[ReciprocalLatticeVectorBase](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#function-reciprocallatticevectorbase)**(const [Lattice](Classes/classmodel_1_1_lattice.md)< dim > & lat) |
| | **[ReciprocalLatticeVectorBase](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#function-reciprocallatticevectorbase)**(const [VectorDimD](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#typedef-vectordimd) & d, const [Lattice](Classes/classmodel_1_1_lattice.md)< dim > & lat) |
| template <typename OtherDerived \> <br>| **[ReciprocalLatticeVectorBase](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#function-reciprocallatticevectorbase)**(const Eigen::MatrixBase< OtherDerived > & other, const [Lattice](Classes/classmodel_1_1_lattice.md)< dim > & lat) |
| | **[ReciprocalLatticeVectorBase](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#function-reciprocallatticevectorbase)**(const [ReciprocalLatticeVectorBase](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md)< dim > & other) =default |
| | **[ReciprocalLatticeVectorBase](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#function-reciprocallatticevectorbase)**([ReciprocalLatticeVectorBase](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md)< dim > && other) =default |
| [ReciprocalLatticeVectorBase](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md)< dim > & | **[operator=](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#function-operator=)**(const [ReciprocalLatticeVectorBase](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md)< dim > & other) |
| [ReciprocalLatticeVectorBase](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md)< dim > & | **[operator=](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#function-operator=)**([ReciprocalLatticeVectorBase](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md)< dim > && other) |


## Detailed Description

```cpp
template <int dim>
class model::ReciprocalLatticeVector;
```

## Public Types Documentation

### typedef BaseType

```cpp
typedef Eigen::Matrix<long int,dim,1> model::ReciprocalLatticeVector< dim >::BaseType;
```


### typedef LatticeType

```cpp
typedef Lattice<dim> model::ReciprocalLatticeVector< dim >::LatticeType;
```


### typedef VectorDimD

```cpp
typedef Eigen::Matrix< double,dim,1> model::ReciprocalLatticeVector< dim >::VectorDimD;
```


### typedef VectorDimI

```cpp
typedef Eigen::Matrix<long int,dim,1> model::ReciprocalLatticeVector< dim >::VectorDimI;
```


### typedef MatrixDimD

```cpp
typedef Eigen::Matrix<double,dim,dim> model::ReciprocalLatticeVector< dim >::MatrixDimD;
```


### typedef ReciprocalLatticeVectorType

```cpp
typedef ReciprocalLatticeVector<dim> model::ReciprocalLatticeVector< dim >::ReciprocalLatticeVectorType;
```


### typedef LatticeVectorType

```cpp
typedef LatticeVector<dim> model::ReciprocalLatticeVector< dim >::LatticeVectorType;
```


### typedef LatticeDirectionType

```cpp
typedef LatticeDirection<dim> model::ReciprocalLatticeVector< dim >::LatticeDirectionType;
```


### typedef VectorDimD

```cpp
typedef LatticeCore<dim>::VectorDimD model::ReciprocalLatticeVector< dim >::VectorDimD;
```


### typedef MatrixDimD

```cpp
typedef LatticeCore<dim>::MatrixDimD model::ReciprocalLatticeVector< dim >::MatrixDimD;
```


### typedef VectorDimI

```cpp
typedef LatticeCore<dim>::VectorDimI model::ReciprocalLatticeVector< dim >::VectorDimI;
```


### typedef MatrixDimI

```cpp
typedef LatticeCore<dim>::MatrixDimI model::ReciprocalLatticeVector< dim >::MatrixDimI;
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


### function ReciprocalLatticeVector

```cpp
ReciprocalLatticeVector(
    const LatticeType & lat
)
```


dvector in real space Constructs *this by mapping d to the lattice

dvector in real space Constructs *this by mapping d to the lattice


### function ReciprocalLatticeVector

```cpp
ReciprocalLatticeVector(
    const VectorDimD & d,
    const LatticeType & lat
)
```


dvector in real space Constructs *this by mapping d to the lattice

dvector in real space Constructs *this by mapping d to the lattice


### function ReciprocalLatticeVector

```cpp
ReciprocalLatticeVector(
    const VectorDimI & d,
    const LatticeType & lat
)
```


dvector in real space Constructs *this by mapping d to the lattice


### function operator+

```cpp
ReciprocalLatticeVectorType operator+(
    const ReciprocalLatticeVectorType & other
) const
```


### function operator+=

```cpp
ReciprocalLatticeVectorType & operator+=(
    const ReciprocalLatticeVectorType & other
)
```


### function operator-

```cpp
ReciprocalLatticeVectorType operator-(
    const ReciprocalLatticeVectorType & other
) const
```


### function operator-=

```cpp
ReciprocalLatticeVectorType & operator-=(
    const ReciprocalLatticeVectorType & other
)
```


### function operator*

```cpp
ReciprocalLatticeVectorType operator*(
    const long int & scalar
) const
```


### function dot

```cpp
long int dot(
    const LatticeVectorType & other
) const
```


### function cross

```cpp
LatticeDirectionType cross(
    const ReciprocalLatticeVectorType & other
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
long int closestPlaneIndexOfPoint(
    const VectorDimD & P
) const
```


### function planeIndexOfPoint

```cpp
long int planeIndexOfPoint(
    const VectorDimD & P
) const
```


### function planeIndexOfPoint

```cpp
long int planeIndexOfPoint(
    const LatticeVector< dim > & P
) const
```


### function ReciprocalLatticeVector

```cpp
ReciprocalLatticeVector(
    const Lattice< dim > & lat
)
```


### function ReciprocalLatticeVector

```cpp
ReciprocalLatticeVector(
    const VectorDimD & d,
    const Lattice< dim > & lat
)
```


### function ReciprocalLatticeVector

```cpp
template <typename OtherDerived >
inline ReciprocalLatticeVector(
    const Eigen::MatrixBase< OtherDerived > & other,
    const Lattice< dim > & lat
)
```


dvector in real space Constructs *this by mapping d to the lattice


### function d2cov

```cpp
static VectorDimI d2cov(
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

Updated on 2026-07-28 at 14:36:36 +0000