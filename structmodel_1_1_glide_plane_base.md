---

![Diagram](images/structmodel_1_1_glide_plane_base__inherit__graph.jpg)
title: model::GlidePlaneBase

---

# model::GlidePlaneBase






`#include <GlidePlaneBase.h>`

Inherits from [model::ReciprocalLatticeDirection< 3 >](structmodel_1_1_reciprocal_lattice_direction), [model::ReciprocalLatticeVector< dim >](classmodel_1_1_reciprocal_lattice_vector), [model::ReciprocalLatticeVectorBase< dim >](classmodel_1_1_reciprocal_lattice_vector_base), Eigen::Matrix< LatticeCore< dim >::IntScalarType, dim, 1 >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, 3, 1 > | **[VectorDimD](structmodel_1_1_glide_plane_base#typedef-vectordimd)**  |
| typedef Eigen::Matrix< double, 2, 1 > | **[VectorLowerDimD](structmodel_1_1_glide_plane_base#typedef-vectorlowerdimd)**  |
| typedef Eigen::Matrix< double, 3, 3 > | **[MatrixDim](structmodel_1_1_glide_plane_base#typedef-matrixdim)**  |
| typedef Eigen::Matrix< double, 2, 2 > | **[MatrixLowerDim](structmodel_1_1_glide_plane_base#typedef-matrixlowerdim)**  |
| typedef Eigen::Matrix< long int, 3, 1 > | **[VectorDimI](structmodel_1_1_glide_plane_base#typedef-vectordimi)**  |
| typedef [LatticeVector](classmodel_1_1_lattice_vector)< 3 > | **[LatticeVectorType](structmodel_1_1_glide_plane_base#typedef-latticevectortype)**  |
| typedef [LatticeDirection](structmodel_1_1_lattice_direction)< 3 > | **[LatticeDirectionType](structmodel_1_1_glide_plane_base#typedef-latticedirectiontype)**  |
| typedef [ReciprocalLatticeDirection](structmodel_1_1_reciprocal_lattice_direction)< 3 > | **[ReciprocalLatticeDirectionType](structmodel_1_1_glide_plane_base#typedef-reciprocallatticedirectiontype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[GlidePlaneBase](structmodel_1_1_glide_plane_base#function-glideplanebase)**(const [LatticeVectorType](structmodel_1_1_glide_plane_base#typedef-latticevectortype) & v1_in, const [LatticeVectorType](structmodel_1_1_glide_plane_base#typedef-latticevectortype) & v2_in, const std::shared_ptr< [GammaSurface](structmodel_1_1_gamma_surface) > & gammaSurface_in) |
| [LatticeVectorType](structmodel_1_1_glide_plane_base#typedef-latticevectortype) | **[snapToLattice](structmodel_1_1_glide_plane_base#function-snaptolattice)**(const [VectorDimD](structmodel_1_1_glide_plane_base#typedef-vectordimd) & P) const |
| [VectorDimD](structmodel_1_1_glide_plane_base#typedef-vectordimd) | **[snapToPlane](structmodel_1_1_glide_plane_base#function-snaptoplane)**(const [VectorDimD](structmodel_1_1_glide_plane_base#typedef-vectordimd) & P) const |
| [VectorLowerDimD](structmodel_1_1_glide_plane_base#typedef-vectorlowerdimd) | **[localSlipVector](structmodel_1_1_glide_plane_base#function-localslipvector)**(const [VectorDimD](structmodel_1_1_glide_plane_base#typedef-vectordimd) & b) const |
| double | **[misfitEnergy](structmodel_1_1_glide_plane_base#function-misfitenergy)**(const [VectorDimD](structmodel_1_1_glide_plane_base#typedef-vectordimd) & b) const |
| [MatrixLowerDim](structmodel_1_1_glide_plane_base#typedef-matrixlowerdim) | **[localBasis](structmodel_1_1_glide_plane_base#function-localbasis)**() const |
| [MatrixDim](structmodel_1_1_glide_plane_base#typedef-matrixdim) | **[getG2L](structmodel_1_1_glide_plane_base#function-getg2l)**(const [VectorDimD](structmodel_1_1_glide_plane_base#typedef-vectordimd) & x, const [VectorDimD](structmodel_1_1_glide_plane_base#typedef-vectordimd) & z) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const std::pair< [LatticeDirectionType](structmodel_1_1_glide_plane_base#typedef-latticedirectiontype), [LatticeDirectionType](structmodel_1_1_glide_plane_base#typedef-latticedirectiontype) > | **[primitiveVectors](structmodel_1_1_glide_plane_base#variable-primitivevectors)**  |
| const Eigen::Matrix3d | **[G2L](structmodel_1_1_glide_plane_base#variable-g2l)**  |
| const std::shared_ptr< [GammaSurface](structmodel_1_1_gamma_surface) > | **[gammaSurface](structmodel_1_1_glide_plane_base#variable-gammasurface)**  |

## Additional inherited members

**Public Types inherited from [model::ReciprocalLatticeDirection< 3 >](structmodel_1_1_reciprocal_lattice_direction)**

|                | Name           |
| -------------- | -------------- |
| typedef [LatticeGCD](structmodel_1_1_lattice_g_c_d)< dim > | **[LatticeGCDType](structmodel_1_1_reciprocal_lattice_direction#typedef-latticegcdtype)**  |
| typedef [ReciprocalLatticeVector](classmodel_1_1_reciprocal_lattice_vector)< dim > | **[ReciprocalLatticeVectorType](structmodel_1_1_reciprocal_lattice_direction#typedef-reciprocallatticevectortype)**  |
| typedef [LatticeCore](structmodel_1_1_lattice_core)< dim >::[IntScalarType](structmodel_1_1_reciprocal_lattice_direction#typedef-intscalartype) | **[IntScalarType](structmodel_1_1_reciprocal_lattice_direction#typedef-intscalartype)**  |

**Public Functions inherited from [model::ReciprocalLatticeDirection< 3 >](structmodel_1_1_reciprocal_lattice_direction)**

|                | Name           |
| -------------- | -------------- |
| | **[ReciprocalLatticeDirection](structmodel_1_1_reciprocal_lattice_direction#function-reciprocallatticedirection)**(const [ReciprocalLatticeVectorType](structmodel_1_1_reciprocal_lattice_direction#typedef-reciprocallatticevectortype) & v) |
| | **[ReciprocalLatticeDirection](structmodel_1_1_reciprocal_lattice_direction#function-reciprocallatticedirection)**(const [VectorDimI](structmodel_1_1_reciprocal_lattice_direction#typedef-vectordimi) & v, const [Lattice](classmodel_1_1_lattice)< dim > & lat) |
| | **[ReciprocalLatticeDirection](structmodel_1_1_reciprocal_lattice_direction#function-reciprocallatticedirection)**(const [LatticeVectorType](structmodel_1_1_reciprocal_lattice_direction#typedef-latticevectortype) & v1, const [LatticeVectorType](structmodel_1_1_reciprocal_lattice_direction#typedef-latticevectortype) & v2) |
| | **[ReciprocalLatticeDirection](structmodel_1_1_reciprocal_lattice_direction#function-reciprocallatticedirection)**(const [ReciprocalLatticeVector](classmodel_1_1_reciprocal_lattice_vector)< dim > & v) |

**Public Types inherited from [model::ReciprocalLatticeVector< dim >](classmodel_1_1_reciprocal_lattice_vector)**

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< long int, dim, 1 > | **[BaseType](classmodel_1_1_reciprocal_lattice_vector#typedef-basetype)**  |
| typedef [Lattice](classmodel_1_1_lattice)< dim > | **[LatticeType](classmodel_1_1_reciprocal_lattice_vector#typedef-latticetype)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDimD](classmodel_1_1_reciprocal_lattice_vector#typedef-matrixdimd)**  |
| typedef [ReciprocalLatticeVector](classmodel_1_1_reciprocal_lattice_vector)< dim > | **[ReciprocalLatticeVectorType](classmodel_1_1_reciprocal_lattice_vector#typedef-reciprocallatticevectortype)**  |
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
| typedef [LatticeCore](structmodel_1_1_lattice_core)< dim >::[IntScalarType](classmodel_1_1_reciprocal_lattice_vector_base#typedef-intscalartype) | **[IntScalarType](classmodel_1_1_reciprocal_lattice_vector_base#typedef-intscalartype)**  |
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

Updated on 2026-08-28 at 15:28:56 +0000
