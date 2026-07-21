---
title: model::ClusterDynamicsParameters

---

# model::ClusterDynamicsParameters



 [More...](#detailed-description)


`#include <ClusterDynamicsParameters.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](Classes/structmodel_1_1_cluster_dynamics_parameters.md#typedef-vectordim)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDim](Classes/structmodel_1_1_cluster_dynamics_parameters.md#typedef-matrixdim)**  |
| typedef [Polycrystal](Classes/classmodel_1_1_polycrystal.md)< dim >::[GrainContainerType](Classes/structmodel_1_1_cluster_dynamics_parameters.md#typedef-graincontainertype) | **[GrainContainerType](Classes/structmodel_1_1_cluster_dynamics_parameters.md#typedef-graincontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[ClusterDynamicsParameters](Classes/structmodel_1_1_cluster_dynamics_parameters.md#function-clusterdynamicsparameters)**(const [DislocationDynamicsBase](Classes/structmodel_1_1_dislocation_dynamics_base.md)< dim > & ddBase) |
| std::map< std::pair< int, int >, double > | **[getMap](Classes/structmodel_1_1_cluster_dynamics_parameters.md#function-getmap)**(const Eigen::Array< double, [mSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-msize) *([mSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-msize)+1)/2, 3 > matrix_in) const |
| Eigen::Matrix< double, [mSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-msize), [mSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-msize) > | **[getR1](Classes/structmodel_1_1_cluster_dynamics_parameters.md#function-getr1)**() const |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< Eigen::Matrix< double, [mSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-msize), [mSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-msize) > > | **[getR2](Classes/structmodel_1_1_cluster_dynamics_parameters.md#function-getr2)**() const |
| Eigen::Array< double, 1, [iSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-isize)/2 > | **[getImmobileSpeciesBurgersMagnitude](Classes/structmodel_1_1_cluster_dynamics_parameters.md#function-getimmobilespeciesburgersmagnitude)**(const [GrainContainerType](Classes/structmodel_1_1_cluster_dynamics_parameters.md#typedef-graincontainertype) & grains) const |
| std::map< size_t, [std::vector](Files/infinite_displacement_8m.md#function-vector)< Eigen::Matrix< double, dim, dim > > > | **[getD](Classes/structmodel_1_1_cluster_dynamics_parameters.md#function-getd)**(const [GrainContainerType](Classes/structmodel_1_1_cluster_dynamics_parameters.md#typedef-graincontainertype) & grains) const |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< Eigen::Matrix< double, dim, dim > > | **[getDlocal](Classes/structmodel_1_1_cluster_dynamics_parameters.md#function-getdlocal)**() const |
| std::map< size_t, [std::vector](Files/infinite_displacement_8m.md#function-vector)< Eigen::Matrix< double, dim, dim > > > | **[getInvD](Classes/structmodel_1_1_cluster_dynamics_parameters.md#function-getinvd)**() const |
| std::map< size_t, Eigen::Array< double, [mSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-msize), 1 > > | **[getDetD](Classes/structmodel_1_1_cluster_dynamics_parameters.md#function-getdetd)**() const |
| Eigen::Array< double, 1, [iSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-isize) > | **[getInitLoopSinks](Classes/structmodel_1_1_cluster_dynamics_parameters.md#function-getinitloopsinks)**(const Eigen::Array< double, 1, [iSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-isize) > initloopSinks_SI, const double b_SI) const |
| Eigen::Array< double, 1, [mSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-msize) > | **[equilibriumMobileConcentration](Classes/structmodel_1_1_cluster_dynamics_parameters.md#function-equilibriummobileconcentration)**(const double & stressTrace) const |
| Eigen::Array< double, 1, [mSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-msize) > | **[dislocationMobileConcentration](Classes/structmodel_1_1_cluster_dynamics_parameters.md#function-dislocationmobileconcentration)**(const [VectorDim](Classes/structmodel_1_1_cluster_dynamics_parameters.md#typedef-vectordim) & b, const [VectorDim](Classes/structmodel_1_1_cluster_dynamics_parameters.md#typedef-vectordim) & t, const [VectorDim](Classes/structmodel_1_1_cluster_dynamics_parameters.md#typedef-vectordim) & fPK, const [MatrixDim](Classes/structmodel_1_1_cluster_dynamics_parameters.md#typedef-matrixdim) & stress) const |
| Eigen::Array< double, 1, [mSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-msize) > | **[boundaryMobileConcentration](Classes/structmodel_1_1_cluster_dynamics_parameters.md#function-boundarymobileconcentration)**(const double & stressTrace, const double & normalTraction) const |
| Eigen::Array< double, 1, [iSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-isize)/2 > | **[sigmoid](Classes/structmodel_1_1_cluster_dynamics_parameters.md#function-sigmoid)**(const Eigen::Array< double, 1, [iSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-isize)/2 > & n) const |
| Eigen::Array< double, 1, [iSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-isize)/2 > | **[rpyr](Classes/structmodel_1_1_cluster_dynamics_parameters.md#function-rpyr)**(const Eigen::Array< double, 1, [iSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-isize)/2 > & n) const |
| Eigen::Array< double, 1, [iSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-isize)/2 > | **[rloop](Classes/structmodel_1_1_cluster_dynamics_parameters.md#function-rloop)**(const Eigen::Array< double, 1, [iSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-isize)/2 > & n) const |
| Eigen::Array< double, 1, [iSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-isize)/2 > | **[sigmoidalVectorInterpolation](Classes/structmodel_1_1_cluster_dynamics_parameters.md#function-sigmoidalvectorinterpolation)**(const Eigen::Array< double, 1, [iSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-isize)/2 > & CI, const Eigen::Array< double, 1, [iSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-isize)/2 > & N, const Eigen::Array< double, 1, [iSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-isize)/2 > & lowValue, const Eigen::Array< double, 1, [iSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-isize)/2 > & highValue) const |
| Eigen::Array< double, 1, [iSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-isize)/2 > | **[clusterRadius](Classes/structmodel_1_1_cluster_dynamics_parameters.md#function-clusterradius)**(const Eigen::Array< double, 1, [iSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-isize)/2 > & CI, const Eigen::Array< double, 1, [iSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-isize)/2 > & N) const |
| Eigen::Array< double, 1, [iSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-isize)/2 > | **[clusterDensity](Classes/structmodel_1_1_cluster_dynamics_parameters.md#function-clusterdensity)**(const Eigen::Array< double, 1, [iSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-isize)/2 > & CI, const Eigen::Array< double, 1, [iSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-isize)/2 > & N) const |
| Eigen::Array< double, dim, dim > | **[sigmoidalMatrixInterpolation](Classes/structmodel_1_1_cluster_dynamics_parameters.md#function-sigmoidalmatrixinterpolation)**(const Eigen::Array< double, 1, [iSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-isize)/2 > & CI, const Eigen::Array< double, 1, [iSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-isize)/2 > & N, const Eigen::Array< double, dim, dim > & lowValue, const Eigen::Array< double, dim, dim > & highValue, const int & index) const |
| Eigen::Array< double, 1, [iSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-isize)/2 > | **[sigmoidalPlotVectorInterpolation](Classes/structmodel_1_1_cluster_dynamics_parameters.md#function-sigmoidalplotvectorinterpolation)**(const Eigen::Array< double, 1, [iSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-isize)/2 > & CI, const Eigen::Array< double, 1, [iSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-isize)/2 > & N, const Eigen::Array< double, 1, [iSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-isize)/2 > & lowValue, const Eigen::Array< double, 1, [iSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-isize)/2 > & highValue) const |
| Eigen::Array< double, 1, [iSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-isize)/2 > | **[clusterPlotRadius](Classes/structmodel_1_1_cluster_dynamics_parameters.md#function-clusterplotradius)**(const Eigen::Array< double, 1, [iSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-isize)/2 > & CI, const Eigen::Array< double, 1, [iSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-isize)/2 > & N) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[mSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-msize)**  |
| constexpr int | **[iSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-isize)**  |
| const double | **[kB](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-kb)**  |
| const double | **[T](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-t)**  |
| const double | **[omega](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-omega)**  |
| const double | **[b](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-b)**  |
| const double | **[G0](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-g0)**  |
| const Eigen::Array< double, 1, [mSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-msize) > | **[msVector](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-msvector)**  |
| const Eigen::Array< double, 1, [mSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-msize) > | **[msRelRelaxVol](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-msrelrelaxvol)**  |
| const Eigen::Array< double, 1, [mSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-msize) > | **[msEf](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-msef)**  |
| const Eigen::Matrix< double, [mSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-msize), dim *(dim+1)/2 > | **[msEm](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-msem)**  |
| const Eigen::Matrix< double, [mSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-msize), dim *(dim+1)/2 > | **[msD0](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-msd0)**  |
| const std::map< size_t, [std::vector](Files/infinite_displacement_8m.md#function-vector)< Eigen::Matrix< double, dim, dim > > > | **[D](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-d)**  |
| const std::map< size_t, [std::vector](Files/infinite_displacement_8m.md#function-vector)< Eigen::Matrix< double, dim, dim > > > | **[invD](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-invd)**  |
| const std::map< size_t, Eigen::Array< double, [mSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-msize), 1 > > | **[detD](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-detd)**  |
| const Eigen::Matrix< double, 1, [mSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-msize) > | **[msCascadeFractions](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-mscascadefractions)**  |
| const double | **[msSurvivingEfficiency](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-mssurvivingefficiency)**  |
| const Eigen::Matrix< double, [mSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-msize), 1 > | **[G](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-g)**  |
| const Eigen::Array< double, 1, [mSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-msize) > | **[otherSinks](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-othersinks)**  |
| const std::map< std::pair< int, int >, double > | **[reactionMap](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-reactionmap)**  |
| const Eigen::Matrix< double, [mSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-msize), [mSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-msize) > | **[R1](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-r1)**  |
| const Eigen::Matrix< double, [mSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-msize), [mSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-msize) > | **[R1cd](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-r1cd)**  |
| const [std::vector](Files/infinite_displacement_8m.md#function-vector)< Eigen::Matrix< double, [mSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-msize), [mSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-msize) > > | **[R2](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-r2)**  |
| const Eigen::Array< double, 2, [mSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-msize) > | **[discreteDislocationBias](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-discretedislocationbias)**  |
| const Eigen::Array< double, 1, [iSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-isize)/2 > | **[immobileSpeciesVector](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-immobilespeciesvector)**  |
| const Eigen::Array< double, 1, [iSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-isize)/2 > | **[immobileSpeciesRelRelaxVol](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-immobilespeciesrelrelaxvol)**  |
| const Eigen::Matrix< double, dim, [iSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-isize)/2 > | **[immobileSpeciesBurgers](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-immobilespeciesburgers)**  |
| const Eigen::Array< double, 1, [iSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-isize)/2 > | **[immobileSpeciesBurgersMagnitude](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-immobilespeciesburgersmagnitude)**  |
| const double | **[a_bp](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-a-bp)**  |
| const double | **[delVPyramid](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-delvpyramid)**  |
| const double | **[w0](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-w0)**  |
| const double | **[n_s](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-n-s)**  |
| const Eigen::Array< double, 1, [mSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-msize) > | **[Eb](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-eb)**  |
| const double | **[evc](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-evc)**  |
| const double | **[Nvmax](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-nvmax)**  |
| const Eigen::Array< double, 1, [iSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-isize)/2 > | **[nmin](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-nmin)**  |
| const Eigen::Array< double, 1, [iSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-isize)/2 > | **[nmax](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-nmax)**  |
| const Eigen::Array< double, 1, [iSize](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-isize)/2 > | **[r_min](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-r-min)**  |
| const bool | **[computeReactions](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-computereactions)**  |
| const double | **[discreteDistanceFactor](Classes/structmodel_1_1_cluster_dynamics_parameters.md#variable-discretedistancefactor)**  |

## Detailed Description

```cpp
template <int dim>
struct model::ClusterDynamicsParameters;
```

## Public Types Documentation

### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,dim,1> model::ClusterDynamicsParameters< dim >::VectorDim;
```


### typedef MatrixDim

```cpp
typedef Eigen::Matrix<double,dim,dim> model::ClusterDynamicsParameters< dim >::MatrixDim;
```


### typedef GrainContainerType

```cpp
typedef Polycrystal<dim>::GrainContainerType model::ClusterDynamicsParameters< dim >::GrainContainerType;
```


## Public Functions Documentation

### function ClusterDynamicsParameters

```cpp
ClusterDynamicsParameters(
    const DislocationDynamicsBase< dim > & ddBase
)
```


### function getMap

```cpp
std::map< std::pair< int, int >, double > getMap(
    const Eigen::Array< double, mSize *(mSize+1)/2, 3 > matrix_in
) const
```


### function getR1

```cpp
Eigen::Matrix< double, mSize, mSize > getR1() const
```


### function getR2

```cpp
std::vector< Eigen::Matrix< double, mSize, mSize > > getR2() const
```


### function getImmobileSpeciesBurgersMagnitude

```cpp
Eigen::Array< double, 1, iSize/2 > getImmobileSpeciesBurgersMagnitude(
    const GrainContainerType & grains
) const
```


### function getD

```cpp
std::map< size_t, std::vector< Eigen::Matrix< double, dim, dim > > > getD(
    const GrainContainerType & grains
) const
```


### function getDlocal

```cpp
std::vector< Eigen::Matrix< double, dim, dim > > getDlocal() const
```


### function getInvD

```cpp
std::map< size_t, std::vector< Eigen::Matrix< double, dim, dim > > > getInvD() const
```


### function getDetD

```cpp
std::map< size_t, Eigen::Array< double, mSize, 1 > > getDetD() const
```


### function getInitLoopSinks

```cpp
Eigen::Array< double, 1, iSize > getInitLoopSinks(
    const Eigen::Array< double, 1, iSize > initloopSinks_SI,
    const double b_SI
) const
```


### function equilibriumMobileConcentration

```cpp
Eigen::Array< double, 1, mSize > equilibriumMobileConcentration(
    const double & stressTrace
) const
```


### function dislocationMobileConcentration

```cpp
Eigen::Array< double, 1, mSize > dislocationMobileConcentration(
    const VectorDim & b,
    const VectorDim & t,
    const VectorDim & fPK,
    const MatrixDim & stress
) const
```


### function boundaryMobileConcentration

```cpp
Eigen::Array< double, 1, mSize > boundaryMobileConcentration(
    const double & stressTrace,
    const double & normalTraction
) const
```


### function sigmoid

```cpp
Eigen::Array< double, 1, iSize/2 > sigmoid(
    const Eigen::Array< double, 1, iSize/2 > & n
) const
```


### function rpyr

```cpp
Eigen::Array< double, 1, iSize/2 > rpyr(
    const Eigen::Array< double, 1, iSize/2 > & n
) const
```


### function rloop

```cpp
Eigen::Array< double, 1, iSize/2 > rloop(
    const Eigen::Array< double, 1, iSize/2 > & n
) const
```


### function sigmoidalVectorInterpolation

```cpp
Eigen::Array< double, 1, iSize/2 > sigmoidalVectorInterpolation(
    const Eigen::Array< double, 1, iSize/2 > & CI,
    const Eigen::Array< double, 1, iSize/2 > & N,
    const Eigen::Array< double, 1, iSize/2 > & lowValue,
    const Eigen::Array< double, 1, iSize/2 > & highValue
) const
```


### function clusterRadius

```cpp
Eigen::Array< double, 1, iSize/2 > clusterRadius(
    const Eigen::Array< double, 1, iSize/2 > & CI,
    const Eigen::Array< double, 1, iSize/2 > & N
) const
```


### function clusterDensity

```cpp
Eigen::Array< double, 1, iSize/2 > clusterDensity(
    const Eigen::Array< double, 1, iSize/2 > & CI,
    const Eigen::Array< double, 1, iSize/2 > & N
) const
```


### function sigmoidalMatrixInterpolation

```cpp
Eigen::Array< double, dim, dim > sigmoidalMatrixInterpolation(
    const Eigen::Array< double, 1, iSize/2 > & CI,
    const Eigen::Array< double, 1, iSize/2 > & N,
    const Eigen::Array< double, dim, dim > & lowValue,
    const Eigen::Array< double, dim, dim > & highValue,
    const int & index
) const
```


### function sigmoidalPlotVectorInterpolation

```cpp
Eigen::Array< double, 1, iSize/2 > sigmoidalPlotVectorInterpolation(
    const Eigen::Array< double, 1, iSize/2 > & CI,
    const Eigen::Array< double, 1, iSize/2 > & N,
    const Eigen::Array< double, 1, iSize/2 > & lowValue,
    const Eigen::Array< double, 1, iSize/2 > & highValue
) const
```


### function clusterPlotRadius

```cpp
Eigen::Array< double, 1, iSize/2 > clusterPlotRadius(
    const Eigen::Array< double, 1, iSize/2 > & CI,
    const Eigen::Array< double, 1, iSize/2 > & N
) const
```


## Public Attributes Documentation

### variable mSize

```cpp
static constexpr int mSize =1;
```


### variable iSize

```cpp
static constexpr int iSize =0;
```


### variable kB

```cpp
const double kB;
```


### variable T

```cpp
const double T;
```


### variable omega

```cpp
const double omega;
```


### variable b

```cpp
const double b;
```


### variable G0

```cpp
const double G0;
```


### variable msVector

```cpp
const Eigen::Array< double, 1, mSize > msVector;
```


### variable msRelRelaxVol

```cpp
const Eigen::Array< double, 1, mSize > msRelRelaxVol;
```


### variable msEf

```cpp
const Eigen::Array< double, 1, mSize > msEf;
```


### variable msEm

```cpp
const Eigen::Matrix< double, mSize, dim *(dim+1)/2 > msEm;
```


### variable msD0

```cpp
const Eigen::Matrix< double, mSize, dim *(dim+1)/2 > msD0;
```


### variable D

```cpp
const std::map< size_t, std::vector< Eigen::Matrix< double, dim, dim > > > D;
```


### variable invD

```cpp
const std::map< size_t, std::vector< Eigen::Matrix< double, dim, dim > > > invD;
```


### variable detD

```cpp
const std::map< size_t, Eigen::Array< double, mSize, 1 > > detD;
```


### variable msCascadeFractions

```cpp
const Eigen::Matrix< double, 1, mSize > msCascadeFractions;
```


### variable msSurvivingEfficiency

```cpp
const double msSurvivingEfficiency;
```


### variable G

```cpp
const Eigen::Matrix< double, mSize, 1 > G;
```


### variable otherSinks

```cpp
const Eigen::Array< double, 1, mSize > otherSinks;
```


### variable reactionMap

```cpp
const std::map< std::pair< int, int >, double > reactionMap;
```


### variable R1

```cpp
const Eigen::Matrix< double, mSize, mSize > R1;
```


### variable R1cd

```cpp
const Eigen::Matrix< double, mSize, mSize > R1cd;
```


### variable R2

```cpp
const std::vector< Eigen::Matrix< double, mSize, mSize > > R2;
```


### variable discreteDislocationBias

```cpp
const Eigen::Array< double, 2, mSize > discreteDislocationBias;
```


### variable immobileSpeciesVector

```cpp
const Eigen::Array< double, 1, iSize/2 > immobileSpeciesVector;
```


### variable immobileSpeciesRelRelaxVol

```cpp
const Eigen::Array< double, 1, iSize/2 > immobileSpeciesRelRelaxVol;
```


### variable immobileSpeciesBurgers

```cpp
const Eigen::Matrix< double, dim, iSize/2 > immobileSpeciesBurgers;
```


### variable immobileSpeciesBurgersMagnitude

```cpp
const Eigen::Array< double, 1, iSize/2 > immobileSpeciesBurgersMagnitude;
```


### variable a_bp

```cpp
const double a_bp;
```


### variable delVPyramid

```cpp
const double delVPyramid;
```


### variable w0

```cpp
const double w0;
```


### variable n_s

```cpp
const double n_s;
```


### variable Eb

```cpp
const Eigen::Array< double, 1, mSize > Eb;
```


### variable evc

```cpp
const double evc;
```


### variable Nvmax

```cpp
const double Nvmax;
```


### variable nmin

```cpp
const Eigen::Array< double, 1, iSize/2 > nmin;
```


### variable nmax

```cpp
const Eigen::Array< double, 1, iSize/2 > nmax;
```


### variable r_min

```cpp
const Eigen::Array< double, 1, iSize/2 > r_min;
```


### variable computeReactions

```cpp
const bool computeReactions;
```


### variable discreteDistanceFactor

```cpp
const double discreteDistanceFactor;
```


-------------------------------

Updated on 2026-07-21 at 19:07:54 +0000