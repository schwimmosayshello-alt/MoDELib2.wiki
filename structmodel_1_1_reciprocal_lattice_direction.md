---
title: model::ReciprocalLatticeDirection

---

# model::ReciprocalLatticeDirection



 [More...](#detailed-description)


`#include <ReciprocalLatticeDirection.h>`

Inherits from [model::ReciprocalLatticeVector< dim >](Classes/classmodel_1_1_reciprocal_lattice_vector.md), [model::ReciprocalLatticeVector< dim >](Classes/classmodel_1_1_reciprocal_lattice_vector.md), [model::ReciprocalLatticeVectorBase< dim >](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md), Eigen::Matrix< LatticeCore< dim >::IntScalarType, dim, 1 >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [LatticeGCD](Classes/structmodel_1_1_lattice_g_c_d.md)< dim > | **[LatticeGCDType](Classes/structmodel_1_1_reciprocal_lattice_direction.md#typedef-latticegcdtype)**  |
| typedef [LatticeVector](Classes/classmodel_1_1_lattice_vector.md)< dim > | **[LatticeVectorType](Classes/structmodel_1_1_reciprocal_lattice_direction.md#typedef-latticevectortype)**  |
| typedef [ReciprocalLatticeVector](Classes/classmodel_1_1_reciprocal_lattice_vector.md)< dim > | **[ReciprocalLatticeVectorType](Classes/structmodel_1_1_reciprocal_lattice_direction.md#typedef-reciprocallatticevectortype)**  |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDimD](Classes/structmodel_1_1_reciprocal_lattice_direction.md#typedef-vectordimd)**  |
| typedef Eigen::Matrix< long int, dim, 1 > | **[VectorDimI](Classes/structmodel_1_1_reciprocal_lattice_direction.md#typedef-vectordimi)**  |
| typedef [LatticeCore](Classes/structmodel_1_1_lattice_core.md)< dim >::[IntScalarType](Classes/structmodel_1_1_reciprocal_lattice_direction.md#typedef-intscalartype) | **[IntScalarType](Classes/structmodel_1_1_reciprocal_lattice_direction.md#typedef-intscalartype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[ReciprocalLatticeDirection](Classes/structmodel_1_1_reciprocal_lattice_direction.md#function-reciprocallatticedirection)**(const [ReciprocalLatticeVectorType](Classes/structmodel_1_1_reciprocal_lattice_direction.md#typedef-reciprocallatticevectortype) & v) |
| | **[ReciprocalLatticeDirection](Classes/structmodel_1_1_reciprocal_lattice_direction.md#function-reciprocallatticedirection)**(const [VectorDimI](Classes/structmodel_1_1_reciprocal_lattice_direction.md#typedef-vectordimi) & v, const [Lattice](Classes/classmodel_1_1_lattice.md)< dim > & lat) |
| | **[ReciprocalLatticeDirection](Classes/structmodel_1_1_reciprocal_lattice_direction.md#function-reciprocallatticedirection)**(const [LatticeVectorType](Classes/structmodel_1_1_reciprocal_lattice_direction.md#typedef-latticevectortype) & v1, const [LatticeVectorType](Classes/structmodel_1_1_reciprocal_lattice_direction.md#typedef-latticevectortype) & v2) |
| | **[ReciprocalLatticeDirection](Classes/structmodel_1_1_reciprocal_lattice_direction.md#function-reciprocallatticedirection)**(const [ReciprocalLatticeVector](Classes/classmodel_1_1_reciprocal_lattice_vector.md)< dim > & v) |

## Additional inherited members

**Public Types inherited from [model::ReciprocalLatticeVector< dim >](Classes/classmodel_1_1_reciprocal_lattice_vector.md)**

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< long int, dim, 1 > | **[BaseType](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-basetype)**  |
| typedef [Lattice](Classes/classmodel_1_1_lattice.md)< dim > | **[LatticeType](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-latticetype)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDimD](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-matrixdimd)**  |
| typedef [LatticeDirection](Classes/structmodel_1_1_lattice_direction.md)< dim > | **[LatticeDirectionType](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-latticedirectiontype)**  |
| typedef [LatticeCore](Classes/structmodel_1_1_lattice_core.md)< dim >::[MatrixDimD](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-matrixdimd) | **[MatrixDimD](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-matrixdimd)**  |
| typedef [LatticeCore](Classes/structmodel_1_1_lattice_core.md)< dim >::[MatrixDimI](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#typedef-matrixdimi) | **[MatrixDimI](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-matrixdimi)**  |

**Public Functions inherited from [model::ReciprocalLatticeVector< dim >](Classes/classmodel_1_1_reciprocal_lattice_vector.md)**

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

**Public Attributes inherited from [model::ReciprocalLatticeVector< dim >](Classes/classmodel_1_1_reciprocal_lattice_vector.md)**

|                | Name           |
| -------------- | -------------- |
| constexpr double | **[roundTol](Classes/classmodel_1_1_reciprocal_lattice_vector.md#variable-roundtol)**  |
| const [LatticeType](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-latticetype) & | **[lattice](Classes/classmodel_1_1_reciprocal_lattice_vector.md#variable-lattice)**  |

**Public Types inherited from [model::ReciprocalLatticeVector< dim >](Classes/classmodel_1_1_reciprocal_lattice_vector.md)**

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< long int, dim, 1 > | **[BaseType](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-basetype)**  |
| typedef [Lattice](Classes/classmodel_1_1_lattice.md)< dim > | **[LatticeType](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-latticetype)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDimD](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-matrixdimd)**  |
| typedef [LatticeDirection](Classes/structmodel_1_1_lattice_direction.md)< dim > | **[LatticeDirectionType](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-latticedirectiontype)**  |
| typedef [LatticeCore](Classes/structmodel_1_1_lattice_core.md)< dim >::[MatrixDimD](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-matrixdimd) | **[MatrixDimD](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-matrixdimd)**  |
| typedef [LatticeCore](Classes/structmodel_1_1_lattice_core.md)< dim >::[MatrixDimI](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#typedef-matrixdimi) | **[MatrixDimI](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-matrixdimi)**  |

**Public Functions inherited from [model::ReciprocalLatticeVector< dim >](Classes/classmodel_1_1_reciprocal_lattice_vector.md)**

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

**Public Attributes inherited from [model::ReciprocalLatticeVector< dim >](Classes/classmodel_1_1_reciprocal_lattice_vector.md)**

|                | Name           |
| -------------- | -------------- |
| constexpr double | **[roundTol](Classes/classmodel_1_1_reciprocal_lattice_vector.md#variable-roundtol)**  |
| const [LatticeType](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-latticetype) & | **[lattice](Classes/classmodel_1_1_reciprocal_lattice_vector.md#variable-lattice)**  |

**Public Types inherited from [model::ReciprocalLatticeVectorBase< dim >](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md)**

|                | Name           |
| -------------- | -------------- |
| typedef [LatticeCore](Classes/structmodel_1_1_lattice_core.md)< dim >::[MatrixDimD](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#typedef-matrixdimd) | **[MatrixDimD](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#typedef-matrixdimd)**  |
| typedef [LatticeCore](Classes/structmodel_1_1_lattice_core.md)< dim >::[MatrixDimI](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#typedef-matrixdimi) | **[MatrixDimI](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#typedef-matrixdimi)**  |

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
| [ReciprocalLatticeVectorBase](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md)< dim > | **[operator+](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#function-operator+)**(const [ReciprocalLatticeVectorBase](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md)< dim > & other) const |
| [ReciprocalLatticeVectorBase](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md)< dim > & | **[operator+=](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#function-operator+=)**(const [ReciprocalLatticeVectorBase](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md)< dim > & other) |
| [ReciprocalLatticeVectorBase](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md)< dim > | **[operator-](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#function-operator-)**(const [ReciprocalLatticeVectorBase](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md)< dim > & other) const |
| [ReciprocalLatticeVectorBase](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md)< dim > & | **[operator-=](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#function-operator-=)**(const [ReciprocalLatticeVectorBase](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md)< dim > & other) |
| [ReciprocalLatticeVectorBase](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md)< dim > | **[operator*](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#function-operator*)**(const [IntScalarType](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#typedef-intscalartype) & scalar) const |
| [IntScalarType](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#typedef-intscalartype) | **[dot](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#function-dot)**(const [LatticeVector](Classes/classmodel_1_1_lattice_vector.md)< dim > & other) const |
| [VectorDimD](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#typedef-vectordimd) | **[cartesian](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#function-cartesian)**() const |
| double | **[planeSpacing](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#function-planespacing)**() const |
| [VectorDimD](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#typedef-vectordimd) | **[interplaneVector](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#function-interplanevector)**() const |
| [IntScalarType](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#typedef-intscalartype) | **[closestPlaneIndexOfPoint](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#function-closestplaneindexofpoint)**(const [VectorDimD](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#typedef-vectordimd) & P) const |
| [IntScalarType](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#typedef-intscalartype) | **[planeIndexOfPoint](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#function-planeindexofpoint)**(const [VectorDimD](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#typedef-vectordimd) & P) const |
| [IntScalarType](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#typedef-intscalartype) | **[planeIndexOfPoint](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#function-planeindexofpoint)**(const [LatticeVector](Classes/classmodel_1_1_lattice_vector.md)< dim > & P) const |

**Public Attributes inherited from [model::ReciprocalLatticeVectorBase< dim >](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md)**

|                | Name           |
| -------------- | -------------- |
| const [Lattice](Classes/classmodel_1_1_lattice.md)< dim > & | **[lattice](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#variable-lattice)**  |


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

Updated on 2026-07-19 at 19:11:58 +0000