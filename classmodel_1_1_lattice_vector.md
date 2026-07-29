---

![Diagram](images/classmodel_1_1_lattice_vector__inherit__graph.jpg)
title: model::LatticeVector

---

# model::LatticeVector



 [More...](#detailed-description)


`#include <LatticeVector.h>`

Inherits from [model::LatticeVectorBase< dim >](classmodel_1_1_lattice_vector_base), Eigen::Matrix< LatticeCore< dim >::IntScalarType, dim, 1 >

Inherited by [model::LatticeDirection< dim >](structmodel_1_1_lattice_direction), [model::LatticeDirection< dim >](structmodel_1_1_lattice_direction)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [Lattice](classmodel_1_1_lattice)< dim > | **[LatticeType](classmodel_1_1_lattice_vector#typedef-latticetype)**  |
| typedef Eigen::Matrix< long int, dim, 1 > | **[BaseType](classmodel_1_1_lattice_vector#typedef-basetype)**  |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDimD](classmodel_1_1_lattice_vector#typedef-vectordimd)**  |
| typedef Eigen::Matrix< long int, dim, 1 > | **[VectorDimI](classmodel_1_1_lattice_vector#typedef-vectordimi)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDimD](classmodel_1_1_lattice_vector#typedef-matrixdimd)**  |
| typedef [LatticeVector](classmodel_1_1_lattice_vector)< dim > | **[LatticeVectorType](classmodel_1_1_lattice_vector#typedef-latticevectortype)**  |
| typedef [ReciprocalLatticeVector](classmodel_1_1_reciprocal_lattice_vector)< dim > | **[ReciprocalLatticeVectorType](classmodel_1_1_lattice_vector#typedef-reciprocallatticevectortype)**  |
| typedef [ReciprocalLatticeDirection](structmodel_1_1_reciprocal_lattice_direction)< dim > | **[ReciprocalLatticeDirectionType](classmodel_1_1_lattice_vector#typedef-reciprocallatticedirectiontype)**  |
| typedef [LatticeCore](structmodel_1_1_lattice_core)< dim >::[VectorDimD](classmodel_1_1_lattice_vector#typedef-vectordimd) | **[VectorDimD](classmodel_1_1_lattice_vector#typedef-vectordimd)**  |
| typedef [LatticeCore](structmodel_1_1_lattice_core)< dim >::[MatrixDimD](classmodel_1_1_lattice_vector#typedef-matrixdimd) | **[MatrixDimD](classmodel_1_1_lattice_vector#typedef-matrixdimd)**  |
| typedef [LatticeCore](structmodel_1_1_lattice_core)< dim >::[VectorDimI](classmodel_1_1_lattice_vector#typedef-vectordimi) | **[VectorDimI](classmodel_1_1_lattice_vector#typedef-vectordimi)**  |
| typedef [LatticeCore](structmodel_1_1_lattice_core)< dim >::[MatrixDimI](classmodel_1_1_lattice_vector_base#typedef-matrixdimi) | **[MatrixDimI](classmodel_1_1_lattice_vector#typedef-matrixdimi)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [BaseType](classmodel_1_1_lattice_vector#typedef-basetype) & | **[base](classmodel_1_1_lattice_vector#function-base)**() |
| const [BaseType](classmodel_1_1_lattice_vector#typedef-basetype) & | **[base](classmodel_1_1_lattice_vector#function-base)**() const |
| | **[LatticeVector](classmodel_1_1_lattice_vector#function-latticevector)**(const [LatticeType](classmodel_1_1_lattice_vector#typedef-latticetype) & lat) |
| | **[LatticeVector](classmodel_1_1_lattice_vector#function-latticevector)**(const [VectorDimD](classmodel_1_1_lattice_vector#typedef-vectordimd) & d, const [LatticeType](classmodel_1_1_lattice_vector#typedef-latticetype) & lat) |
| | **[LatticeVector](classmodel_1_1_lattice_vector#function-latticevector)**(const [VectorDimI](classmodel_1_1_lattice_vector#typedef-vectordimi) & d, const [LatticeType](classmodel_1_1_lattice_vector#typedef-latticetype) & lat) |
| [LatticeVectorType](classmodel_1_1_lattice_vector#typedef-latticevectortype) | **[operator+](classmodel_1_1_lattice_vector#function-operator+)**(const [LatticeVectorType](classmodel_1_1_lattice_vector#typedef-latticevectortype) & other) const |
| [LatticeVectorType](classmodel_1_1_lattice_vector#typedef-latticevectortype) & | **[operator+=](classmodel_1_1_lattice_vector#function-operator+=)**(const [LatticeVectorType](classmodel_1_1_lattice_vector#typedef-latticevectortype) & other) |
| [LatticeVectorType](classmodel_1_1_lattice_vector#typedef-latticevectortype) | **[operator-](classmodel_1_1_lattice_vector#function-operator-)**(const [LatticeVectorType](classmodel_1_1_lattice_vector#typedef-latticevectortype) & other) const |
| [LatticeVectorType](classmodel_1_1_lattice_vector#typedef-latticevectortype) & | **[operator-=](classmodel_1_1_lattice_vector#function-operator-=)**(const [LatticeVectorType](classmodel_1_1_lattice_vector#typedef-latticevectortype) & other) |
| [LatticeVectorType](classmodel_1_1_lattice_vector#typedef-latticevectortype) | **[operator*](classmodel_1_1_lattice_vector#function-operator*)**(const long int & scalar) const |
| long int | **[dot](classmodel_1_1_lattice_vector#function-dot)**(const [ReciprocalLatticeVectorType](classmodel_1_1_lattice_vector#typedef-reciprocallatticevectortype) & other) const |
| [ReciprocalLatticeDirectionType](classmodel_1_1_lattice_vector#typedef-reciprocallatticedirectiontype) | **[cross](classmodel_1_1_lattice_vector#function-cross)**(const [LatticeVectorType](classmodel_1_1_lattice_vector#typedef-latticevectortype) & other) const |
| [VectorDimD](classmodel_1_1_lattice_vector#typedef-vectordimd) | **[cartesian](classmodel_1_1_lattice_vector#function-cartesian)**() const |
| | **[LatticeVector](classmodel_1_1_lattice_vector#function-latticevector)**(const [Lattice](classmodel_1_1_lattice)< dim > & lat) |
| | **[LatticeVector](classmodel_1_1_lattice_vector#function-latticevector)**(const [VectorDimD](classmodel_1_1_lattice_vector#typedef-vectordimd) & d, const [Lattice](classmodel_1_1_lattice)< dim > & lat) |
| template <typename OtherDerived \> <br>| **[LatticeVector](classmodel_1_1_lattice_vector#function-latticevector)**(const Eigen::MatrixBase< OtherDerived > & other, const [Lattice](classmodel_1_1_lattice)< dim > & lat) |
| [VectorDimI](classmodel_1_1_lattice_vector#typedef-vectordimi) | **[d2contra](classmodel_1_1_lattice_vector#function-d2contra)**(const [VectorDimD](classmodel_1_1_lattice_vector#typedef-vectordimd) & d, const [LatticeType](classmodel_1_1_lattice_vector#typedef-latticetype) & lat) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr double | **[roundTol](classmodel_1_1_lattice_vector#variable-roundtol)**  |
| const [LatticeType](classmodel_1_1_lattice_vector#typedef-latticetype) & | **[lattice](classmodel_1_1_lattice_vector#variable-lattice)**  |

## Additional inherited members

**Public Types inherited from [model::LatticeVectorBase< dim >](classmodel_1_1_lattice_vector_base)**

|                | Name           |
| -------------- | -------------- |
| typedef [LatticeCore](structmodel_1_1_lattice_core)< dim >::[IntScalarType](classmodel_1_1_lattice_vector_base#typedef-intscalartype) | **[IntScalarType](classmodel_1_1_lattice_vector_base#typedef-intscalartype)**  |

**Public Functions inherited from [model::LatticeVectorBase< dim >](classmodel_1_1_lattice_vector_base)**

|                | Name           |
| -------------- | -------------- |
| | **[LatticeVectorBase](classmodel_1_1_lattice_vector_base#function-latticevectorbase)**(const [Lattice](classmodel_1_1_lattice)< dim > & lat) |
| | **[LatticeVectorBase](classmodel_1_1_lattice_vector_base#function-latticevectorbase)**(const [VectorDimD](classmodel_1_1_lattice_vector_base#typedef-vectordimd) & d, const [Lattice](classmodel_1_1_lattice)< dim > & lat) |
| template <typename OtherDerived \> <br>| **[LatticeVectorBase](classmodel_1_1_lattice_vector_base#function-latticevectorbase)**(const Eigen::MatrixBase< OtherDerived > & other, const [Lattice](classmodel_1_1_lattice)< dim > & lat) |
| | **[LatticeVectorBase](classmodel_1_1_lattice_vector_base#function-latticevectorbase)**(const [LatticeVectorBase](classmodel_1_1_lattice_vector_base)< dim > & other) =default |
| | **[LatticeVectorBase](classmodel_1_1_lattice_vector_base#function-latticevectorbase)**([LatticeVectorBase](classmodel_1_1_lattice_vector_base)< dim > && other) =default |
| [LatticeVectorBase](classmodel_1_1_lattice_vector_base)< dim > & | **[operator=](classmodel_1_1_lattice_vector_base#function-operator=)**(const [LatticeVectorBase](classmodel_1_1_lattice_vector_base)< dim > & other) |
| [LatticeVectorBase](classmodel_1_1_lattice_vector_base)< dim > & | **[operator=](classmodel_1_1_lattice_vector_base#function-operator=)**([LatticeVectorBase](classmodel_1_1_lattice_vector_base)< dim > && other) |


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

Updated on 2026-07-29 at 15:53:54 +0000
