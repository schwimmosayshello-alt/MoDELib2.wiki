---

![Diagram](images/structmodel_1_1_dislocation_dynamics_base__coll__graph.jpg)
title: model::DislocationDynamicsBase

---

# model::DislocationDynamicsBase



 [More...](#detailed-description)


`#include <DislocationDynamicsBase.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, [dim](structmodel_1_1_dislocation_dynamics_base#variable-dim), 1 > | **[VectorDim](structmodel_1_1_dislocation_dynamics_base#typedef-vectordim)**  |
| typedef Eigen::Matrix< double, [dim](structmodel_1_1_dislocation_dynamics_base#variable-dim), [dim](structmodel_1_1_dislocation_dynamics_base#variable-dim) > | **[MatrixDim](structmodel_1_1_dislocation_dynamics_base#typedef-matrixdim)**  |
| typedef [DislocationDynamicsBase](structmodel_1_1_dislocation_dynamics_base)< [dim](structmodel_1_1_dislocation_dynamics_base#variable-dim) > | **[DislocationDynamicsBaseType](structmodel_1_1_dislocation_dynamics_base#typedef-dislocationdynamicsbasetype)**  |
| typedef [LagrangeElement](classmodel_1_1_lagrange_element)< 3, 2 > | **[ElementType](structmodel_1_1_dislocation_dynamics_base#typedef-elementtype)**  |
| typedef [ElementType::BaryType](classmodel_1_1_lagrange_element#typedef-barytype) | **[BaryType](structmodel_1_1_dislocation_dynamics_base#typedef-barytype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DislocationDynamicsBase](structmodel_1_1_dislocation_dynamics_base#function-dislocationdynamicsbase)**(const [std::string](triangle_8cpp#variable-string) & folderName) |
| Eigen::VectorXd | **[periodicCoordinates](structmodel_1_1_dislocation_dynamics_base#function-periodiccoordinates)**(const [VectorDim](structmodel_1_1_dislocation_dynamics_base#typedef-vectordim) & x) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dim](structmodel_1_1_dislocation_dynamics_base#variable-dim)**  |
| [DefectiveCrystalParameters](structmodel_1_1_defective_crystal_parameters) | **[simulationParameters](structmodel_1_1_dislocation_dynamics_base#variable-simulationparameters)**  |
| const [SymmetricVoigtTraits](structmodel_1_1_symmetric_voigt_traits)< [dim](structmodel_1_1_dislocation_dynamics_base#variable-dim) > | **[voigtTraits](structmodel_1_1_dislocation_dynamics_base#variable-voigttraits)**  |
| const [SimplicialMesh](classmodel_1_1_simplicial_mesh)< [dim](structmodel_1_1_dislocation_dynamics_base#variable-dim) > | **[mesh](structmodel_1_1_dislocation_dynamics_base#variable-mesh)**  |
| const bool | **[isPeriodicDomain](structmodel_1_1_dislocation_dynamics_base#variable-isperiodicdomain)**  |
| const [std::vector](infinite_displacement_8m#function-vector)< int > | **[periodicImageSize](structmodel_1_1_dislocation_dynamics_base#variable-periodicimagesize)**  |
| const Eigen::Matrix< double, [dim](structmodel_1_1_dislocation_dynamics_base#variable-dim), Eigen::Dynamic > | **[periodicLatticeBasis](structmodel_1_1_dislocation_dynamics_base#variable-periodiclatticebasis)**  |
| const Eigen::Matrix< double, [dim](structmodel_1_1_dislocation_dynamics_base#variable-dim), Eigen::Dynamic > | **[periodicLatticeReciprocalBasis](structmodel_1_1_dislocation_dynamics_base#variable-periodiclatticereciprocalbasis)**  |
| const [std::vector](infinite_displacement_8m#function-vector)< [VectorDim](structmodel_1_1_dislocation_dynamics_base#typedef-vectordim) > | **[periodicShifts](structmodel_1_1_dislocation_dynamics_base#variable-periodicshifts)**  |
| const [Polycrystal](classmodel_1_1_polycrystal)< [dim](structmodel_1_1_dislocation_dynamics_base#variable-dim) > | **[poly](structmodel_1_1_dislocation_dynamics_base#variable-poly)**  |
| std::shared_ptr< [FiniteElement](classmodel_1_1_finite_element)< [ElementType](structmodel_1_1_dislocation_dynamics_base#typedef-elementtype) > > | **[fe](structmodel_1_1_dislocation_dynamics_base#variable-fe)**  |
| [GlidePlaneFactory](structmodel_1_1_glide_plane_factory)< 3 > | **[glidePlaneFactory](structmodel_1_1_dislocation_dynamics_base#variable-glideplanefactory)**  |
| [PeriodicGlidePlaneFactory](structmodel_1_1_periodic_glide_plane_factory)< 3 > | **[periodicGlidePlaneFactory](structmodel_1_1_dislocation_dynamics_base#variable-periodicglideplanefactory)**  |
| const double | **[EwaldLength](structmodel_1_1_dislocation_dynamics_base#variable-ewaldlength)**  |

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

Updated on 2026-07-29 at 15:56:19 +0000
