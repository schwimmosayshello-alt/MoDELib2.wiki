---
title: model::LatticeDirection

---

# model::LatticeDirection



 [More...](#detailed-description)


`#include <LatticeDirection.h>`

Inherits from [model::LatticeVector< dim >](Classes/classmodel_1_1_lattice_vector.md), [model::LatticeVector< dim >](Classes/classmodel_1_1_lattice_vector.md), [model::LatticeVectorBase< dim >](Classes/classmodel_1_1_lattice_vector_base.md), Eigen::Matrix< LatticeCore< dim >::IntScalarType, dim, 1 >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [LatticeGCD](Classes/structmodel_1_1_lattice_g_c_d.md)< dim > | **[LatticeGCDType](Classes/structmodel_1_1_lattice_direction.md#typedef-latticegcdtype)**  |
| typedef [LatticeVector](Classes/classmodel_1_1_lattice_vector.md)< dim > | **[LatticeVectorType](Classes/structmodel_1_1_lattice_direction.md#typedef-latticevectortype)**  |
| typedef [ReciprocalLatticeVector](Classes/classmodel_1_1_reciprocal_lattice_vector.md)< dim > | **[ReciprocalLatticeVectorType](Classes/structmodel_1_1_lattice_direction.md#typedef-reciprocallatticevectortype)**  |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDimD](Classes/structmodel_1_1_lattice_direction.md#typedef-vectordimd)**  |
| typedef Eigen::Matrix< long int, dim, 1 > | **[VectorDimI](Classes/structmodel_1_1_lattice_direction.md#typedef-vectordimi)**  |
| typedef [LatticeCore](Classes/structmodel_1_1_lattice_core.md)< dim >::[IntScalarType](Classes/structmodel_1_1_lattice_direction.md#typedef-intscalartype) | **[IntScalarType](Classes/structmodel_1_1_lattice_direction.md#typedef-intscalartype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[LatticeDirection](Classes/structmodel_1_1_lattice_direction.md#function-latticedirection)**(const [LatticeVectorType](Classes/structmodel_1_1_lattice_direction.md#typedef-latticevectortype) & v) |
| | **[LatticeDirection](Classes/structmodel_1_1_lattice_direction.md#function-latticedirection)**(const [VectorDimI](Classes/structmodel_1_1_lattice_direction.md#typedef-vectordimi) & v, const [Lattice](Classes/classmodel_1_1_lattice.md)< dim > & lat) |
| | **[LatticeDirection](Classes/structmodel_1_1_lattice_direction.md#function-latticedirection)**(const [ReciprocalLatticeVectorType](Classes/structmodel_1_1_lattice_direction.md#typedef-reciprocallatticevectortype) & r1, const [ReciprocalLatticeVectorType](Classes/structmodel_1_1_lattice_direction.md#typedef-reciprocallatticevectortype) & r2) |
| [LatticeVectorType](Classes/structmodel_1_1_lattice_direction.md#typedef-latticevectortype) | **[snapToLattice](Classes/structmodel_1_1_lattice_direction.md#function-snaptolattice)**(const [VectorDimD](Classes/structmodel_1_1_lattice_direction.md#typedef-vectordimd) & dP) const |
| [VectorDimD](Classes/structmodel_1_1_lattice_direction.md#typedef-vectordimd) | **[snapToDirection](Classes/structmodel_1_1_lattice_direction.md#function-snaptodirection)**(const [VectorDimD](Classes/structmodel_1_1_lattice_direction.md#typedef-vectordimd) & dP) const |
| | **[LatticeDirection](Classes/structmodel_1_1_lattice_direction.md#function-latticedirection)**(const [LatticeVector](Classes/classmodel_1_1_lattice_vector.md)< dim > & v) |

## Additional inherited members

**Public Types inherited from [model::LatticeVector< dim >](Classes/classmodel_1_1_lattice_vector.md)**

|                | Name           |
| -------------- | -------------- |
| typedef [Lattice](Classes/classmodel_1_1_lattice.md)< dim > | **[LatticeType](Classes/classmodel_1_1_lattice_vector.md#typedef-latticetype)**  |
| typedef Eigen::Matrix< long int, dim, 1 > | **[BaseType](Classes/classmodel_1_1_lattice_vector.md#typedef-basetype)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDimD](Classes/classmodel_1_1_lattice_vector.md#typedef-matrixdimd)**  |
| typedef [ReciprocalLatticeDirection](Classes/structmodel_1_1_reciprocal_lattice_direction.md)< dim > | **[ReciprocalLatticeDirectionType](Classes/classmodel_1_1_lattice_vector.md#typedef-reciprocallatticedirectiontype)**  |
| typedef [LatticeCore](Classes/structmodel_1_1_lattice_core.md)< dim >::[MatrixDimD](Classes/classmodel_1_1_lattice_vector.md#typedef-matrixdimd) | **[MatrixDimD](Classes/classmodel_1_1_lattice_vector.md#typedef-matrixdimd)**  |
| typedef [LatticeCore](Classes/structmodel_1_1_lattice_core.md)< dim >::[MatrixDimI](Classes/classmodel_1_1_lattice_vector_base.md#typedef-matrixdimi) | **[MatrixDimI](Classes/classmodel_1_1_lattice_vector.md#typedef-matrixdimi)**  |

**Public Functions inherited from [model::LatticeVector< dim >](Classes/classmodel_1_1_lattice_vector.md)**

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

**Public Attributes inherited from [model::LatticeVector< dim >](Classes/classmodel_1_1_lattice_vector.md)**

|                | Name           |
| -------------- | -------------- |
| constexpr double | **[roundTol](Classes/classmodel_1_1_lattice_vector.md#variable-roundtol)**  |
| const [LatticeType](Classes/classmodel_1_1_lattice_vector.md#typedef-latticetype) & | **[lattice](Classes/classmodel_1_1_lattice_vector.md#variable-lattice)**  |

**Public Types inherited from [model::LatticeVector< dim >](Classes/classmodel_1_1_lattice_vector.md)**

|                | Name           |
| -------------- | -------------- |
| typedef [Lattice](Classes/classmodel_1_1_lattice.md)< dim > | **[LatticeType](Classes/classmodel_1_1_lattice_vector.md#typedef-latticetype)**  |
| typedef Eigen::Matrix< long int, dim, 1 > | **[BaseType](Classes/classmodel_1_1_lattice_vector.md#typedef-basetype)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDimD](Classes/classmodel_1_1_lattice_vector.md#typedef-matrixdimd)**  |
| typedef [ReciprocalLatticeDirection](Classes/structmodel_1_1_reciprocal_lattice_direction.md)< dim > | **[ReciprocalLatticeDirectionType](Classes/classmodel_1_1_lattice_vector.md#typedef-reciprocallatticedirectiontype)**  |
| typedef [LatticeCore](Classes/structmodel_1_1_lattice_core.md)< dim >::[MatrixDimD](Classes/classmodel_1_1_lattice_vector.md#typedef-matrixdimd) | **[MatrixDimD](Classes/classmodel_1_1_lattice_vector.md#typedef-matrixdimd)**  |
| typedef [LatticeCore](Classes/structmodel_1_1_lattice_core.md)< dim >::[MatrixDimI](Classes/classmodel_1_1_lattice_vector_base.md#typedef-matrixdimi) | **[MatrixDimI](Classes/classmodel_1_1_lattice_vector.md#typedef-matrixdimi)**  |

**Public Functions inherited from [model::LatticeVector< dim >](Classes/classmodel_1_1_lattice_vector.md)**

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

**Public Attributes inherited from [model::LatticeVector< dim >](Classes/classmodel_1_1_lattice_vector.md)**

|                | Name           |
| -------------- | -------------- |
| constexpr double | **[roundTol](Classes/classmodel_1_1_lattice_vector.md#variable-roundtol)**  |
| const [LatticeType](Classes/classmodel_1_1_lattice_vector.md#typedef-latticetype) & | **[lattice](Classes/classmodel_1_1_lattice_vector.md#variable-lattice)**  |

**Public Types inherited from [model::LatticeVectorBase< dim >](Classes/classmodel_1_1_lattice_vector_base.md)**

|                | Name           |
| -------------- | -------------- |
| typedef [LatticeCore](Classes/structmodel_1_1_lattice_core.md)< dim >::[MatrixDimD](Classes/classmodel_1_1_lattice_vector_base.md#typedef-matrixdimd) | **[MatrixDimD](Classes/classmodel_1_1_lattice_vector_base.md#typedef-matrixdimd)**  |
| typedef [LatticeCore](Classes/structmodel_1_1_lattice_core.md)< dim >::[MatrixDimI](Classes/classmodel_1_1_lattice_vector_base.md#typedef-matrixdimi) | **[MatrixDimI](Classes/classmodel_1_1_lattice_vector_base.md#typedef-matrixdimi)**  |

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
| [LatticeVectorBase](Classes/classmodel_1_1_lattice_vector_base.md)< dim > | **[operator+](Classes/classmodel_1_1_lattice_vector_base.md#function-operator+)**(const [LatticeVectorBase](Classes/classmodel_1_1_lattice_vector_base.md)< dim > & other) const |
| [LatticeVectorBase](Classes/classmodel_1_1_lattice_vector_base.md)< dim > & | **[operator+=](Classes/classmodel_1_1_lattice_vector_base.md#function-operator+=)**(const [LatticeVectorBase](Classes/classmodel_1_1_lattice_vector_base.md)< dim > & other) |
| [LatticeVectorBase](Classes/classmodel_1_1_lattice_vector_base.md)< dim > | **[operator-](Classes/classmodel_1_1_lattice_vector_base.md#function-operator-)**(const [LatticeVectorBase](Classes/classmodel_1_1_lattice_vector_base.md)< dim > & other) const |
| [LatticeVectorBase](Classes/classmodel_1_1_lattice_vector_base.md)< dim > & | **[operator-=](Classes/classmodel_1_1_lattice_vector_base.md#function-operator-=)**(const [LatticeVectorBase](Classes/classmodel_1_1_lattice_vector_base.md)< dim > & other) |
| [LatticeVectorBase](Classes/classmodel_1_1_lattice_vector_base.md)< dim > | **[operator*](Classes/classmodel_1_1_lattice_vector_base.md#function-operator*)**(const [IntScalarType](Classes/classmodel_1_1_lattice_vector_base.md#typedef-intscalartype) & scalar) const |
| [IntScalarType](Classes/classmodel_1_1_lattice_vector_base.md#typedef-intscalartype) | **[dot](Classes/classmodel_1_1_lattice_vector_base.md#function-dot)**(const [ReciprocalLatticeVectorBase](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md)< dim > & other) const |
| [VectorDimD](Classes/classmodel_1_1_lattice_vector_base.md#typedef-vectordimd) | **[cartesian](Classes/classmodel_1_1_lattice_vector_base.md#function-cartesian)**() const |

**Public Attributes inherited from [model::LatticeVectorBase< dim >](Classes/classmodel_1_1_lattice_vector_base.md)**

|                | Name           |
| -------------- | -------------- |
| const [Lattice](Classes/classmodel_1_1_lattice.md)< dim > & | **[lattice](Classes/classmodel_1_1_lattice_vector_base.md#variable-lattice)**  |


## Detailed Description

```cpp
template <int dim>
struct model::LatticeDirection;
```

## Public Types Documentation

### typedef LatticeGCDType

```cpp
typedef LatticeGCD<dim> model::LatticeDirection< dim >::LatticeGCDType;
```


### typedef LatticeVectorType

```cpp
typedef LatticeVector<dim> model::LatticeDirection< dim >::LatticeVectorType;
```


### typedef ReciprocalLatticeVectorType

```cpp
typedef ReciprocalLatticeVector<dim> model::LatticeDirection< dim >::ReciprocalLatticeVectorType;
```


### typedef VectorDimD

```cpp
typedef Eigen::Matrix<double,dim,1> model::LatticeDirection< dim >::VectorDimD;
```


### typedef VectorDimI

```cpp
typedef Eigen::Matrix<long int,dim,1> model::LatticeDirection< dim >::VectorDimI;
```


### typedef IntScalarType

```cpp
typedef LatticeCore<dim>::IntScalarType model::LatticeDirection< dim >::IntScalarType;
```


## Public Functions Documentation

### function LatticeDirection

```cpp
LatticeDirection(
    const LatticeVectorType & v
)
```


### function LatticeDirection

```cpp
LatticeDirection(
    const VectorDimI & v,
    const Lattice< dim > & lat
)
```


### function LatticeDirection

```cpp
LatticeDirection(
    const ReciprocalLatticeVectorType & r1,
    const ReciprocalLatticeVectorType & r2
)
```


### function snapToLattice

```cpp
LatticeVectorType snapToLattice(
    const VectorDimD & dP
) const
```


dPa cartesian input vector 

the closest lattice vector corresponding to the projection of dP on *this [LatticeDirection](Classes/structmodel_1_1_lattice_direction.md).


### function snapToDirection

```cpp
VectorDimD snapToDirection(
    const VectorDimD & dP
) const
```


### function LatticeDirection

```cpp
LatticeDirection(
    const LatticeVector< dim > & v
)
```


-------------------------------

Updated on 2026-07-23 at 17:38:50 +0000