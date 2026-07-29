---

![Diagram](images/classmodel_1_1_lattice__inherit__graph.jpg)
title: model::Lattice

---

# model::Lattice



 [More...](#detailed-description)


`#include <Lattice.h>`

Inherits from [model::StaticID< Lattice< dim > >](classmodel_1_1_static_i_d), [model::StaticID< Lattice< dim > >](classmodel_1_1_static_i_d)

Inherited by [model::CSL< dim >](classmodel_1_1_c_s_l), [model::DSCL< dim >](classmodel_1_1_d_s_c_l), [model::SingleCrystalBase< dim >](structmodel_1_1_single_crystal_base)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDimD](classmodel_1_1_lattice#typedef-vectordimd)**  |
| typedef Eigen::Matrix< long int, dim, 1 > | **[VectorDimI](classmodel_1_1_lattice#typedef-vectordimi)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDimD](classmodel_1_1_lattice#typedef-matrixdimd)**  |
| typedef [LatticeVector](classmodel_1_1_lattice_vector)< dim > | **[LatticeVectorType](classmodel_1_1_lattice#typedef-latticevectortype)**  |
| typedef [LatticeDirection](structmodel_1_1_lattice_direction)< dim > | **[LatticeDirectionType](classmodel_1_1_lattice#typedef-latticedirectiontype)**  |
| typedef [RationalLatticeDirection](structmodel_1_1_rational_lattice_direction)< dim > | **[RationalLatticeDirectionType](classmodel_1_1_lattice#typedef-rationallatticedirectiontype)**  |
| typedef [ReciprocalLatticeVector](classmodel_1_1_reciprocal_lattice_vector)< dim > | **[ReciprocalLatticeVectorType](classmodel_1_1_lattice#typedef-reciprocallatticevectortype)**  |
| typedef [ReciprocalLatticeDirection](structmodel_1_1_reciprocal_lattice_direction)< dim > | **[ReciprocalLatticeDirectionType](classmodel_1_1_lattice#typedef-reciprocallatticedirectiontype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [MatrixDimD](classmodel_1_1_lattice#typedef-matrixdimd) | **[getLatticeBasis](classmodel_1_1_lattice#function-getlatticebasis)**(const [MatrixDimD](classmodel_1_1_lattice#typedef-matrixdimd) & A, const [MatrixDimD](classmodel_1_1_lattice#typedef-matrixdimd) & Q) |
| Eigen::Matrix< long int, dim, 1 > | **[rationalApproximation](classmodel_1_1_lattice#function-rationalapproximation)**([VectorDimD](classmodel_1_1_lattice#typedef-vectordimd) nd) |
| | **[Lattice](classmodel_1_1_lattice#function-lattice)**(const [MatrixDimD](classmodel_1_1_lattice#typedef-matrixdimd) & A, const [MatrixDimD](classmodel_1_1_lattice#typedef-matrixdimd) & Q) |
| [LatticeVectorType](classmodel_1_1_lattice#typedef-latticevectortype) | **[snapToLattice](classmodel_1_1_lattice#function-snaptolattice)**(const [VectorDimD](classmodel_1_1_lattice#typedef-vectordimd) & d) const |
| [LatticeDirectionType](classmodel_1_1_lattice#typedef-latticedirectiontype) | **[latticeDirection](classmodel_1_1_lattice#function-latticedirection)**(const [VectorDimD](classmodel_1_1_lattice#typedef-vectordimd) & d) const |
| [ReciprocalLatticeDirectionType](classmodel_1_1_lattice#typedef-reciprocallatticedirectiontype) | **[reciprocalLatticeDirection](classmodel_1_1_lattice#function-reciprocallatticedirection)**(const [VectorDimD](classmodel_1_1_lattice#typedef-vectordimd) & d) const |
| [RationalLatticeDirectionType](classmodel_1_1_lattice#typedef-rationallatticedirectiontype) | **[rationalLatticeDirection](classmodel_1_1_lattice#function-rationallatticedirection)**(const [VectorDimD](classmodel_1_1_lattice#typedef-vectordimd) & d, const typename [BestRationalApproximation::LongIntType](classmodel_1_1_best_rational_approximation#typedef-longinttype) & maxDen =1000) const |
| [LatticeVectorType](classmodel_1_1_lattice#typedef-latticevectortype) | **[latticeVector](classmodel_1_1_lattice#function-latticevector)**(const [VectorDimD](classmodel_1_1_lattice#typedef-vectordimd) & p) const |
| [ReciprocalLatticeVectorType](classmodel_1_1_lattice#typedef-reciprocallatticevectortype) | **[reciprocalLatticeVector](classmodel_1_1_lattice#function-reciprocallatticevector)**(const [VectorDimD](classmodel_1_1_lattice#typedef-vectordimd) & p) const |
| | **[Lattice](classmodel_1_1_lattice#function-lattice)**(const [MatrixDimD](classmodel_1_1_lattice#typedef-matrixdimd) & A, const [MatrixDimD](classmodel_1_1_lattice#typedef-matrixdimd) & Q =MatrixDimD::Identity()) |
| [LatticeDirection](structmodel_1_1_lattice_direction)< dim > | **[latticeDirection](classmodel_1_1_lattice#function-latticedirection)**(const [VectorDimD](classmodel_1_1_lattice#typedef-vectordimd) & d) const |
| template <typename OtherDerived \> <br>[LatticeDirection](structmodel_1_1_lattice_direction)< dim > | **[latticeDirection](classmodel_1_1_lattice#function-latticedirection)**(const Eigen::MatrixBase< OtherDerived > & other) const |
| [ReciprocalLatticeDirection](structmodel_1_1_reciprocal_lattice_direction)< dim > | **[reciprocalLatticeDirection](classmodel_1_1_lattice#function-reciprocallatticedirection)**(const [VectorDimD](classmodel_1_1_lattice#typedef-vectordimd) & d) const |
| [RationalLatticeDirection](structmodel_1_1_rational_lattice_direction)< dim > | **[rationalLatticeDirection](classmodel_1_1_lattice#function-rationallatticedirection)**(const [VectorDimD](classmodel_1_1_lattice#typedef-vectordimd) & d, const typename [BestRationalApproximation::LongIntType](classmodel_1_1_best_rational_approximation#typedef-longinttype) & maxDen =1000) const |
| template <typename OtherDerived \> <br>[LatticeVector](classmodel_1_1_lattice_vector)< dim > | **[latticeVector](classmodel_1_1_lattice#function-latticevector)**(const Eigen::MatrixBase< OtherDerived > & other) const |
| [LatticeVector](classmodel_1_1_lattice_vector)< dim > | **[latticeVector](classmodel_1_1_lattice#function-latticevector)**(const [VectorDimD](classmodel_1_1_lattice#typedef-vectordimd) & p) const |
| [ReciprocalLatticeVector](classmodel_1_1_reciprocal_lattice_vector)< dim > | **[reciprocalLatticeVector](classmodel_1_1_lattice#function-reciprocallatticevector)**(const [VectorDimD](classmodel_1_1_lattice#typedef-vectordimd) & p) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr double | **[roundTol](classmodel_1_1_lattice#variable-roundtol)**  |
| const [MatrixDimD](classmodel_1_1_lattice#typedef-matrixdimd) | **[latticeBasis](classmodel_1_1_lattice#variable-latticebasis)**  |
| const [MatrixDimD](classmodel_1_1_lattice#typedef-matrixdimd) | **[reciprocalBasis](classmodel_1_1_lattice#variable-reciprocalbasis)**  |
| const [MatrixDimD](classmodel_1_1_lattice#typedef-matrixdimd) | **[C2G](classmodel_1_1_lattice#variable-c2g)**  |

## Additional inherited members

**Public Functions inherited from [model::StaticID< Lattice< dim > >](classmodel_1_1_static_i_d)**

|                | Name           |
| -------------- | -------------- |
| | **[StaticID](classmodel_1_1_static_i_d#function-staticid)**() |
| | **[StaticID](classmodel_1_1_static_i_d#function-staticid)**(const [StaticID](classmodel_1_1_static_i_d) & ) |
| size_t | **[nextID](classmodel_1_1_static_i_d#function-nextid)**() |
| size_t & | **[get_count](classmodel_1_1_static_i_d#function-get-count)**() |
| void | **[set_count](classmodel_1_1_static_i_d#function-set-count)**(const size_t & newCount) |
| void | **[force_count](classmodel_1_1_static_i_d#function-force-count)**(const size_t & newCount) |
| void | **[set_increment](classmodel_1_1_static_i_d#function-set-increment)**(const size_t & newIncrement) |

**Public Attributes inherited from [model::StaticID< Lattice< dim > >](classmodel_1_1_static_i_d)**

|                | Name           |
| -------------- | -------------- |
| const size_t | **[sID](classmodel_1_1_static_i_d#variable-sid)** <br>The static ID of this.  |

**Public Functions inherited from [model::StaticID< Lattice< dim > >](classmodel_1_1_static_i_d)**

|                | Name           |
| -------------- | -------------- |
| | **[StaticID](classmodel_1_1_static_i_d#function-staticid)**() |
| | **[StaticID](classmodel_1_1_static_i_d#function-staticid)**(const [StaticID](classmodel_1_1_static_i_d) & ) |
| size_t | **[nextID](classmodel_1_1_static_i_d#function-nextid)**() |
| size_t & | **[get_count](classmodel_1_1_static_i_d#function-get-count)**() |
| void | **[set_count](classmodel_1_1_static_i_d#function-set-count)**(const size_t & newCount) |
| void | **[force_count](classmodel_1_1_static_i_d#function-force-count)**(const size_t & newCount) |
| void | **[set_increment](classmodel_1_1_static_i_d#function-set-increment)**(const size_t & newIncrement) |

**Public Attributes inherited from [model::StaticID< Lattice< dim > >](classmodel_1_1_static_i_d)**

|                | Name           |
| -------------- | -------------- |
| const size_t | **[sID](classmodel_1_1_static_i_d#variable-sid)** <br>The static ID of this.  |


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

Updated on 2026-07-29 at 15:47:13 +0000
