---
title: model::GlidePlaneBase

---

# model::GlidePlaneBase






`#include <GlidePlaneBase.h>`

Inherits from [model::ReciprocalLatticeDirection< 3 >](Classes/structmodel_1_1_reciprocal_lattice_direction.md), [model::ReciprocalLatticeVector< dim >](Classes/classmodel_1_1_reciprocal_lattice_vector.md), [model::ReciprocalLatticeVectorBase< dim >](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md), Eigen::Matrix< LatticeCore< dim >::IntScalarType, dim, 1 >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, 3, 1 > | **[VectorDimD](Classes/structmodel_1_1_glide_plane_base.md#typedef-vectordimd)**  |
| typedef Eigen::Matrix< double, 2, 1 > | **[VectorLowerDimD](Classes/structmodel_1_1_glide_plane_base.md#typedef-vectorlowerdimd)**  |
| typedef Eigen::Matrix< double, 3, 3 > | **[MatrixDim](Classes/structmodel_1_1_glide_plane_base.md#typedef-matrixdim)**  |
| typedef Eigen::Matrix< double, 2, 2 > | **[MatrixLowerDim](Classes/structmodel_1_1_glide_plane_base.md#typedef-matrixlowerdim)**  |
| typedef Eigen::Matrix< long int, 3, 1 > | **[VectorDimI](Classes/structmodel_1_1_glide_plane_base.md#typedef-vectordimi)**  |
| typedef [LatticeVector](Classes/classmodel_1_1_lattice_vector.md)< 3 > | **[LatticeVectorType](Classes/structmodel_1_1_glide_plane_base.md#typedef-latticevectortype)**  |
| typedef [LatticeDirection](Classes/structmodel_1_1_lattice_direction.md)< 3 > | **[LatticeDirectionType](Classes/structmodel_1_1_glide_plane_base.md#typedef-latticedirectiontype)**  |
| typedef [ReciprocalLatticeDirection](Classes/structmodel_1_1_reciprocal_lattice_direction.md)< 3 > | **[ReciprocalLatticeDirectionType](Classes/structmodel_1_1_glide_plane_base.md#typedef-reciprocallatticedirectiontype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[GlidePlaneBase](Classes/structmodel_1_1_glide_plane_base.md#function-glideplanebase)**(const [LatticeVectorType](Classes/structmodel_1_1_glide_plane_base.md#typedef-latticevectortype) & v1_in, const [LatticeVectorType](Classes/structmodel_1_1_glide_plane_base.md#typedef-latticevectortype) & v2_in, const std::shared_ptr< [GammaSurface](Classes/structmodel_1_1_gamma_surface.md) > & gammaSurface_in) |
| [LatticeVectorType](Classes/structmodel_1_1_glide_plane_base.md#typedef-latticevectortype) | **[snapToLattice](Classes/structmodel_1_1_glide_plane_base.md#function-snaptolattice)**(const [VectorDimD](Classes/structmodel_1_1_glide_plane_base.md#typedef-vectordimd) & P) const |
| [VectorDimD](Classes/structmodel_1_1_glide_plane_base.md#typedef-vectordimd) | **[snapToPlane](Classes/structmodel_1_1_glide_plane_base.md#function-snaptoplane)**(const [VectorDimD](Classes/structmodel_1_1_glide_plane_base.md#typedef-vectordimd) & P) const |
| [VectorLowerDimD](Classes/structmodel_1_1_glide_plane_base.md#typedef-vectorlowerdimd) | **[localSlipVector](Classes/structmodel_1_1_glide_plane_base.md#function-localslipvector)**(const [VectorDimD](Classes/structmodel_1_1_glide_plane_base.md#typedef-vectordimd) & b) const |
| double | **[misfitEnergy](Classes/structmodel_1_1_glide_plane_base.md#function-misfitenergy)**(const [VectorDimD](Classes/structmodel_1_1_glide_plane_base.md#typedef-vectordimd) & b) const |
| [MatrixLowerDim](Classes/structmodel_1_1_glide_plane_base.md#typedef-matrixlowerdim) | **[localBasis](Classes/structmodel_1_1_glide_plane_base.md#function-localbasis)**() const |
| [MatrixDim](Classes/structmodel_1_1_glide_plane_base.md#typedef-matrixdim) | **[getG2L](Classes/structmodel_1_1_glide_plane_base.md#function-getg2l)**(const [VectorDimD](Classes/structmodel_1_1_glide_plane_base.md#typedef-vectordimd) & x, const [VectorDimD](Classes/structmodel_1_1_glide_plane_base.md#typedef-vectordimd) & z) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const std::pair< [LatticeDirectionType](Classes/structmodel_1_1_glide_plane_base.md#typedef-latticedirectiontype), [LatticeDirectionType](Classes/structmodel_1_1_glide_plane_base.md#typedef-latticedirectiontype) > | **[primitiveVectors](Classes/structmodel_1_1_glide_plane_base.md#variable-primitivevectors)**  |
| const Eigen::Matrix3d | **[G2L](Classes/structmodel_1_1_glide_plane_base.md#variable-g2l)**  |
| const std::shared_ptr< [GammaSurface](Classes/structmodel_1_1_gamma_surface.md) > | **[gammaSurface](Classes/structmodel_1_1_glide_plane_base.md#variable-gammasurface)**  |

## Additional inherited members

**Public Types inherited from [model::ReciprocalLatticeDirection< 3 >](Classes/structmodel_1_1_reciprocal_lattice_direction.md)**

|                | Name           |
| -------------- | -------------- |
| typedef [LatticeGCD](Classes/structmodel_1_1_lattice_g_c_d.md)< dim > | **[LatticeGCDType](Classes/structmodel_1_1_reciprocal_lattice_direction.md#typedef-latticegcdtype)**  |
| typedef [ReciprocalLatticeVector](Classes/classmodel_1_1_reciprocal_lattice_vector.md)< dim > | **[ReciprocalLatticeVectorType](Classes/structmodel_1_1_reciprocal_lattice_direction.md#typedef-reciprocallatticevectortype)**  |
| typedef [LatticeCore](Classes/structmodel_1_1_lattice_core.md)< dim >::[IntScalarType](Classes/structmodel_1_1_reciprocal_lattice_direction.md#typedef-intscalartype) | **[IntScalarType](Classes/structmodel_1_1_reciprocal_lattice_direction.md#typedef-intscalartype)**  |

**Public Functions inherited from [model::ReciprocalLatticeDirection< 3 >](Classes/structmodel_1_1_reciprocal_lattice_direction.md)**

|                | Name           |
| -------------- | -------------- |
| | **[ReciprocalLatticeDirection](Classes/structmodel_1_1_reciprocal_lattice_direction.md#function-reciprocallatticedirection)**(const [ReciprocalLatticeVectorType](Classes/structmodel_1_1_reciprocal_lattice_direction.md#typedef-reciprocallatticevectortype) & v) |
| | **[ReciprocalLatticeDirection](Classes/structmodel_1_1_reciprocal_lattice_direction.md#function-reciprocallatticedirection)**(const [VectorDimI](Classes/structmodel_1_1_reciprocal_lattice_direction.md#typedef-vectordimi) & v, const [Lattice](Classes/classmodel_1_1_lattice.md)< dim > & lat) |
| | **[ReciprocalLatticeDirection](Classes/structmodel_1_1_reciprocal_lattice_direction.md#function-reciprocallatticedirection)**(const [LatticeVectorType](Classes/structmodel_1_1_reciprocal_lattice_direction.md#typedef-latticevectortype) & v1, const [LatticeVectorType](Classes/structmodel_1_1_reciprocal_lattice_direction.md#typedef-latticevectortype) & v2) |
| | **[ReciprocalLatticeDirection](Classes/structmodel_1_1_reciprocal_lattice_direction.md#function-reciprocallatticedirection)**(const [ReciprocalLatticeVector](Classes/classmodel_1_1_reciprocal_lattice_vector.md)< dim > & v) |

**Public Types inherited from [model::ReciprocalLatticeVector< dim >](Classes/classmodel_1_1_reciprocal_lattice_vector.md)**

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< long int, dim, 1 > | **[BaseType](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-basetype)**  |
| typedef [Lattice](Classes/classmodel_1_1_lattice.md)< dim > | **[LatticeType](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-latticetype)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDimD](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-matrixdimd)**  |
| typedef [ReciprocalLatticeVector](Classes/classmodel_1_1_reciprocal_lattice_vector.md)< dim > | **[ReciprocalLatticeVectorType](Classes/classmodel_1_1_reciprocal_lattice_vector.md#typedef-reciprocallatticevectortype)**  |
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
| typedef [LatticeCore](Classes/structmodel_1_1_lattice_core.md)< dim >::[IntScalarType](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#typedef-intscalartype) | **[IntScalarType](Classes/classmodel_1_1_reciprocal_lattice_vector_base.md#typedef-intscalartype)**  |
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


## Public Types Documentation

### typedef VectorDimD

```cpp
typedef Eigen::Matrix<double,3,1> model::GlidePlaneBase::VectorDimD;
```


### typedef VectorLowerDimD

```cpp
typedef Eigen::Matrix<double,2,1> model::GlidePlaneBase::VectorLowerDimD;
```


### typedef MatrixDim

```cpp
typedef Eigen::Matrix<double,3,3> model::GlidePlaneBase::MatrixDim;
```


### typedef MatrixLowerDim

```cpp
typedef Eigen::Matrix<double,2,2> model::GlidePlaneBase::MatrixLowerDim;
```


### typedef VectorDimI

```cpp
typedef Eigen::Matrix<long int,3,1> model::GlidePlaneBase::VectorDimI;
```


### typedef LatticeVectorType

```cpp
typedef LatticeVector<3> model::GlidePlaneBase::LatticeVectorType;
```


### typedef LatticeDirectionType

```cpp
typedef LatticeDirection<3> model::GlidePlaneBase::LatticeDirectionType;
```


### typedef ReciprocalLatticeDirectionType

```cpp
typedef ReciprocalLatticeDirection<3> model::GlidePlaneBase::ReciprocalLatticeDirectionType;
```


## Public Functions Documentation

### function GlidePlaneBase

```cpp
GlidePlaneBase(
    const LatticeVectorType & v1_in,
    const LatticeVectorType & v2_in,
    const std::shared_ptr< GammaSurface > & gammaSurface_in
)
```


### function snapToLattice

```cpp
LatticeVectorType snapToLattice(
    const VectorDimD & P
) const
```


### function snapToPlane

```cpp
VectorDimD snapToPlane(
    const VectorDimD & P
) const
```


### function localSlipVector

```cpp
VectorLowerDimD localSlipVector(
    const VectorDimD & b
) const
```


### function misfitEnergy

```cpp
double misfitEnergy(
    const VectorDimD & b
) const
```


### function localBasis

```cpp
MatrixLowerDim localBasis() const
```


### function getG2L

```cpp
static MatrixDim getG2L(
    const VectorDimD & x,
    const VectorDimD & z
)
```


## Public Attributes Documentation

### variable primitiveVectors

```cpp
const std::pair< LatticeDirectionType, LatticeDirectionType > primitiveVectors;
```


### variable G2L

```cpp
const Eigen::Matrix3d G2L;
```


### variable gammaSurface

```cpp
const std::shared_ptr< GammaSurface > gammaSurface;
```


-------------------------------

Updated on 2026-07-23 at 17:57:58 +0000