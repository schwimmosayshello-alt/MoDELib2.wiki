---
title: model::DislocationDynamicsBase

---

# model::DislocationDynamicsBase



 [More...](#detailed-description)


`#include <DislocationDynamicsBase.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, [dim](Classes/structmodel_1_1_dislocation_dynamics_base.md#variable-dim), 1 > | **[VectorDim](Classes/structmodel_1_1_dislocation_dynamics_base.md#typedef-vectordim)**  |
| typedef Eigen::Matrix< double, [dim](Classes/structmodel_1_1_dislocation_dynamics_base.md#variable-dim), [dim](Classes/structmodel_1_1_dislocation_dynamics_base.md#variable-dim) > | **[MatrixDim](Classes/structmodel_1_1_dislocation_dynamics_base.md#typedef-matrixdim)**  |
| typedef [DislocationDynamicsBase](Classes/structmodel_1_1_dislocation_dynamics_base.md)< [dim](Classes/structmodel_1_1_dislocation_dynamics_base.md#variable-dim) > | **[DislocationDynamicsBaseType](Classes/structmodel_1_1_dislocation_dynamics_base.md#typedef-dislocationdynamicsbasetype)**  |
| typedef [LagrangeElement](Classes/classmodel_1_1_lagrange_element.md)< 3, 2 > | **[ElementType](Classes/structmodel_1_1_dislocation_dynamics_base.md#typedef-elementtype)**  |
| typedef [ElementType::BaryType](Classes/classmodel_1_1_lagrange_element.md#typedef-barytype) | **[BaryType](Classes/structmodel_1_1_dislocation_dynamics_base.md#typedef-barytype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DislocationDynamicsBase](Classes/structmodel_1_1_dislocation_dynamics_base.md#function-dislocationdynamicsbase)**(const [std::string](Files/triangle_8cpp.md#variable-string) & folderName) |
| Eigen::VectorXd | **[periodicCoordinates](Classes/structmodel_1_1_dislocation_dynamics_base.md#function-periodiccoordinates)**(const [VectorDim](Classes/structmodel_1_1_dislocation_dynamics_base.md#typedef-vectordim) & x) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dim](Classes/structmodel_1_1_dislocation_dynamics_base.md#variable-dim)**  |
| [DefectiveCrystalParameters](Classes/structmodel_1_1_defective_crystal_parameters.md) | **[simulationParameters](Classes/structmodel_1_1_dislocation_dynamics_base.md#variable-simulationparameters)**  |
| const [SymmetricVoigtTraits](Classes/structmodel_1_1_symmetric_voigt_traits.md)< [dim](Classes/structmodel_1_1_dislocation_dynamics_base.md#variable-dim) > | **[voigtTraits](Classes/structmodel_1_1_dislocation_dynamics_base.md#variable-voigttraits)**  |
| const [SimplicialMesh](Classes/classmodel_1_1_simplicial_mesh.md)< [dim](Classes/structmodel_1_1_dislocation_dynamics_base.md#variable-dim) > | **[mesh](Classes/structmodel_1_1_dislocation_dynamics_base.md#variable-mesh)**  |
| const bool | **[isPeriodicDomain](Classes/structmodel_1_1_dislocation_dynamics_base.md#variable-isperiodicdomain)**  |
| const [std::vector](Files/infinite_displacement_8m.md#function-vector)< int > | **[periodicImageSize](Classes/structmodel_1_1_dislocation_dynamics_base.md#variable-periodicimagesize)**  |
| const Eigen::Matrix< double, [dim](Classes/structmodel_1_1_dislocation_dynamics_base.md#variable-dim), Eigen::Dynamic > | **[periodicLatticeBasis](Classes/structmodel_1_1_dislocation_dynamics_base.md#variable-periodiclatticebasis)**  |
| const Eigen::Matrix< double, [dim](Classes/structmodel_1_1_dislocation_dynamics_base.md#variable-dim), Eigen::Dynamic > | **[periodicLatticeReciprocalBasis](Classes/structmodel_1_1_dislocation_dynamics_base.md#variable-periodiclatticereciprocalbasis)**  |
| const [std::vector](Files/infinite_displacement_8m.md#function-vector)< [VectorDim](Classes/structmodel_1_1_dislocation_dynamics_base.md#typedef-vectordim) > | **[periodicShifts](Classes/structmodel_1_1_dislocation_dynamics_base.md#variable-periodicshifts)**  |
| const [Polycrystal](Classes/classmodel_1_1_polycrystal.md)< [dim](Classes/structmodel_1_1_dislocation_dynamics_base.md#variable-dim) > | **[poly](Classes/structmodel_1_1_dislocation_dynamics_base.md#variable-poly)**  |
| std::shared_ptr< [FiniteElement](Classes/classmodel_1_1_finite_element.md)< [ElementType](Classes/structmodel_1_1_dislocation_dynamics_base.md#typedef-elementtype) > > | **[fe](Classes/structmodel_1_1_dislocation_dynamics_base.md#variable-fe)**  |
| [GlidePlaneFactory](Classes/structmodel_1_1_glide_plane_factory.md)< 3 > | **[glidePlaneFactory](Classes/structmodel_1_1_dislocation_dynamics_base.md#variable-glideplanefactory)**  |
| [PeriodicGlidePlaneFactory](Classes/structmodel_1_1_periodic_glide_plane_factory.md)< 3 > | **[periodicGlidePlaneFactory](Classes/structmodel_1_1_dislocation_dynamics_base.md#variable-periodicglideplanefactory)**  |
| const double | **[EwaldLength](Classes/structmodel_1_1_dislocation_dynamics_base.md#variable-ewaldlength)**  |

## Detailed Description

```cpp
template <int _dim>
struct model::DislocationDynamicsBase;
```

## Public Types Documentation

### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,dim,1> model::DislocationDynamicsBase< _dim >::VectorDim;
```


### typedef MatrixDim

```cpp
typedef Eigen::Matrix<double,dim,dim> model::DislocationDynamicsBase< _dim >::MatrixDim;
```


### typedef DislocationDynamicsBaseType

```cpp
typedef DislocationDynamicsBase<dim> model::DislocationDynamicsBase< _dim >::DislocationDynamicsBaseType;
```


### typedef ElementType

```cpp
typedef LagrangeElement<3,2> model::DislocationDynamicsBase< _dim >::ElementType;
```


### typedef BaryType

```cpp
typedef ElementType::BaryType model::DislocationDynamicsBase< _dim >::BaryType;
```


## Public Functions Documentation

### function DislocationDynamicsBase

```cpp
DislocationDynamicsBase(
    const std::string & folderName
)
```


### function periodicCoordinates

```cpp
Eigen::VectorXd periodicCoordinates(
    const VectorDim & x
) const
```


## Public Attributes Documentation

### variable dim

```cpp
static constexpr int dim =_dim;
```


### variable simulationParameters

```cpp
DefectiveCrystalParameters simulationParameters;
```


### variable voigtTraits

```cpp
const SymmetricVoigtTraits< dim > voigtTraits;
```


### variable mesh

```cpp
const SimplicialMesh< dim > mesh;
```


### variable isPeriodicDomain

```cpp
const bool isPeriodicDomain;
```


### variable periodicImageSize

```cpp
const std::vector< int > periodicImageSize;
```


### variable periodicLatticeBasis

```cpp
const Eigen::Matrix< double, dim, Eigen::Dynamic > periodicLatticeBasis;
```


### variable periodicLatticeReciprocalBasis

```cpp
const Eigen::Matrix< double, dim, Eigen::Dynamic > periodicLatticeReciprocalBasis;
```


### variable periodicShifts

```cpp
const std::vector< VectorDim > periodicShifts;
```


### variable poly

```cpp
const Polycrystal< dim > poly;
```


### variable fe

```cpp
std::shared_ptr< FiniteElement< ElementType > > fe;
```


### variable glidePlaneFactory

```cpp
GlidePlaneFactory< 3 > glidePlaneFactory;
```


### variable periodicGlidePlaneFactory

```cpp
PeriodicGlidePlaneFactory< 3 > periodicGlidePlaneFactory;
```


### variable EwaldLength

```cpp
const double EwaldLength;
```


-------------------------------

Updated on 2026-07-21 at 19:11:20 +0000