---

![Diagram](images/classmodel_1_1_reciprocal_lattice_vector__inherit__graph.jpg)
title: model::ReciprocalLatticeVector

---

# model::ReciprocalLatticeVector



 [More...](#detailed-description)


`#include <ReciprocalLatticeVector.h>`

Inherits from [model::ReciprocalLatticeVectorBase< dim >](classmodel_1_1_reciprocal_lattice_vector_base), Eigen::Matrix< LatticeCore< dim >::IntScalarType, dim, 1 >

Inherited by [model::ReciprocalLatticeDirection< 3 >](structmodel_1_1_reciprocal_lattice_direction), [model::ReciprocalLatticeDirection< 3 >](structmodel_1_1_reciprocal_lattice_direction), [model::ReciprocalLatticeDirection< dim >](structmodel_1_1_reciprocal_lattice_direction), [model::ReciprocalLatticeDirection< dim >](structmodel_1_1_reciprocal_lattice_direction)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< long int, dim, 1 > | **[BaseType](classmodel_1_1_reciprocal_lattice_vector#typedef-basetype)**  |
| typedef [Lattice](classmodel_1_1_lattice)< dim > | **[LatticeType](classmodel_1_1_reciprocal_lattice_vector#typedef-latticetype)**  |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDimD](classmodel_1_1_reciprocal_lattice_vector#typedef-vectordimd)**  |
| typedef Eigen::Matrix< long int, dim, 1 > | **[VectorDimI](classmodel_1_1_reciprocal_lattice_vector#typedef-vectordimi)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDimD](classmodel_1_1_reciprocal_lattice_vector#typedef-matrixdimd)**  |
| typedef [ReciprocalLatticeVector](classmodel_1_1_reciprocal_lattice_vector)< dim > | **[ReciprocalLatticeVectorType](classmodel_1_1_reciprocal_lattice_vector#typedef-reciprocallatticevectortype)**  |
| typedef [LatticeVector](classmodel_1_1_lattice_vector)< dim > | **[LatticeVectorType](classmodel_1_1_reciprocal_lattice_vector#typedef-latticevectortype)**  |
| typedef [LatticeDirection](structmodel_1_1_lattice_direction)< dim > | **[LatticeDirectionType](classmodel_1_1_reciprocal_lattice_vector#typedef-latticedirectiontype)**  |
| typedef [LatticeCore](structmodel_1_1_lattice_core)< dim >::[VectorDimD](classmodel_1_1_reciprocal_lattice_vector#typedef-vectordimd) | **[VectorDimD](classmodel_1_1_reciprocal_lattice_vector#typedef-vectordimd)**  |
| typedef [LatticeCore](structmodel_1_1_lattice_core)< dim >::[MatrixDimD](classmodel_1_1_reciprocal_lattice_vector#typedef-matrixdimd) | **[MatrixDimD](classmodel_1_1_reciprocal_lattice_vector#typedef-matrixdimd)**  |
| typedef [LatticeCore](structmodel_1_1_lattice_core)< dim >::[VectorDimI](classmodel_1_1_reciprocal_lattice_vector#typedef-vectordimi) | **[VectorDimI](classmodel_1_1_reciprocal_lattice_vector#typedef-vectordimi)**  |
| typedef [LatticeCore](structmodel_1_1_lattice_core)< dim >::[MatrixDimI](classmodel_1_1_reciprocal_lattice_vector_base#typedef-matrixdimi) | **[MatrixDimI](classmodel_1_1_reciprocal_lattice_vector#typedef-matrixdimi)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [BaseType](classmodel_1_1_reciprocal_lattice_vector#typedef-basetype) & | **[base](classmodel_1_1_reciprocal_lattice_vector#function-base)**() |
| const [BaseType](classmodel_1_1_reciprocal_lattice_vector#typedef-basetype) & | **[base](classmodel_1_1_reciprocal_lattice_vector#function-base)**() const |
| | **[ReciprocalLatticeVector](classmodel_1_1_reciprocal_lattice_vector#function-reciprocallatticevector)**(const [LatticeType](classmodel_1_1_reciprocal_lattice_vector#typedef-latticetype) & lat) |
| | **[ReciprocalLatticeVector](classmodel_1_1_reciprocal_lattice_vector#function-reciprocallatticevector)**(const [VectorDimD](classmodel_1_1_reciprocal_lattice_vector#typedef-vectordimd) & d, const [LatticeType](classmodel_1_1_reciprocal_lattice_vector#typedef-latticetype) & lat) |
| | **[ReciprocalLatticeVector](classmodel_1_1_reciprocal_lattice_vector#function-reciprocallatticevector)**(const [VectorDimI](classmodel_1_1_reciprocal_lattice_vector#typedef-vectordimi) & d, const [LatticeType](classmodel_1_1_reciprocal_lattice_vector#typedef-latticetype) & lat) |
| [ReciprocalLatticeVectorType](classmodel_1_1_reciprocal_lattice_vector#typedef-reciprocallatticevectortype) | **[operator+](classmodel_1_1_reciprocal_lattice_vector#function-operator+)**(const [ReciprocalLatticeVectorType](classmodel_1_1_reciprocal_lattice_vector#typedef-reciprocallatticevectortype) & other) const |
| [ReciprocalLatticeVectorType](classmodel_1_1_reciprocal_lattice_vector#typedef-reciprocallatticevectortype) & | **[operator+=](classmodel_1_1_reciprocal_lattice_vector#function-operator+=)**(const [ReciprocalLatticeVectorType](classmodel_1_1_reciprocal_lattice_vector#typedef-reciprocallatticevectortype) & other) |
| [ReciprocalLatticeVectorType](classmodel_1_1_reciprocal_lattice_vector#typedef-reciprocallatticevectortype) | **[operator-](classmodel_1_1_reciprocal_lattice_vector#function-operator-)**(const [ReciprocalLatticeVectorType](classmodel_1_1_reciprocal_lattice_vector#typedef-reciprocallatticevectortype) & other) const |
| [ReciprocalLatticeVectorType](classmodel_1_1_reciprocal_lattice_vector#typedef-reciprocallatticevectortype) & | **[operator-=](classmodel_1_1_reciprocal_lattice_vector#function-operator-=)**(const [ReciprocalLatticeVectorType](classmodel_1_1_reciprocal_lattice_vector#typedef-reciprocallatticevectortype) & other) |
| [ReciprocalLatticeVectorType](classmodel_1_1_reciprocal_lattice_vector#typedef-reciprocallatticevectortype) | **[operator*](classmodel_1_1_reciprocal_lattice_vector#function-operator*)**(const long int & scalar) const |
| long int | **[dot](classmodel_1_1_reciprocal_lattice_vector#function-dot)**(const [LatticeVectorType](classmodel_1_1_reciprocal_lattice_vector#typedef-latticevectortype) & other) const |
| [LatticeDirectionType](classmodel_1_1_reciprocal_lattice_vector#typedef-latticedirectiontype) | **[cross](classmodel_1_1_reciprocal_lattice_vector#function-cross)**(const [ReciprocalLatticeVectorType](classmodel_1_1_reciprocal_lattice_vector#typedef-reciprocallatticevectortype) & other) const |
| [VectorDimD](classmodel_1_1_reciprocal_lattice_vector#typedef-vectordimd) | **[cartesian](classmodel_1_1_reciprocal_lattice_vector#function-cartesian)**() const |
| double | **[planeSpacing](classmodel_1_1_reciprocal_lattice_vector#function-planespacing)**() const |
| [VectorDimD](classmodel_1_1_reciprocal_lattice_vector#typedef-vectordimd) | **[interplaneVector](classmodel_1_1_reciprocal_lattice_vector#function-interplanevector)**() const |
| long int | **[closestPlaneIndexOfPoint](classmodel_1_1_reciprocal_lattice_vector#function-closestplaneindexofpoint)**(const [VectorDimD](classmodel_1_1_reciprocal_lattice_vector#typedef-vectordimd) & P) const |
| long int | **[planeIndexOfPoint](classmodel_1_1_reciprocal_lattice_vector#function-planeindexofpoint)**(const [VectorDimD](classmodel_1_1_reciprocal_lattice_vector#typedef-vectordimd) & P) const |
| long int | **[planeIndexOfPoint](classmodel_1_1_reciprocal_lattice_vector#function-planeindexofpoint)**(const [LatticeVector](classmodel_1_1_lattice_vector)< dim > & P) const |
| | **[ReciprocalLatticeVector](classmodel_1_1_reciprocal_lattice_vector#function-reciprocallatticevector)**(const [Lattice](classmodel_1_1_lattice)< dim > & lat) |
| | **[ReciprocalLatticeVector](classmodel_1_1_reciprocal_lattice_vector#function-reciprocallatticevector)**(const [VectorDimD](classmodel_1_1_reciprocal_lattice_vector#typedef-vectordimd) & d, const [Lattice](classmodel_1_1_lattice)< dim > & lat) |
| template <typename OtherDerived \> <br>| **[ReciprocalLatticeVector](classmodel_1_1_reciprocal_lattice_vector#function-reciprocallatticevector)**(const Eigen::MatrixBase< OtherDerived > & other, const [Lattice](classmodel_1_1_lattice)< dim > & lat) |
| [VectorDimI](classmodel_1_1_reciprocal_lattice_vector#typedef-vectordimi) | **[d2cov](classmodel_1_1_reciprocal_lattice_vector#function-d2cov)**(const [VectorDimD](classmodel_1_1_reciprocal_lattice_vector#typedef-vectordimd) & d, const [LatticeType](classmodel_1_1_reciprocal_lattice_vector#typedef-latticetype) & lat) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr double | **[roundTol](classmodel_1_1_reciprocal_lattice_vector#variable-roundtol)**  |
| const [LatticeType](classmodel_1_1_reciprocal_lattice_vector#typedef-latticetype) & | **[lattice](classmodel_1_1_reciprocal_lattice_vector#variable-lattice)**  |

## Additional inherited members

**Public Types inherited from [model::ReciprocalLatticeVectorBase< dim >](classmodel_1_1_reciprocal_lattice_vector_base)**

|                | Name           |
| -------------- | -------------- |
| typedef [LatticeCore](structmodel_1_1_lattice_core)< dim >::[IntScalarType](classmodel_1_1_reciprocal_lattice_vector_base#typedef-intscalartype) | **[IntScalarType](classmodel_1_1_reciprocal_lattice_vector_base#typedef-intscalartype)**  |

**Public Functions inherited from [model::ReciprocalLatticeVectorBase< dim >](classmodel_1_1_reciprocal_lattice_vector_base)**

|                | Name           |
| -------------- | -------------- |
| | **[ReciprocalLatticeVectorBase](classmodel_1_1_reciprocal_lattice_vector_base#function-reciprocallatticevectorbase)**(const [Lattice](classmodel_1_1_lattice)< dim > & lat) |
| | **[ReciprocalLatticeVectorBase](classmodel_1_1_reciprocal_lattice_vector_base#function-reciprocallatticevectorbase)**(const [VectorDimD](classmodel_1_1_reciprocal_lattice_vector_base#typedef-vectordimd) & d, const [Lattice](classmodel_1_1_lattice)< dim > & lat) |
| template <typename OtherDerived \> <br>| **[ReciprocalLatticeVectorBase](classmodel_1_1_reciprocal_lattice_vector_base#function-reciprocallatticevectorbase)**(const Eigen::MatrixBase< OtherDerived > & other, const [Lattice](classmodel_1_1_lattice)< dim > & lat) |
| | **[ReciprocalLatticeVectorBase](classmodel_1_1_reciprocal_lattice_vector_base#function-reciprocallatticevectorbase)**(const [ReciprocalLatticeVectorBase](classmodel_1_1_reciprocal_lattice_vector_base)< dim > & other) =default |
| | **[ReciprocalLatticeVectorBase](classmodel_1_1_reciprocal_lattice_vector_base#function-reciprocallatticevectorbase)**([ReciprocalLatticeVectorBase](classmodel_1_1_reciprocal_lattice_vector_base)< dim > && other) =default |
| [ReciprocalLatticeVectorBase](classmodel_1_1_reciprocal_lattice_vector_base)< dim > & | **[operator=](classmodel_1_1_reciprocal_lattice_vector_base#function-operator=)**(const [ReciprocalLatticeVectorBase](classmodel_1_1_reciprocal_lattice_vector_base)< dim > & other) |
| [ReciprocalLatticeVectorBase](classmodel_1_1_reciprocal_lattice_vector_base)< dim > & | **[operator=](classmodel_1_1_reciprocal_lattice_vector_base#function-operator=)**([ReciprocalLatticeVectorBase](classmodel_1_1_reciprocal_lattice_vector_base)< dim > && other) |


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

Updated on 2026-08-28 at 17:55:27 +0000
