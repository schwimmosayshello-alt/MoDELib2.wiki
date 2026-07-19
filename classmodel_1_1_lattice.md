---
title: model::Lattice

---

# model::Lattice



 [More...](#detailed-description)


`#include <Lattice.h>`

Inherits from [model::StaticID< Lattice< dim > >](Classes/classmodel_1_1_static_i_d.md), [model::StaticID< Lattice< dim > >](Classes/classmodel_1_1_static_i_d.md)

Inherited by [model::CSL< dim >](Classes/classmodel_1_1_c_s_l.md), [model::DSCL< dim >](Classes/classmodel_1_1_d_s_c_l.md), [model::SingleCrystalBase< dim >](Classes/structmodel_1_1_single_crystal_base.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDimD](Classes/classmodel_1_1_lattice.md#typedef-vectordimd)**  |
| typedef Eigen::Matrix< long int, dim, 1 > | **[VectorDimI](Classes/classmodel_1_1_lattice.md#typedef-vectordimi)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDimD](Classes/classmodel_1_1_lattice.md#typedef-matrixdimd)**  |
| typedef [LatticeVector](Classes/classmodel_1_1_lattice_vector.md)< dim > | **[LatticeVectorType](Classes/classmodel_1_1_lattice.md#typedef-latticevectortype)**  |
| typedef [LatticeDirection](Classes/structmodel_1_1_lattice_direction.md)< dim > | **[LatticeDirectionType](Classes/classmodel_1_1_lattice.md#typedef-latticedirectiontype)**  |
| typedef [RationalLatticeDirection](Classes/structmodel_1_1_rational_lattice_direction.md)< dim > | **[RationalLatticeDirectionType](Classes/classmodel_1_1_lattice.md#typedef-rationallatticedirectiontype)**  |
| typedef [ReciprocalLatticeVector](Classes/classmodel_1_1_reciprocal_lattice_vector.md)< dim > | **[ReciprocalLatticeVectorType](Classes/classmodel_1_1_lattice.md#typedef-reciprocallatticevectortype)**  |
| typedef [ReciprocalLatticeDirection](Classes/structmodel_1_1_reciprocal_lattice_direction.md)< dim > | **[ReciprocalLatticeDirectionType](Classes/classmodel_1_1_lattice.md#typedef-reciprocallatticedirectiontype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [MatrixDimD](Classes/classmodel_1_1_lattice.md#typedef-matrixdimd) | **[getLatticeBasis](Classes/classmodel_1_1_lattice.md#function-getlatticebasis)**(const [MatrixDimD](Classes/classmodel_1_1_lattice.md#typedef-matrixdimd) & A, const [MatrixDimD](Classes/classmodel_1_1_lattice.md#typedef-matrixdimd) & Q) |
| Eigen::Matrix< long int, dim, 1 > | **[rationalApproximation](Classes/classmodel_1_1_lattice.md#function-rationalapproximation)**([VectorDimD](Classes/classmodel_1_1_lattice.md#typedef-vectordimd) nd) |
| | **[Lattice](Classes/classmodel_1_1_lattice.md#function-lattice)**(const [MatrixDimD](Classes/classmodel_1_1_lattice.md#typedef-matrixdimd) & A, const [MatrixDimD](Classes/classmodel_1_1_lattice.md#typedef-matrixdimd) & Q) |
| [LatticeVectorType](Classes/classmodel_1_1_lattice.md#typedef-latticevectortype) | **[snapToLattice](Classes/classmodel_1_1_lattice.md#function-snaptolattice)**(const [VectorDimD](Classes/classmodel_1_1_lattice.md#typedef-vectordimd) & d) const |
| [LatticeDirectionType](Classes/classmodel_1_1_lattice.md#typedef-latticedirectiontype) | **[latticeDirection](Classes/classmodel_1_1_lattice.md#function-latticedirection)**(const [VectorDimD](Classes/classmodel_1_1_lattice.md#typedef-vectordimd) & d) const |
| [ReciprocalLatticeDirectionType](Classes/classmodel_1_1_lattice.md#typedef-reciprocallatticedirectiontype) | **[reciprocalLatticeDirection](Classes/classmodel_1_1_lattice.md#function-reciprocallatticedirection)**(const [VectorDimD](Classes/classmodel_1_1_lattice.md#typedef-vectordimd) & d) const |
| [RationalLatticeDirectionType](Classes/classmodel_1_1_lattice.md#typedef-rationallatticedirectiontype) | **[rationalLatticeDirection](Classes/classmodel_1_1_lattice.md#function-rationallatticedirection)**(const [VectorDimD](Classes/classmodel_1_1_lattice.md#typedef-vectordimd) & d, const typename [BestRationalApproximation::LongIntType](Classes/classmodel_1_1_best_rational_approximation.md#typedef-longinttype) & maxDen =1000) const |
| [LatticeVectorType](Classes/classmodel_1_1_lattice.md#typedef-latticevectortype) | **[latticeVector](Classes/classmodel_1_1_lattice.md#function-latticevector)**(const [VectorDimD](Classes/classmodel_1_1_lattice.md#typedef-vectordimd) & p) const |
| [ReciprocalLatticeVectorType](Classes/classmodel_1_1_lattice.md#typedef-reciprocallatticevectortype) | **[reciprocalLatticeVector](Classes/classmodel_1_1_lattice.md#function-reciprocallatticevector)**(const [VectorDimD](Classes/classmodel_1_1_lattice.md#typedef-vectordimd) & p) const |
| | **[Lattice](Classes/classmodel_1_1_lattice.md#function-lattice)**(const [MatrixDimD](Classes/classmodel_1_1_lattice.md#typedef-matrixdimd) & A, const [MatrixDimD](Classes/classmodel_1_1_lattice.md#typedef-matrixdimd) & Q =MatrixDimD::Identity()) |
| [LatticeDirection](Classes/structmodel_1_1_lattice_direction.md)< dim > | **[latticeDirection](Classes/classmodel_1_1_lattice.md#function-latticedirection)**(const [VectorDimD](Classes/classmodel_1_1_lattice.md#typedef-vectordimd) & d) const |
| template <typename OtherDerived \> <br>[LatticeDirection](Classes/structmodel_1_1_lattice_direction.md)< dim > | **[latticeDirection](Classes/classmodel_1_1_lattice.md#function-latticedirection)**(const Eigen::MatrixBase< OtherDerived > & other) const |
| [ReciprocalLatticeDirection](Classes/structmodel_1_1_reciprocal_lattice_direction.md)< dim > | **[reciprocalLatticeDirection](Classes/classmodel_1_1_lattice.md#function-reciprocallatticedirection)**(const [VectorDimD](Classes/classmodel_1_1_lattice.md#typedef-vectordimd) & d) const |
| [RationalLatticeDirection](Classes/structmodel_1_1_rational_lattice_direction.md)< dim > | **[rationalLatticeDirection](Classes/classmodel_1_1_lattice.md#function-rationallatticedirection)**(const [VectorDimD](Classes/classmodel_1_1_lattice.md#typedef-vectordimd) & d, const typename [BestRationalApproximation::LongIntType](Classes/classmodel_1_1_best_rational_approximation.md#typedef-longinttype) & maxDen =1000) const |
| template <typename OtherDerived \> <br>[LatticeVector](Classes/classmodel_1_1_lattice_vector.md)< dim > | **[latticeVector](Classes/classmodel_1_1_lattice.md#function-latticevector)**(const Eigen::MatrixBase< OtherDerived > & other) const |
| [LatticeVector](Classes/classmodel_1_1_lattice_vector.md)< dim > | **[latticeVector](Classes/classmodel_1_1_lattice.md#function-latticevector)**(const [VectorDimD](Classes/classmodel_1_1_lattice.md#typedef-vectordimd) & p) const |
| [ReciprocalLatticeVector](Classes/classmodel_1_1_reciprocal_lattice_vector.md)< dim > | **[reciprocalLatticeVector](Classes/classmodel_1_1_lattice.md#function-reciprocallatticevector)**(const [VectorDimD](Classes/classmodel_1_1_lattice.md#typedef-vectordimd) & p) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr double | **[roundTol](Classes/classmodel_1_1_lattice.md#variable-roundtol)**  |
| const [MatrixDimD](Classes/classmodel_1_1_lattice.md#typedef-matrixdimd) | **[latticeBasis](Classes/classmodel_1_1_lattice.md#variable-latticebasis)**  |
| const [MatrixDimD](Classes/classmodel_1_1_lattice.md#typedef-matrixdimd) | **[reciprocalBasis](Classes/classmodel_1_1_lattice.md#variable-reciprocalbasis)**  |
| const [MatrixDimD](Classes/classmodel_1_1_lattice.md#typedef-matrixdimd) | **[C2G](Classes/classmodel_1_1_lattice.md#variable-c2g)**  |

## Additional inherited members

**Public Functions inherited from [model::StaticID< Lattice< dim > >](Classes/classmodel_1_1_static_i_d.md)**

|                | Name           |
| -------------- | -------------- |
| | **[StaticID](Classes/classmodel_1_1_static_i_d.md#function-staticid)**() |
| | **[StaticID](Classes/classmodel_1_1_static_i_d.md#function-staticid)**(const [StaticID](Classes/classmodel_1_1_static_i_d.md) & ) |
| size_t | **[nextID](Classes/classmodel_1_1_static_i_d.md#function-nextid)**() |
| size_t & | **[get_count](Classes/classmodel_1_1_static_i_d.md#function-get-count)**() |
| void | **[set_count](Classes/classmodel_1_1_static_i_d.md#function-set-count)**(const size_t & newCount) |
| void | **[force_count](Classes/classmodel_1_1_static_i_d.md#function-force-count)**(const size_t & newCount) |
| void | **[set_increment](Classes/classmodel_1_1_static_i_d.md#function-set-increment)**(const size_t & newIncrement) |

**Public Attributes inherited from [model::StaticID< Lattice< dim > >](Classes/classmodel_1_1_static_i_d.md)**

|                | Name           |
| -------------- | -------------- |
| const size_t | **[sID](Classes/classmodel_1_1_static_i_d.md#variable-sid)** <br>The static ID of this.  |

**Public Functions inherited from [model::StaticID< Lattice< dim > >](Classes/classmodel_1_1_static_i_d.md)**

|                | Name           |
| -------------- | -------------- |
| | **[StaticID](Classes/classmodel_1_1_static_i_d.md#function-staticid)**() |
| | **[StaticID](Classes/classmodel_1_1_static_i_d.md#function-staticid)**(const [StaticID](Classes/classmodel_1_1_static_i_d.md) & ) |
| size_t | **[nextID](Classes/classmodel_1_1_static_i_d.md#function-nextid)**() |
| size_t & | **[get_count](Classes/classmodel_1_1_static_i_d.md#function-get-count)**() |
| void | **[set_count](Classes/classmodel_1_1_static_i_d.md#function-set-count)**(const size_t & newCount) |
| void | **[force_count](Classes/classmodel_1_1_static_i_d.md#function-force-count)**(const size_t & newCount) |
| void | **[set_increment](Classes/classmodel_1_1_static_i_d.md#function-set-increment)**(const size_t & newIncrement) |

**Public Attributes inherited from [model::StaticID< Lattice< dim > >](Classes/classmodel_1_1_static_i_d.md)**

|                | Name           |
| -------------- | -------------- |
| const size_t | **[sID](Classes/classmodel_1_1_static_i_d.md#variable-sid)** <br>The static ID of this.  |


## Detailed Description

```cpp
template <int dim>
class model::Lattice;
```

## Public Types Documentation

### typedef VectorDimD

```cpp
typedef Eigen::Matrix< double,dim,1> model::Lattice< dim >::VectorDimD;
```


### typedef VectorDimI

```cpp
typedef Eigen::Matrix<long int,dim,1> model::Lattice< dim >::VectorDimI;
```


### typedef MatrixDimD

```cpp
typedef Eigen::Matrix<double,dim,dim> model::Lattice< dim >::MatrixDimD;
```


### typedef LatticeVectorType

```cpp
typedef LatticeVector<dim> model::Lattice< dim >::LatticeVectorType;
```


### typedef LatticeDirectionType

```cpp
typedef LatticeDirection<dim> model::Lattice< dim >::LatticeDirectionType;
```


### typedef RationalLatticeDirectionType

```cpp
typedef RationalLatticeDirection<dim> model::Lattice< dim >::RationalLatticeDirectionType;
```


### typedef ReciprocalLatticeVectorType

```cpp
typedef ReciprocalLatticeVector<dim> model::Lattice< dim >::ReciprocalLatticeVectorType;
```


### typedef ReciprocalLatticeDirectionType

```cpp
typedef ReciprocalLatticeDirection<dim> model::Lattice< dim >::ReciprocalLatticeDirectionType;
```


## Public Functions Documentation

### function getLatticeBasis

```cpp
static MatrixDimD getLatticeBasis(
    const MatrixDimD & A,
    const MatrixDimD & Q
)
```


### function rationalApproximation

```cpp
static Eigen::Matrix< long int, dim, 1 > rationalApproximation(
    VectorDimD nd
)
```


### function Lattice

```cpp
Lattice(
    const MatrixDimD & A,
    const MatrixDimD & Q
)
```


### function snapToLattice

```cpp
LatticeVectorType snapToLattice(
    const VectorDimD & d
) const
```


### function latticeDirection

```cpp
LatticeDirectionType latticeDirection(
    const VectorDimD & d
) const
```


### function reciprocalLatticeDirection

```cpp
ReciprocalLatticeDirectionType reciprocalLatticeDirection(
    const VectorDimD & d
) const
```


### function rationalLatticeDirection

```cpp
RationalLatticeDirectionType rationalLatticeDirection(
    const VectorDimD & d,
    const typename BestRationalApproximation::LongIntType & maxDen =1000
) const
```


### function latticeVector

```cpp
LatticeVectorType latticeVector(
    const VectorDimD & p
) const
```


### function reciprocalLatticeVector

```cpp
ReciprocalLatticeVectorType reciprocalLatticeVector(
    const VectorDimD & p
) const
```


### function Lattice

```cpp
Lattice(
    const MatrixDimD & A,
    const MatrixDimD & Q =MatrixDimD::Identity()
)
```


### function latticeDirection

```cpp
LatticeDirection< dim > latticeDirection(
    const VectorDimD & d
) const
```


### function latticeDirection

```cpp
template <typename OtherDerived >
inline LatticeDirection< dim > latticeDirection(
    const Eigen::MatrixBase< OtherDerived > & other
) const
```


### function reciprocalLatticeDirection

```cpp
ReciprocalLatticeDirection< dim > reciprocalLatticeDirection(
    const VectorDimD & d
) const
```


### function rationalLatticeDirection

```cpp
RationalLatticeDirection< dim > rationalLatticeDirection(
    const VectorDimD & d,
    const typename BestRationalApproximation::LongIntType & maxDen =1000
) const
```


### function latticeVector

```cpp
template <typename OtherDerived >
inline LatticeVector< dim > latticeVector(
    const Eigen::MatrixBase< OtherDerived > & other
) const
```


### function latticeVector

```cpp
LatticeVector< dim > latticeVector(
    const VectorDimD & p
) const
```


### function reciprocalLatticeVector

```cpp
ReciprocalLatticeVector< dim > reciprocalLatticeVector(
    const VectorDimD & p
) const
```


## Public Attributes Documentation

### variable roundTol

```cpp
static constexpr double roundTol =FLT_EPSILON;
```


### variable latticeBasis

```cpp
const MatrixDimD latticeBasis;
```


### variable reciprocalBasis

```cpp
const MatrixDimD reciprocalBasis;
```


### variable C2G

```cpp
const MatrixDimD C2G;
```


-------------------------------

Updated on 2026-07-19 at 19:11:58 +0000