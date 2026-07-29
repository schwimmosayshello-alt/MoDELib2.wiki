---

![Diagram](images/structmodel_1_1_reciprocal_lattice_direction__inherit__graph.jpg)
title: model::ReciprocalLatticeDirection

---

# model::ReciprocalLatticeDirection



 [More...](#detailed-description)


`#include <ReciprocalLatticeDirection.h>`

Inherits from [model::ReciprocalLatticeVector< dim >](classmodel_1_1_reciprocal_lattice_vector), [model::ReciprocalLatticeVector< dim >](classmodel_1_1_reciprocal_lattice_vector), [model::ReciprocalLatticeVectorBase< dim >](classmodel_1_1_reciprocal_lattice_vector_base), Eigen::Matrix< LatticeCore< dim >::IntScalarType, dim, 1 >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [LatticeGCD](structmodel_1_1_lattice_g_c_d)< dim > | **[LatticeGCDType](structmodel_1_1_reciprocal_lattice_direction#typedef-latticegcdtype)**  |
| typedef [LatticeVector](classmodel_1_1_lattice_vector)< dim > | **[LatticeVectorType](structmodel_1_1_reciprocal_lattice_direction#typedef-latticevectortype)**  |
| typedef [ReciprocalLatticeVector](classmodel_1_1_reciprocal_lattice_vector)< dim > | **[ReciprocalLatticeVectorType](structmodel_1_1_reciprocal_lattice_direction#typedef-reciprocallatticevectortype)**  |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDimD](structmodel_1_1_reciprocal_lattice_direction#typedef-vectordimd)**  |
| typedef Eigen::Matrix< long int, dim, 1 > | **[VectorDimI](structmodel_1_1_reciprocal_lattice_direction#typedef-vectordimi)**  |
| typedef [LatticeCore](structmodel_1_1_lattice_core)< dim >::[IntScalarType](structmodel_1_1_reciprocal_lattice_direction#typedef-intscalartype) | **[IntScalarType](structmodel_1_1_reciprocal_lattice_direction#typedef-intscalartype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[ReciprocalLatticeDirection](structmodel_1_1_reciprocal_lattice_direction#function-reciprocallatticedirection)**(const [ReciprocalLatticeVectorType](structmodel_1_1_reciprocal_lattice_direction#typedef-reciprocallatticevectortype) & v) |
| | **[ReciprocalLatticeDirection](structmodel_1_1_reciprocal_lattice_direction#function-reciprocallatticedirection)**(const [VectorDimI](structmodel_1_1_reciprocal_lattice_direction#typedef-vectordimi) & v, const [Lattice](classmodel_1_1_lattice)< dim > & lat) |
| | **[ReciprocalLatticeDirection](structmodel_1_1_reciprocal_lattice_direction#function-reciprocallatticedirection)**(const [LatticeVectorType](structmodel_1_1_reciprocal_lattice_direction#typedef-latticevectortype) & v1, const [LatticeVectorType](structmodel_1_1_reciprocal_lattice_direction#typedef-latticevectortype) & v2) |
| | **[ReciprocalLatticeDirection](structmodel_1_1_reciprocal_lattice_direction#function-reciprocallatticedirection)**(const [ReciprocalLatticeVector](classmodel_1_1_reciprocal_lattice_vector)< dim > & v) |

## Additional inherited members

**Public Types inherited from [model::ReciprocalLatticeVector< dim >](classmodel_1_1_reciprocal_lattice_vector)**

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< long int, dim, 1 > | **[BaseType](classmodel_1_1_reciprocal_lattice_vector#typedef-basetype)**  |
| typedef [Lattice](classmodel_1_1_lattice)< dim > | **[LatticeType](classmodel_1_1_reciprocal_lattice_vector#typedef-latticetype)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDimD](classmodel_1_1_reciprocal_lattice_vector#typedef-matrixdimd)**  |
| typedef [LatticeDirection](structmodel_1_1_lattice_direction)< dim > | **[LatticeDirectionType](classmodel_1_1_reciprocal_lattice_vector#typedef-latticedirectiontype)**  |
| typedef [LatticeCore](structmodel_1_1_lattice_core)< dim >::[MatrixDimD](classmodel_1_1_reciprocal_lattice_vector#typedef-matrixdimd) | **[MatrixDimD](classmodel_1_1_reciprocal_lattice_vector#typedef-matrixdimd)**  |
| typedef [LatticeCore](structmodel_1_1_lattice_core)< dim >::[MatrixDimI](classmodel_1_1_reciprocal_lattice_vector_base#typedef-matrixdimi) | **[MatrixDimI](classmodel_1_1_reciprocal_lattice_vector#typedef-matrixdimi)**  |

**Public Functions inherited from [model::ReciprocalLatticeVector< dim >](classmodel_1_1_reciprocal_lattice_vector)**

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

**Public Attributes inherited from [model::ReciprocalLatticeVector< dim >](classmodel_1_1_reciprocal_lattice_vector)**

|                | Name           |
| -------------- | -------------- |
| constexpr double | **[roundTol](classmodel_1_1_reciprocal_lattice_vector#variable-roundtol)**  |
| const [LatticeType](classmodel_1_1_reciprocal_lattice_vector#typedef-latticetype) & | **[lattice](classmodel_1_1_reciprocal_lattice_vector#variable-lattice)**  |

**Public Types inherited from [model::ReciprocalLatticeVector< dim >](classmodel_1_1_reciprocal_lattice_vector)**

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< long int, dim, 1 > | **[BaseType](classmodel_1_1_reciprocal_lattice_vector#typedef-basetype)**  |
| typedef [Lattice](classmodel_1_1_lattice)< dim > | **[LatticeType](classmodel_1_1_reciprocal_lattice_vector#typedef-latticetype)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDimD](classmodel_1_1_reciprocal_lattice_vector#typedef-matrixdimd)**  |
| typedef [LatticeDirection](structmodel_1_1_lattice_direction)< dim > | **[LatticeDirectionType](classmodel_1_1_reciprocal_lattice_vector#typedef-latticedirectiontype)**  |
| typedef [LatticeCore](structmodel_1_1_lattice_core)< dim >::[MatrixDimD](classmodel_1_1_reciprocal_lattice_vector#typedef-matrixdimd) | **[MatrixDimD](classmodel_1_1_reciprocal_lattice_vector#typedef-matrixdimd)**  |
| typedef [LatticeCore](structmodel_1_1_lattice_core)< dim >::[MatrixDimI](classmodel_1_1_reciprocal_lattice_vector_base#typedef-matrixdimi) | **[MatrixDimI](classmodel_1_1_reciprocal_lattice_vector#typedef-matrixdimi)**  |

**Public Functions inherited from [model::ReciprocalLatticeVector< dim >](classmodel_1_1_reciprocal_lattice_vector)**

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

**Public Attributes inherited from [model::ReciprocalLatticeVector< dim >](classmodel_1_1_reciprocal_lattice_vector)**

|                | Name           |
| -------------- | -------------- |
| constexpr double | **[roundTol](classmodel_1_1_reciprocal_lattice_vector#variable-roundtol)**  |
| const [LatticeType](classmodel_1_1_reciprocal_lattice_vector#typedef-latticetype) & | **[lattice](classmodel_1_1_reciprocal_lattice_vector#variable-lattice)**  |

**Public Types inherited from [model::ReciprocalLatticeVectorBase< dim >](classmodel_1_1_reciprocal_lattice_vector_base)**

|                | Name           |
| -------------- | -------------- |
| typedef [LatticeCore](structmodel_1_1_lattice_core)< dim >::[MatrixDimD](classmodel_1_1_reciprocal_lattice_vector_base#typedef-matrixdimd) | **[MatrixDimD](classmodel_1_1_reciprocal_lattice_vector_base#typedef-matrixdimd)**  |
| typedef [LatticeCore](structmodel_1_1_lattice_core)< dim >::[MatrixDimI](classmodel_1_1_reciprocal_lattice_vector_base#typedef-matrixdimi) | **[MatrixDimI](classmodel_1_1_reciprocal_lattice_vector_base#typedef-matrixdimi)**  |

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
| [ReciprocalLatticeVectorBase](classmodel_1_1_reciprocal_lattice_vector_base)< dim > | **[operator+](classmodel_1_1_reciprocal_lattice_vector_base#function-operator+)**(const [ReciprocalLatticeVectorBase](classmodel_1_1_reciprocal_lattice_vector_base)< dim > & other) const |
| [ReciprocalLatticeVectorBase](classmodel_1_1_reciprocal_lattice_vector_base)< dim > & | **[operator+=](classmodel_1_1_reciprocal_lattice_vector_base#function-operator+=)**(const [ReciprocalLatticeVectorBase](classmodel_1_1_reciprocal_lattice_vector_base)< dim > & other) |
| [ReciprocalLatticeVectorBase](classmodel_1_1_reciprocal_lattice_vector_base)< dim > | **[operator-](classmodel_1_1_reciprocal_lattice_vector_base#function-operator-)**(const [ReciprocalLatticeVectorBase](classmodel_1_1_reciprocal_lattice_vector_base)< dim > & other) const |
| [ReciprocalLatticeVectorBase](classmodel_1_1_reciprocal_lattice_vector_base)< dim > & | **[operator-=](classmodel_1_1_reciprocal_lattice_vector_base#function-operator-=)**(const [ReciprocalLatticeVectorBase](classmodel_1_1_reciprocal_lattice_vector_base)< dim > & other) |
| [ReciprocalLatticeVectorBase](classmodel_1_1_reciprocal_lattice_vector_base)< dim > | **[operator*](classmodel_1_1_reciprocal_lattice_vector_base#function-operator*)**(const [IntScalarType](classmodel_1_1_reciprocal_lattice_vector_base#typedef-intscalartype) & scalar) const |
| [IntScalarType](classmodel_1_1_reciprocal_lattice_vector_base#typedef-intscalartype) | **[dot](classmodel_1_1_reciprocal_lattice_vector_base#function-dot)**(const [LatticeVector](classmodel_1_1_lattice_vector)< dim > & other) const |
| [VectorDimD](classmodel_1_1_reciprocal_lattice_vector_base#typedef-vectordimd) | **[cartesian](classmodel_1_1_reciprocal_lattice_vector_base#function-cartesian)**() const |
| double | **[planeSpacing](classmodel_1_1_reciprocal_lattice_vector_base#function-planespacing)**() const |
| [VectorDimD](classmodel_1_1_reciprocal_lattice_vector_base#typedef-vectordimd) | **[interplaneVector](classmodel_1_1_reciprocal_lattice_vector_base#function-interplanevector)**() const |
| [IntScalarType](classmodel_1_1_reciprocal_lattice_vector_base#typedef-intscalartype) | **[closestPlaneIndexOfPoint](classmodel_1_1_reciprocal_lattice_vector_base#function-closestplaneindexofpoint)**(const [VectorDimD](classmodel_1_1_reciprocal_lattice_vector_base#typedef-vectordimd) & P) const |
| [IntScalarType](classmodel_1_1_reciprocal_lattice_vector_base#typedef-intscalartype) | **[planeIndexOfPoint](classmodel_1_1_reciprocal_lattice_vector_base#function-planeindexofpoint)**(const [VectorDimD](classmodel_1_1_reciprocal_lattice_vector_base#typedef-vectordimd) & P) const |
| [IntScalarType](classmodel_1_1_reciprocal_lattice_vector_base#typedef-intscalartype) | **[planeIndexOfPoint](classmodel_1_1_reciprocal_lattice_vector_base#function-planeindexofpoint)**(const [LatticeVector](classmodel_1_1_lattice_vector)< dim > & P) const |

**Public Attributes inherited from [model::ReciprocalLatticeVectorBase< dim >](classmodel_1_1_reciprocal_lattice_vector_base)**

|                | Name           |
| -------------- | -------------- |
| const [Lattice](classmodel_1_1_lattice)< dim > & | **[lattice](classmodel_1_1_reciprocal_lattice_vector_base#variable-lattice)**  |


## Detailed Description

```cpp
template <int dim>
struct model::ReciprocalLatticeDirection;
```

## Public Types Documentation

### typedef LatticeGCDType

```cpp
typedef LatticeGCD<dim> model::ReciprocalLatticeDirection< dim >::LatticeGCDType;
```


### typedef LatticeVectorType

```cpp
typedef LatticeVector<dim> model::ReciprocalLatticeDirection< dim >::LatticeVectorType;
```


### typedef ReciprocalLatticeVectorType

```cpp
typedef ReciprocalLatticeVector<dim> model::ReciprocalLatticeDirection< dim >::ReciprocalLatticeVectorType;
```


### typedef VectorDimD

```cpp
typedef Eigen::Matrix<double,dim,1> model::ReciprocalLatticeDirection< dim >::VectorDimD;
```


### typedef VectorDimI

```cpp
typedef Eigen::Matrix<long int,dim,1> model::ReciprocalLatticeDirection< dim >::VectorDimI;
```


### typedef IntScalarType

```cpp
typedef LatticeCore<dim>::IntScalarType model::ReciprocalLatticeDirection< dim >::IntScalarType;
```


## Public Functions Documentation

### function ReciprocalLatticeDirection

```cpp
ReciprocalLatticeDirection(
    const ReciprocalLatticeVectorType & v
)
```


### function ReciprocalLatticeDirection

```cpp
ReciprocalLatticeDirection(
    const VectorDimI & v,
    const Lattice< dim > & lat
)
```


### function ReciprocalLatticeDirection

```cpp
ReciprocalLatticeDirection(
    const LatticeVectorType & v1,
    const LatticeVectorType & v2
)
```


### function ReciprocalLatticeDirection

```cpp
ReciprocalLatticeDirection(
    const ReciprocalLatticeVector< dim > & v
)
```


-------------------------------

Updated on 2026-07-29 at 15:48:49 +0000
