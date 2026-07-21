---
title: model::DSCL

---

# model::DSCL



 [More...](#detailed-description)


`#include <DSCL.h>`

Inherits from [model::LatticeTransitionMatrix< dim >](Classes/structmodel_1_1_lattice_transition_matrix.md), [model::Lattice< dim >](Classes/classmodel_1_1_lattice.md), [model::RationalMatrix< dim >](Classes/classmodel_1_1_rational_matrix.md), [model::StaticID< Lattice< dim > >](Classes/classmodel_1_1_static_i_d.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DSCL](Classes/classmodel_1_1_d_s_c_l.md#function-dscl)**(const [LatticeType](Classes/classmodel_1_1_lattice.md) & A_in, const [LatticeType](Classes/classmodel_1_1_lattice.md) & B_in, const bool & useRLLL =true) |

## Additional inherited members

**Public Functions inherited from [model::LatticeTransitionMatrix< dim >](Classes/structmodel_1_1_lattice_transition_matrix.md)**

|                | Name           |
| -------------- | -------------- |
| [IntValueType](Classes/structmodel_1_1_lattice_transition_matrix.md#typedef-intvaluetype) | **[gcd](Classes/structmodel_1_1_lattice_transition_matrix.md#function-gcd)**(const [IntValueType](Classes/structmodel_1_1_lattice_transition_matrix.md#typedef-intvaluetype) & a, const [IntValueType](Classes/structmodel_1_1_lattice_transition_matrix.md#typedef-intvaluetype) & b) |
| [RationalMatrix](Classes/classmodel_1_1_rational_matrix.md)< dim > | **[getTransitionMatrix](Classes/structmodel_1_1_lattice_transition_matrix.md#function-gettransitionmatrix)**(const [LatticeType](Classes/structmodel_1_1_lattice_transition_matrix.md#typedef-latticetype) & A, const [LatticeType](Classes/structmodel_1_1_lattice_transition_matrix.md#typedef-latticetype) & B) |
| | **[LatticeTransitionMatrix](Classes/structmodel_1_1_lattice_transition_matrix.md#function-latticetransitionmatrix)**(const [LatticeType](Classes/structmodel_1_1_lattice_transition_matrix.md#typedef-latticetype) & A_in, const [LatticeType](Classes/structmodel_1_1_lattice_transition_matrix.md#typedef-latticetype) & B_in) |

**Public Types inherited from [model::Lattice< dim >](Classes/classmodel_1_1_lattice.md)**

|                | Name           |
| -------------- | -------------- |
| typedef [LatticeVector](Classes/classmodel_1_1_lattice_vector.md)< dim > | **[LatticeVectorType](Classes/classmodel_1_1_lattice.md#typedef-latticevectortype)**  |
| typedef [LatticeDirection](Classes/structmodel_1_1_lattice_direction.md)< dim > | **[LatticeDirectionType](Classes/classmodel_1_1_lattice.md#typedef-latticedirectiontype)**  |
| typedef [RationalLatticeDirection](Classes/structmodel_1_1_rational_lattice_direction.md)< dim > | **[RationalLatticeDirectionType](Classes/classmodel_1_1_lattice.md#typedef-rationallatticedirectiontype)**  |
| typedef [ReciprocalLatticeVector](Classes/classmodel_1_1_reciprocal_lattice_vector.md)< dim > | **[ReciprocalLatticeVectorType](Classes/classmodel_1_1_lattice.md#typedef-reciprocallatticevectortype)**  |
| typedef [ReciprocalLatticeDirection](Classes/structmodel_1_1_reciprocal_lattice_direction.md)< dim > | **[ReciprocalLatticeDirectionType](Classes/classmodel_1_1_lattice.md#typedef-reciprocallatticedirectiontype)**  |

**Public Functions inherited from [model::Lattice< dim >](Classes/classmodel_1_1_lattice.md)**

|                | Name           |
| -------------- | -------------- |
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

**Public Attributes inherited from [model::Lattice< dim >](Classes/classmodel_1_1_lattice.md)**

|                | Name           |
| -------------- | -------------- |
| constexpr double | **[roundTol](Classes/classmodel_1_1_lattice.md#variable-roundtol)**  |
| const [MatrixDimD](Classes/classmodel_1_1_lattice.md#typedef-matrixdimd) | **[latticeBasis](Classes/classmodel_1_1_lattice.md#variable-latticebasis)**  |
| const [MatrixDimD](Classes/classmodel_1_1_lattice.md#typedef-matrixdimd) | **[reciprocalBasis](Classes/classmodel_1_1_lattice.md#variable-reciprocalbasis)**  |
| const [MatrixDimD](Classes/classmodel_1_1_lattice.md#typedef-matrixdimd) | **[C2G](Classes/classmodel_1_1_lattice.md#variable-c2g)**  |

**Public Functions inherited from [model::RationalMatrix< dim >](Classes/classmodel_1_1_rational_matrix.md)**

|                | Name           |
| -------------- | -------------- |
| | **[RationalMatrix](Classes/classmodel_1_1_rational_matrix.md#function-rationalmatrix)**(const MatrixDimD & R) |
| | **[RationalMatrix](Classes/classmodel_1_1_rational_matrix.md#function-rationalmatrix)**(const MatrixDimD & R) |
| | **[RationalMatrix](Classes/classmodel_1_1_rational_matrix.md#function-rationalmatrix)**(const MatrixDimI & Rn, const IntScalarType & Rd) |
| MatrixDimD | **[asMatrix](Classes/classmodel_1_1_rational_matrix.md#function-asmatrix)**() const |

**Public Attributes inherited from [model::RationalMatrix< dim >](Classes/classmodel_1_1_rational_matrix.md)**

|                | Name           |
| -------------- | -------------- |
| const MatrixInt & | **[integerMatrix](Classes/classmodel_1_1_rational_matrix.md#variable-integermatrix)**  |
| const IntValueType & | **[sigma](Classes/classmodel_1_1_rational_matrix.md#variable-sigma)**  |
| const MatrixDimI & | **[integerMatrix](Classes/classmodel_1_1_rational_matrix.md#variable-integermatrix)**  |
| const IntScalarType & | **[mu](Classes/classmodel_1_1_rational_matrix.md#variable-mu)**  |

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
class model::DSCL;
```


Class template that computes the Displacement Shift Complete [Lattice](Classes/classmodel_1_1_lattice.md) ([DSCL](Classes/classmodel_1_1_d_s_c_l.md)) of two parent lattices using the Smith decomposition method [1].

[1] Coincidence Lattices and Associated Shear Transformations 

## Public Functions Documentation

### function DSCL

```cpp
DSCL(
    const LatticeType & A_in,
    const LatticeType & B_in,
    const bool & useRLLL =true
)
```


-------------------------------

Updated on 2026-07-21 at 18:47:52 +0000