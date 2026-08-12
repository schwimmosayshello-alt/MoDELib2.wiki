---

![Diagram](images/structmodel_1_1_cluster_dynamics_parameters__coll__graph.jpg)
title: model::ClusterDynamicsParameters

---

# model::ClusterDynamicsParameters



 [More...](#detailed-description)


`#include <ClusterDynamicsParameters.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](structmodel_1_1_cluster_dynamics_parameters#typedef-vectordim)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDim](structmodel_1_1_cluster_dynamics_parameters#typedef-matrixdim)**  |
| typedef [Polycrystal](classmodel_1_1_polycrystal)< dim >::[GrainContainerType](structmodel_1_1_cluster_dynamics_parameters#typedef-graincontainertype) | **[GrainContainerType](structmodel_1_1_cluster_dynamics_parameters#typedef-graincontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[ClusterDynamicsParameters](structmodel_1_1_cluster_dynamics_parameters#function-clusterdynamicsparameters)**(const [DislocationDynamicsBase](structmodel_1_1_dislocation_dynamics_base)< dim > & ddBase) |
| std::map< std::pair< int, int >, double > | **[getMap](structmodel_1_1_cluster_dynamics_parameters#function-getmap)**(const Eigen::Array< double, [mSize](structmodel_1_1_cluster_dynamics_parameters#variable-msize) *([mSize](structmodel_1_1_cluster_dynamics_parameters#variable-msize)+1)/2, 3 > matrix_in) const |
| Eigen::Matrix< double, [mSize](structmodel_1_1_cluster_dynamics_parameters#variable-msize), [mSize](structmodel_1_1_cluster_dynamics_parameters#variable-msize) > | **[getR1](structmodel_1_1_cluster_dynamics_parameters#function-getr1)**() const |
| [std::vector](infinite_displacement_8m#function-vector)< Eigen::Matrix< double, [mSize](structmodel_1_1_cluster_dynamics_parameters#variable-msize), [mSize](structmodel_1_1_cluster_dynamics_parameters#variable-msize) > > | **[getR2](structmodel_1_1_cluster_dynamics_parameters#function-getr2)**() const |
| Eigen::Array< double, 1, [iSize](structmodel_1_1_cluster_dynamics_parameters#variable-isize)/2 > | **[getImmobileSpeciesBurgersMagnitude](structmodel_1_1_cluster_dynamics_parameters#function-getimmobilespeciesburgersmagnitude)**(const [GrainContainerType](structmodel_1_1_cluster_dynamics_parameters#typedef-graincontainertype) & grains) const |
| std::map< size_t, [std::vector](infinite_displacement_8m#function-vector)< Eigen::Matrix< double, dim, dim > > > | **[getD](structmodel_1_1_cluster_dynamics_parameters#function-getd)**(const [GrainContainerType](structmodel_1_1_cluster_dynamics_parameters#typedef-graincontainertype) & grains) const |
| [std::vector](infinite_displacement_8m#function-vector)< Eigen::Matrix< double, dim, dim > > | **[getDlocal](structmodel_1_1_cluster_dynamics_parameters#function-getdlocal)**() const |
| std::map< size_t, [std::vector](infinite_displacement_8m#function-vector)< Eigen::Matrix< double, dim, dim > > > | **[getInvD](structmodel_1_1_cluster_dynamics_parameters#function-getinvd)**() const |
| std::map< size_t, Eigen::Array< double, [mSize](structmodel_1_1_cluster_dynamics_parameters#variable-msize), 1 > > | **[getDetD](structmodel_1_1_cluster_dynamics_parameters#function-getdetd)**() const |
| Eigen::Array< double, 1, [iSize](structmodel_1_1_cluster_dynamics_parameters#variable-isize) > | **[getInitLoopSinks](structmodel_1_1_cluster_dynamics_parameters#function-getinitloopsinks)**(const Eigen::Array< double, 1, [iSize](structmodel_1_1_cluster_dynamics_parameters#variable-isize) > initloopSinks_SI, const double b_SI) const |
| Eigen::Array< double, 1, [mSize](structmodel_1_1_cluster_dynamics_parameters#variable-msize) > | **[equilibriumMobileConcentration](structmodel_1_1_cluster_dynamics_parameters#function-equilibriummobileconcentration)**(const double & stressTrace) const |
| Eigen::Array< double, 1, [mSize](structmodel_1_1_cluster_dynamics_parameters#variable-msize) > | **[dislocationMobileConcentration](structmodel_1_1_cluster_dynamics_parameters#function-dislocationmobileconcentration)**(const [VectorDim](structmodel_1_1_cluster_dynamics_parameters#typedef-vectordim) & b, const [VectorDim](structmodel_1_1_cluster_dynamics_parameters#typedef-vectordim) & t, const [VectorDim](structmodel_1_1_cluster_dynamics_parameters#typedef-vectordim) & fPK, const [MatrixDim](structmodel_1_1_cluster_dynamics_parameters#typedef-matrixdim) & stress) const |
| Eigen::Array< double, 1, [mSize](structmodel_1_1_cluster_dynamics_parameters#variable-msize) > | **[boundaryMobileConcentration](structmodel_1_1_cluster_dynamics_parameters#function-boundarymobileconcentration)**(const double & stressTrace, const double & normalTraction) const |
| Eigen::Array< double, 1, [iSize](structmodel_1_1_cluster_dynamics_parameters#variable-isize)/2 > | **[sigmoid](structmodel_1_1_cluster_dynamics_parameters#function-sigmoid)**(const Eigen::Array< double, 1, [iSize](structmodel_1_1_cluster_dynamics_parameters#variable-isize)/2 > & n) const |
| Eigen::Array< double, 1, [iSize](structmodel_1_1_cluster_dynamics_parameters#variable-isize)/2 > | **[rpyr](structmodel_1_1_cluster_dynamics_parameters#function-rpyr)**(const Eigen::Array< double, 1, [iSize](structmodel_1_1_cluster_dynamics_parameters#variable-isize)/2 > & n) const |
| Eigen::Array< double, 1, [iSize](structmodel_1_1_cluster_dynamics_parameters#variable-isize)/2 > | **[rloop](structmodel_1_1_cluster_dynamics_parameters#function-rloop)**(const Eigen::Array< double, 1, [iSize](structmodel_1_1_cluster_dynamics_parameters#variable-isize)/2 > & n) const |
| Eigen::Array< double, 1, [iSize](structmodel_1_1_cluster_dynamics_parameters#variable-isize)/2 > | **[sigmoidalVectorInterpolation](structmodel_1_1_cluster_dynamics_parameters#function-sigmoidalvectorinterpolation)**(const Eigen::Array< double, 1, [iSize](structmodel_1_1_cluster_dynamics_parameters#variable-isize)/2 > & CI, const Eigen::Array< double, 1, [iSize](structmodel_1_1_cluster_dynamics_parameters#variable-isize)/2 > & N, const Eigen::Array< double, 1, [iSize](structmodel_1_1_cluster_dynamics_parameters#variable-isize)/2 > & lowValue, const Eigen::Array< double, 1, [iSize](structmodel_1_1_cluster_dynamics_parameters#variable-isize)/2 > & highValue) const |
| Eigen::Array< double, 1, [iSize](structmodel_1_1_cluster_dynamics_parameters#variable-isize)/2 > | **[clusterRadius](structmodel_1_1_cluster_dynamics_parameters#function-clusterradius)**(const Eigen::Array< double, 1, [iSize](structmodel_1_1_cluster_dynamics_parameters#variable-isize)/2 > & CI, const Eigen::Array< double, 1, [iSize](structmodel_1_1_cluster_dynamics_parameters#variable-isize)/2 > & N) const |
| Eigen::Array< double, 1, [iSize](structmodel_1_1_cluster_dynamics_parameters#variable-isize)/2 > | **[clusterDensity](structmodel_1_1_cluster_dynamics_parameters#function-clusterdensity)**(const Eigen::Array< double, 1, [iSize](structmodel_1_1_cluster_dynamics_parameters#variable-isize)/2 > & CI, const Eigen::Array< double, 1, [iSize](structmodel_1_1_cluster_dynamics_parameters#variable-isize)/2 > & N) const |
| Eigen::Array< double, dim, dim > | **[sigmoidalMatrixInterpolation](structmodel_1_1_cluster_dynamics_parameters#function-sigmoidalmatrixinterpolation)**(const Eigen::Array< double, 1, [iSize](structmodel_1_1_cluster_dynamics_parameters#variable-isize)/2 > & CI, const Eigen::Array< double, 1, [iSize](structmodel_1_1_cluster_dynamics_parameters#variable-isize)/2 > & N, const Eigen::Array< double, dim, dim > & lowValue, const Eigen::Array< double, dim, dim > & highValue, const int & index) const |
| Eigen::Array< double, 1, [iSize](structmodel_1_1_cluster_dynamics_parameters#variable-isize)/2 > | **[sigmoidalPlotVectorInterpolation](structmodel_1_1_cluster_dynamics_parameters#function-sigmoidalplotvectorinterpolation)**(const Eigen::Array< double, 1, [iSize](structmodel_1_1_cluster_dynamics_parameters#variable-isize)/2 > & CI, const Eigen::Array< double, 1, [iSize](structmodel_1_1_cluster_dynamics_parameters#variable-isize)/2 > & N, const Eigen::Array< double, 1, [iSize](structmodel_1_1_cluster_dynamics_parameters#variable-isize)/2 > & lowValue, const Eigen::Array< double, 1, [iSize](structmodel_1_1_cluster_dynamics_parameters#variable-isize)/2 > & highValue) const |
| Eigen::Array< double, 1, [iSize](structmodel_1_1_cluster_dynamics_parameters#variable-isize)/2 > | **[clusterPlotRadius](structmodel_1_1_cluster_dynamics_parameters#function-clusterplotradius)**(const Eigen::Array< double, 1, [iSize](structmodel_1_1_cluster_dynamics_parameters#variable-isize)/2 > & CI, const Eigen::Array< double, 1, [iSize](structmodel_1_1_cluster_dynamics_parameters#variable-isize)/2 > & N) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[mSize](structmodel_1_1_cluster_dynamics_parameters#variable-msize)**  |
| constexpr int | **[iSize](structmodel_1_1_cluster_dynamics_parameters#variable-isize)**  |
| const double | **[kB](structmodel_1_1_cluster_dynamics_parameters#variable-kb)**  |
| const double | **[T](structmodel_1_1_cluster_dynamics_parameters#variable-t)**  |
| const double | **[omega](structmodel_1_1_cluster_dynamics_parameters#variable-omega)**  |
| const double | **[b](structmodel_1_1_cluster_dynamics_parameters#variable-b)**  |
| const double | **[G0](structmodel_1_1_cluster_dynamics_parameters#variable-g0)**  |
| const Eigen::Array< double, 1, [mSize](structmodel_1_1_cluster_dynamics_parameters#variable-msize) > | **[msVector](structmodel_1_1_cluster_dynamics_parameters#variable-msvector)**  |
| const Eigen::Array< double, 1, [mSize](structmodel_1_1_cluster_dynamics_parameters#variable-msize) > | **[msRelRelaxVol](structmodel_1_1_cluster_dynamics_parameters#variable-msrelrelaxvol)**  |
| const Eigen::Array< double, 1, [mSize](structmodel_1_1_cluster_dynamics_parameters#variable-msize) > | **[msEf](structmodel_1_1_cluster_dynamics_parameters#variable-msef)**  |
| const Eigen::Matrix< double, [mSize](structmodel_1_1_cluster_dynamics_parameters#variable-msize), dim *(dim+1)/2 > | **[msEm](structmodel_1_1_cluster_dynamics_parameters#variable-msem)**  |
| const Eigen::Matrix< double, [mSize](structmodel_1_1_cluster_dynamics_parameters#variable-msize), dim *(dim+1)/2 > | **[msD0](structmodel_1_1_cluster_dynamics_parameters#variable-msd0)**  |
| const std::map< size_t, [std::vector](infinite_displacement_8m#function-vector)< Eigen::Matrix< double, dim, dim > > > | **[D](structmodel_1_1_cluster_dynamics_parameters#variable-d)**  |
| const std::map< size_t, [std::vector](infinite_displacement_8m#function-vector)< Eigen::Matrix< double, dim, dim > > > | **[invD](structmodel_1_1_cluster_dynamics_parameters#variable-invd)**  |
| const std::map< size_t, Eigen::Array< double, [mSize](structmodel_1_1_cluster_dynamics_parameters#variable-msize), 1 > > | **[detD](structmodel_1_1_cluster_dynamics_parameters#variable-detd)**  |
| const Eigen::Matrix< double, 1, [mSize](structmodel_1_1_cluster_dynamics_parameters#variable-msize) > | **[msCascadeFractions](structmodel_1_1_cluster_dynamics_parameters#variable-mscascadefractions)**  |
| const double | **[msSurvivingEfficiency](structmodel_1_1_cluster_dynamics_parameters#variable-mssurvivingefficiency)**  |
| const Eigen::Matrix< double, [mSize](structmodel_1_1_cluster_dynamics_parameters#variable-msize), 1 > | **[G](structmodel_1_1_cluster_dynamics_parameters#variable-g)**  |
| const Eigen::Array< double, 1, [mSize](structmodel_1_1_cluster_dynamics_parameters#variable-msize) > | **[otherSinks](structmodel_1_1_cluster_dynamics_parameters#variable-othersinks)**  |
| const std::map< std::pair< int, int >, double > | **[reactionMap](structmodel_1_1_cluster_dynamics_parameters#variable-reactionmap)**  |
| const Eigen::Matrix< double, [mSize](structmodel_1_1_cluster_dynamics_parameters#variable-msize), [mSize](structmodel_1_1_cluster_dynamics_parameters#variable-msize) > | **[R1](structmodel_1_1_cluster_dynamics_parameters#variable-r1)**  |
| const Eigen::Matrix< double, [mSize](structmodel_1_1_cluster_dynamics_parameters#variable-msize), [mSize](structmodel_1_1_cluster_dynamics_parameters#variable-msize) > | **[R1cd](structmodel_1_1_cluster_dynamics_parameters#variable-r1cd)**  |
| const [std::vector](infinite_displacement_8m#function-vector)< Eigen::Matrix< double, [mSize](structmodel_1_1_cluster_dynamics_parameters#variable-msize), [mSize](structmodel_1_1_cluster_dynamics_parameters#variable-msize) > > | **[R2](structmodel_1_1_cluster_dynamics_parameters#variable-r2)**  |
| const Eigen::Array< double, 2, [mSize](structmodel_1_1_cluster_dynamics_parameters#variable-msize) > | **[discreteDislocationBias](structmodel_1_1_cluster_dynamics_parameters#variable-discretedislocationbias)**  |
| const Eigen::Array< double, 1, [iSize](structmodel_1_1_cluster_dynamics_parameters#variable-isize)/2 > | **[immobileSpeciesVector](structmodel_1_1_cluster_dynamics_parameters#variable-immobilespeciesvector)**  |
| const Eigen::Array< double, 1, [iSize](structmodel_1_1_cluster_dynamics_parameters#variable-isize)/2 > | **[immobileSpeciesRelRelaxVol](structmodel_1_1_cluster_dynamics_parameters#variable-immobilespeciesrelrelaxvol)**  |
| const Eigen::Matrix< double, dim, [iSize](structmodel_1_1_cluster_dynamics_parameters#variable-isize)/2 > | **[immobileSpeciesBurgers](structmodel_1_1_cluster_dynamics_parameters#variable-immobilespeciesburgers)**  |
| const Eigen::Array< double, 1, [iSize](structmodel_1_1_cluster_dynamics_parameters#variable-isize)/2 > | **[immobileSpeciesBurgersMagnitude](structmodel_1_1_cluster_dynamics_parameters#variable-immobilespeciesburgersmagnitude)**  |
| const double | **[a_bp](structmodel_1_1_cluster_dynamics_parameters#variable-a-bp)**  |
| const double | **[delVPyramid](structmodel_1_1_cluster_dynamics_parameters#variable-delvpyramid)**  |
| const double | **[w0](structmodel_1_1_cluster_dynamics_parameters#variable-w0)**  |
| const double | **[n_s](structmodel_1_1_cluster_dynamics_parameters#variable-n-s)**  |
| const Eigen::Array< double, 1, [mSize](structmodel_1_1_cluster_dynamics_parameters#variable-msize) > | **[Eb](structmodel_1_1_cluster_dynamics_parameters#variable-eb)**  |
| const double | **[evc](structmodel_1_1_cluster_dynamics_parameters#variable-evc)**  |
| const double | **[Nvmax](structmodel_1_1_cluster_dynamics_parameters#variable-nvmax)**  |
| const Eigen::Array< double, 1, [iSize](structmodel_1_1_cluster_dynamics_parameters#variable-isize)/2 > | **[nmin](structmodel_1_1_cluster_dynamics_parameters#variable-nmin)**  |
| const Eigen::Array< double, 1, [iSize](structmodel_1_1_cluster_dynamics_parameters#variable-isize)/2 > | **[nmax](structmodel_1_1_cluster_dynamics_parameters#variable-nmax)**  |
| const Eigen::Array< double, 1, [iSize](structmodel_1_1_cluster_dynamics_parameters#variable-isize)/2 > | **[r_min](structmodel_1_1_cluster_dynamics_parameters#variable-r-min)**  |
| const bool | **[computeReactions](structmodel_1_1_cluster_dynamics_parameters#variable-computereactions)**  |
| const double | **[discreteDistanceFactor](structmodel_1_1_cluster_dynamics_parameters#variable-discretedistancefactor)**  |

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

Updated on 2026-08-12 at 16:12:46 +0000
