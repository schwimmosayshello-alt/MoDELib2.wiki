---

![Diagram](images/classmodel_1_1_d_s_c_l__inherit__graph.jpg)
title: model::DSCL

---

# model::DSCL



 [More...](#detailed-description)


`#include <DSCL.h>`

Inherits from [model::LatticeTransitionMatrix< dim >](structmodel_1_1_lattice_transition_matrix), [model::Lattice< dim >](classmodel_1_1_lattice), [model::RationalMatrix< dim >](classmodel_1_1_rational_matrix), [model::StaticID< Lattice< dim > >](classmodel_1_1_static_i_d)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DSCL](classmodel_1_1_d_s_c_l#function-dscl)**(const [LatticeType](classmodel_1_1_lattice) & A_in, const [LatticeType](classmodel_1_1_lattice) & B_in, const bool & useRLLL =true) |

## Additional inherited members

**Public Functions inherited from [model::LatticeTransitionMatrix< dim >](structmodel_1_1_lattice_transition_matrix)**

|                | Name           |
| -------------- | -------------- |
| [IntValueType](structmodel_1_1_lattice_transition_matrix#typedef-intvaluetype) | **[gcd](structmodel_1_1_lattice_transition_matrix#function-gcd)**(const [IntValueType](structmodel_1_1_lattice_transition_matrix#typedef-intvaluetype) & a, const [IntValueType](structmodel_1_1_lattice_transition_matrix#typedef-intvaluetype) & b) |
| [RationalMatrix](classmodel_1_1_rational_matrix)< dim > | **[getTransitionMatrix](structmodel_1_1_lattice_transition_matrix#function-gettransitionmatrix)**(const [LatticeType](structmodel_1_1_lattice_transition_matrix#typedef-latticetype) & A, const [LatticeType](structmodel_1_1_lattice_transition_matrix#typedef-latticetype) & B) |
| | **[LatticeTransitionMatrix](structmodel_1_1_lattice_transition_matrix#function-latticetransitionmatrix)**(const [LatticeType](structmodel_1_1_lattice_transition_matrix#typedef-latticetype) & A_in, const [LatticeType](structmodel_1_1_lattice_transition_matrix#typedef-latticetype) & B_in) |

**Public Types inherited from [model::Lattice< dim >](classmodel_1_1_lattice)**

|                | Name           |
| -------------- | -------------- |
| typedef [LatticeVector](classmodel_1_1_lattice_vector)< dim > | **[LatticeVectorType](classmodel_1_1_lattice#typedef-latticevectortype)**  |
| typedef [LatticeDirection](structmodel_1_1_lattice_direction)< dim > | **[LatticeDirectionType](classmodel_1_1_lattice#typedef-latticedirectiontype)**  |
| typedef [RationalLatticeDirection](structmodel_1_1_rational_lattice_direction)< dim > | **[RationalLatticeDirectionType](classmodel_1_1_lattice#typedef-rationallatticedirectiontype)**  |
| typedef [ReciprocalLatticeVector](classmodel_1_1_reciprocal_lattice_vector)< dim > | **[ReciprocalLatticeVectorType](classmodel_1_1_lattice#typedef-reciprocallatticevectortype)**  |
| typedef [ReciprocalLatticeDirection](structmodel_1_1_reciprocal_lattice_direction)< dim > | **[ReciprocalLatticeDirectionType](classmodel_1_1_lattice#typedef-reciprocallatticedirectiontype)**  |

**Public Functions inherited from [model::Lattice< dim >](classmodel_1_1_lattice)**

|                | Name           |
| -------------- | -------------- |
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

**Public Attributes inherited from [model::Lattice< dim >](classmodel_1_1_lattice)**

|                | Name           |
| -------------- | -------------- |
| constexpr double | **[roundTol](classmodel_1_1_lattice#variable-roundtol)**  |
| const [MatrixDimD](classmodel_1_1_lattice#typedef-matrixdimd) | **[latticeBasis](classmodel_1_1_lattice#variable-latticebasis)**  |
| const [MatrixDimD](classmodel_1_1_lattice#typedef-matrixdimd) | **[reciprocalBasis](classmodel_1_1_lattice#variable-reciprocalbasis)**  |
| const [MatrixDimD](classmodel_1_1_lattice#typedef-matrixdimd) | **[C2G](classmodel_1_1_lattice#variable-c2g)**  |

**Public Functions inherited from [model::RationalMatrix< dim >](classmodel_1_1_rational_matrix)**

|                | Name           |
| -------------- | -------------- |
| | **[RationalMatrix](classmodel_1_1_rational_matrix#function-rationalmatrix)**(const MatrixDimD & R) |
| | **[RationalMatrix](classmodel_1_1_rational_matrix#function-rationalmatrix)**(const MatrixDimD & R) |
| | **[RationalMatrix](classmodel_1_1_rational_matrix#function-rationalmatrix)**(const MatrixDimI & Rn, const IntScalarType & Rd) |
| MatrixDimD | **[asMatrix](classmodel_1_1_rational_matrix#function-asmatrix)**() const |

**Public Attributes inherited from [model::RationalMatrix< dim >](classmodel_1_1_rational_matrix)**

|                | Name           |
| -------------- | -------------- |
| const MatrixInt & | **[integerMatrix](classmodel_1_1_rational_matrix#variable-integermatrix)**  |
| const IntValueType & | **[sigma](classmodel_1_1_rational_matrix#variable-sigma)**  |
| const MatrixDimI & | **[integerMatrix](classmodel_1_1_rational_matrix#variable-integermatrix)**  |
| const IntScalarType & | **[mu](classmodel_1_1_rational_matrix#variable-mu)**  |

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
class model::DSCL;
```


Class template that computes the Displacement Shift Complete [Lattice](classmodel_1_1_lattice) ([DSCL](classmodel_1_1_d_s_c_l)) of two parent lattices using the Smith decomposition method [1].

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

Updated on 2026-08-28 at 15:30:37 +0000
