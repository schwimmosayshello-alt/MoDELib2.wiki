---

![Diagram](images/structmodel_1_1_glide_plane_noise_base__inherit__graph.jpg)
title: model::GlidePlaneNoiseBase

---

# model::GlidePlaneNoiseBase



 [More...](#detailed-description)


`#include <GlidePlaneNoiseBase.h>`

Inherits from [model::UniformPeriodicGrid< 2 >](structmodel_1_1_uniform_periodic_grid), std::vector< NoiseType >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [NoiseTraitsBase::REAL_SCALAR](structmodel_1_1_noise_traits_base#typedef-real-scalar) | **[REAL_SCALAR](structmodel_1_1_glide_plane_noise_base#typedef-real-scalar)**  |
| typedef [NoiseTraitsBase::COMPLEX](structmodel_1_1_noise_traits_base#typedef-complex) | **[COMPLEX](structmodel_1_1_glide_plane_noise_base#typedef-complex)**  |
| typedef [NoiseTraitsBase::GridSizeType](structmodel_1_1_noise_traits_base#typedef-gridsizetype) | **[GridSizeType](structmodel_1_1_glide_plane_noise_base#typedef-gridsizetype)**  |
| typedef [NoiseTraitsBase::GridSpacingType](structmodel_1_1_noise_traits_base#typedef-gridspacingtype) | **[GridSpacingType](structmodel_1_1_glide_plane_noise_base#typedef-gridspacingtype)**  |
| typedef [NoiseTraits](structmodel_1_1_noise_traits)< [N](test_straight_exp_8m#variable-n) >::[NoiseType](structmodel_1_1_glide_plane_noise_base#typedef-noisetype) | **[NoiseType](structmodel_1_1_glide_plane_noise_base#typedef-noisetype)**  |
| typedef [NoiseTraits](structmodel_1_1_noise_traits)< [N](test_straight_exp_8m#variable-n) >::[NoiseContainerType](structmodel_1_1_glide_plane_noise_base#typedef-noisecontainertype) | **[NoiseContainerType](structmodel_1_1_glide_plane_noise_base#typedef-noisecontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [REAL_SCALAR](structmodel_1_1_glide_plane_noise_base#typedef-real-scalar) | **[Wk_Cai](structmodel_1_1_glide_plane_noise_base#function-wk-cai)**([REAL_SCALAR](structmodel_1_1_glide_plane_noise_base#typedef-real-scalar) kx, [REAL_SCALAR](structmodel_1_1_glide_plane_noise_base#typedef-real-scalar) ky, [REAL_SCALAR](structmodel_1_1_glide_plane_noise_base#typedef-real-scalar) kz, [REAL_SCALAR](structmodel_1_1_glide_plane_noise_base#typedef-real-scalar) a) |
| [REAL_SCALAR](structmodel_1_1_glide_plane_noise_base#typedef-real-scalar) | **[Wk_Cai_squared](structmodel_1_1_glide_plane_noise_base#function-wk-cai-squared)**([REAL_SCALAR](structmodel_1_1_glide_plane_noise_base#typedef-real-scalar) kx, [REAL_SCALAR](structmodel_1_1_glide_plane_noise_base#typedef-real-scalar) ky, [REAL_SCALAR](structmodel_1_1_glide_plane_noise_base#typedef-real-scalar) kz, [REAL_SCALAR](structmodel_1_1_glide_plane_noise_base#typedef-real-scalar) a) |
| [REAL_SCALAR](structmodel_1_1_glide_plane_noise_base#typedef-real-scalar) | **[W_Cai](structmodel_1_1_glide_plane_noise_base#function-w-cai)**([REAL_SCALAR](structmodel_1_1_glide_plane_noise_base#typedef-real-scalar) r2, [REAL_SCALAR](structmodel_1_1_glide_plane_noise_base#typedef-real-scalar) a) |
| [REAL_SCALAR](structmodel_1_1_glide_plane_noise_base#typedef-real-scalar) | **[W_t_Cai](structmodel_1_1_glide_plane_noise_base#function-w-t-cai)**([REAL_SCALAR](structmodel_1_1_glide_plane_noise_base#typedef-real-scalar) r2, [REAL_SCALAR](structmodel_1_1_glide_plane_noise_base#typedef-real-scalar) a) |
| [std::vector](infinite_displacement_8m#function-vector)< [COMPLEX](structmodel_1_1_glide_plane_noise_base#typedef-complex) * > | **[originalKCorrelations](structmodel_1_1_glide_plane_noise_base#function-originalkcorrelations)**() const |
| [std::vector](infinite_displacement_8m#function-vector)< [COMPLEX](structmodel_1_1_glide_plane_noise_base#typedef-complex) * > | **[noisyKCorrelations](structmodel_1_1_glide_plane_noise_base#function-noisykcorrelations)**(const [std::vector](infinite_displacement_8m#function-vector)< [COMPLEX](structmodel_1_1_glide_plane_noise_base#typedef-complex) * > & okCorr, std::default_random_engine & generator, std::normal_distribution< [REAL_SCALAR](structmodel_1_1_glide_plane_noise_base#typedef-real-scalar) > & distribution) const |
| [std::vector](infinite_displacement_8m#function-vector)< [REAL_SCALAR](structmodel_1_1_glide_plane_noise_base#typedef-real-scalar) * > | **[realNoise](structmodel_1_1_glide_plane_noise_base#function-realnoise)**(const [std::vector](infinite_displacement_8m#function-vector)< [COMPLEX](structmodel_1_1_glide_plane_noise_base#typedef-complex) * > & nkCorr) const |
| [std::vector](infinite_displacement_8m#function-vector)< [std::vector](infinite_displacement_8m#function-vector)< double > > | **[averageNoiseCorrelation](structmodel_1_1_glide_plane_noise_base#function-averagenoisecorrelation)**(const int & reps) const |
| [std::vector](infinite_displacement_8m#function-vector)< [std::vector](infinite_displacement_8m#function-vector)< double > > | **[sampleAverageNoise](structmodel_1_1_glide_plane_noise_base#function-sampleaveragenoise)**(const int & reps) const |
| | **[GlidePlaneNoiseBase](structmodel_1_1_glide_plane_noise_base#function-glideplanenoisebase)**(const [std::string](triangle_8cpp#variable-string) & tag_in, const int & seed_in, const [NoiseTraitsBase::GridSizeType](structmodel_1_1_noise_traits_base#typedef-gridsizetype) & gridSize_in, const [NoiseTraitsBase::GridSpacingType](structmodel_1_1_noise_traits_base#typedef-gridspacingtype) & gridSpacing_SI_in, const Eigen::Matrix< double, 2, 2 > & latticeBasis) |
| virtual | **[~GlidePlaneNoiseBase](structmodel_1_1_glide_plane_noise_base#function-~glideplanenoisebase)**() |
| void | **[computeRealNoise](structmodel_1_1_glide_plane_noise_base#function-computerealnoise)**() |
| void | **[computeRealNoiseStatistics](structmodel_1_1_glide_plane_noise_base#function-computerealnoisestatistics)**(const [PolycrystallineMaterialBase](structmodel_1_1_polycrystalline_material_base) & mat) const |
| [GridSizeType](structmodel_1_1_glide_plane_noise_base#typedef-gridsizetype) | **[rowAndColIndices](structmodel_1_1_glide_plane_noise_base#function-rowandcolindices)**(const int & storageIndex) const |
| int | **[storageIndex](structmodel_1_1_glide_plane_noise_base#function-storageindex)**(const int & i, const int & j) const |
| void | **[writeFieldSlice](structmodel_1_1_glide_plane_noise_base#function-writefieldslice)**() const |
| const [NoiseContainerType](structmodel_1_1_glide_plane_noise_base#typedef-noisecontainertype) & | **[noiseVector](structmodel_1_1_glide_plane_noise_base#function-noisevector)**() const |
| [NoiseContainerType](structmodel_1_1_glide_plane_noise_base#typedef-noisecontainertype) & | **[noiseVector](structmodel_1_1_glide_plane_noise_base#function-noisevector)**() |
| virtual std::array< [COMPLEX](structmodel_1_1_glide_plane_noise_base#typedef-complex), [N](test_straight_exp_8m#variable-n) > | **[kCorrelations](structmodel_1_1_glide_plane_noise_base#function-kcorrelations)**(const Eigen::Matrix< double, 3, 1 > & k, const Eigen::Matrix< int, 3, 1 > & kID) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [std::string](triangle_8cpp#variable-string) | **[tag](structmodel_1_1_glide_plane_noise_base#variable-tag)**  |
| const int | **[seed](structmodel_1_1_glide_plane_noise_base#variable-seed)**  |
| const [GridSizeType](structmodel_1_1_glide_plane_noise_base#typedef-gridsizetype) | **[gridSize](structmodel_1_1_glide_plane_noise_base#variable-gridsize)**  |
| const [GridSpacingType](structmodel_1_1_glide_plane_noise_base#typedef-gridspacingtype) | **[gridSpacing](structmodel_1_1_glide_plane_noise_base#variable-gridspacing)**  |
| const [GridSpacingType](structmodel_1_1_glide_plane_noise_base#typedef-gridspacingtype) | **[gridLength](structmodel_1_1_glide_plane_noise_base#variable-gridlength)**  |
| const Eigen::Matrix< double, 2, 2 > | **[invTransposeLatticeBasis](structmodel_1_1_glide_plane_noise_base#variable-invtransposelatticebasis)**  |
| const int & | **[NX](structmodel_1_1_glide_plane_noise_base#variable-nx)**  |
| const int & | **[NY](structmodel_1_1_glide_plane_noise_base#variable-ny)**  |
| const int & | **[NZ](structmodel_1_1_glide_plane_noise_base#variable-nz)**  |
| const int | **[NK](structmodel_1_1_glide_plane_noise_base#variable-nk)**  |
| const int | **[NR](structmodel_1_1_glide_plane_noise_base#variable-nr)**  |
| const double & | **[LX](structmodel_1_1_glide_plane_noise_base#variable-lx)**  |
| const double & | **[LY](structmodel_1_1_glide_plane_noise_base#variable-ly)**  |
| const double & | **[LZ](structmodel_1_1_glide_plane_noise_base#variable-lz)**  |

## Additional inherited members

**Public Types inherited from [model::UniformPeriodicGrid< 2 >](structmodel_1_1_uniform_periodic_grid)**

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Array< int,dim, 1 > | **[ArrayDimI](structmodel_1_1_uniform_periodic_grid#typedef-arraydimi)**  |
| typedef Eigen::Array< double, dim, 1 > | **[ArrayDimD](structmodel_1_1_uniform_periodic_grid#typedef-arraydimd)**  |

**Public Functions inherited from [model::UniformPeriodicGrid< 2 >](structmodel_1_1_uniform_periodic_grid)**

|                | Name           |
| -------------- | -------------- |
| | **[UniformPeriodicGrid](structmodel_1_1_uniform_periodic_grid#function-uniformperiodicgrid)**(const [ArrayDimI](structmodel_1_1_uniform_periodic_grid#typedef-arraydimi) & gridSize_in, const [ArrayDimD](structmodel_1_1_uniform_periodic_grid#typedef-arraydimd) & gridSpacing_in) |
| std::array< [ArrayDimI](structmodel_1_1_uniform_periodic_grid#typedef-arraydimi), [CTM::pow](structmodel_1_1_c_t_m#function-pow)(2, dim)> | **[posToCornerIdx](structmodel_1_1_uniform_periodic_grid#function-postocorneridx)**(const [ArrayDimD](structmodel_1_1_uniform_periodic_grid#typedef-arraydimd) & localPos) const |
| std::array< [ArrayDimI](structmodel_1_1_uniform_periodic_grid#typedef-arraydimi), [CTM::pow](structmodel_1_1_c_t_m#function-pow)(2, dim)> | **[posToPeriodicCornerIdx](structmodel_1_1_uniform_periodic_grid#function-postoperiodiccorneridx)**(const [ArrayDimD](structmodel_1_1_uniform_periodic_grid#typedef-arraydimd) & localPos) const |
| [ArrayDimD](structmodel_1_1_uniform_periodic_grid#typedef-arraydimd) | **[idxToPos](structmodel_1_1_uniform_periodic_grid#function-idxtopos)**(const [ArrayDimI](structmodel_1_1_uniform_periodic_grid#typedef-arraydimi) & idx) const |
| std::array< double, [CTM::pow](structmodel_1_1_c_t_m#function-pow)(2, dim)> | **[posToWeights](structmodel_1_1_uniform_periodic_grid#function-postoweights)**(const [ArrayDimD](structmodel_1_1_uniform_periodic_grid#typedef-arraydimd) & localPos) const |
| std::pair< std::array< [ArrayDimI](structmodel_1_1_uniform_periodic_grid#typedef-arraydimi), [CTM::pow](structmodel_1_1_c_t_m#function-pow)(2, dim)>, std::array< double, [CTM::pow](structmodel_1_1_c_t_m#function-pow)(2, dim)> > | **[posToPeriodicCornerIdxAndWeights](structmodel_1_1_uniform_periodic_grid#function-postoperiodiccorneridxandweights)**(const [ArrayDimD](structmodel_1_1_uniform_periodic_grid#typedef-arraydimd) & localPos) const |
| std::pair< [ArrayDimI](structmodel_1_1_uniform_periodic_grid#typedef-arraydimi), [ArrayDimI](structmodel_1_1_uniform_periodic_grid#typedef-arraydimi) > | **[posToIdx](structmodel_1_1_uniform_periodic_grid#function-postoidx)**(const [ArrayDimD](structmodel_1_1_uniform_periodic_grid#typedef-arraydimd) & localPos) const |
| std::pair< [ArrayDimI](structmodel_1_1_uniform_periodic_grid#typedef-arraydimi), [ArrayDimI](structmodel_1_1_uniform_periodic_grid#typedef-arraydimi) > | **[posToPeriodicIdx](structmodel_1_1_uniform_periodic_grid#function-postoperiodicidx)**(const [ArrayDimD](structmodel_1_1_uniform_periodic_grid#typedef-arraydimd) & localPos) const |
| [ArrayDimI](structmodel_1_1_uniform_periodic_grid#typedef-arraydimi) | **[idxToPeriodicIdx](structmodel_1_1_uniform_periodic_grid#function-idxtoperiodicidx)**(const [ArrayDimI](structmodel_1_1_uniform_periodic_grid#typedef-arraydimi) & gi) const |
| std::pair< [ArrayDimI](structmodel_1_1_uniform_periodic_grid#typedef-arraydimi), [ArrayDimI](structmodel_1_1_uniform_periodic_grid#typedef-arraydimi) > | **[idxToPeriodicIdx](structmodel_1_1_uniform_periodic_grid#function-idxtoperiodicidx)**(const std::pair< [ArrayDimI](structmodel_1_1_uniform_periodic_grid#typedef-arraydimi), [ArrayDimI](structmodel_1_1_uniform_periodic_grid#typedef-arraydimi) > & idx) const |
| std::array< [ArrayDimI](structmodel_1_1_uniform_periodic_grid#typedef-arraydimi), [CTM::pow](structmodel_1_1_c_t_m#function-pow)(2, dim)> | **[cornerIdx](structmodel_1_1_uniform_periodic_grid#function-corneridx)**(const std::pair< [ArrayDimI](structmodel_1_1_uniform_periodic_grid#typedef-arraydimi), [ArrayDimI](structmodel_1_1_uniform_periodic_grid#typedef-arraydimi) > & idx) |


## Detailed Description

```cpp
template <int N>
struct model::GlidePlaneNoiseBase;
```

## Public Types Documentation

### typedef REAL_SCALAR

```cpp
typedef NoiseTraitsBase::REAL_SCALAR model::GlidePlaneNoiseBase< N >::REAL_SCALAR;
```


### typedef COMPLEX

```cpp
typedef NoiseTraitsBase::COMPLEX model::GlidePlaneNoiseBase< N >::COMPLEX;
```


### typedef GridSizeType

```cpp
typedef NoiseTraitsBase::GridSizeType model::GlidePlaneNoiseBase< N >::GridSizeType;
```


### typedef GridSpacingType

```cpp
typedef NoiseTraitsBase::GridSpacingType model::GlidePlaneNoiseBase< N >::GridSpacingType;
```


### typedef NoiseType

```cpp
typedef NoiseTraits<N>::NoiseType model::GlidePlaneNoiseBase< N >::NoiseType;
```


### typedef NoiseContainerType

```cpp
typedef NoiseTraits<N>::NoiseContainerType model::GlidePlaneNoiseBase< N >::NoiseContainerType;
```


## Public Functions Documentation

### function Wk_Cai

```cpp
static REAL_SCALAR Wk_Cai(
    REAL_SCALAR kx,
    REAL_SCALAR ky,
    REAL_SCALAR kz,
    REAL_SCALAR a
)
```


### function Wk_Cai_squared

```cpp
static REAL_SCALAR Wk_Cai_squared(
    REAL_SCALAR kx,
    REAL_SCALAR ky,
    REAL_SCALAR kz,
    REAL_SCALAR a
)
```


### function W_Cai

```cpp
static REAL_SCALAR W_Cai(
    REAL_SCALAR r2,
    REAL_SCALAR a
)
```


### function W_t_Cai

```cpp
static REAL_SCALAR W_t_Cai(
    REAL_SCALAR r2,
    REAL_SCALAR a
)
```


### function originalKCorrelations

```cpp
std::vector< COMPLEX * > originalKCorrelations() const
```


### function noisyKCorrelations

```cpp
std::vector< COMPLEX * > noisyKCorrelations(
    const std::vector< COMPLEX * > & okCorr,
    std::default_random_engine & generator,
    std::normal_distribution< REAL_SCALAR > & distribution
) const
```


### function realNoise

```cpp
std::vector< REAL_SCALAR * > realNoise(
    const std::vector< COMPLEX * > & nkCorr
) const
```


### function averageNoiseCorrelation

```cpp
std::vector< std::vector< double > > averageNoiseCorrelation(
    const int & reps
) const
```


### function sampleAverageNoise

```cpp
std::vector< std::vector< double > > sampleAverageNoise(
    const int & reps
) const
```


### function GlidePlaneNoiseBase

```cpp
GlidePlaneNoiseBase(
    const std::string & tag_in,
    const int & seed_in,
    const NoiseTraitsBase::GridSizeType & gridSize_in,
    const NoiseTraitsBase::GridSpacingType & gridSpacing_SI_in,
    const Eigen::Matrix< double, 2, 2 > & latticeBasis
)
```


### function ~GlidePlaneNoiseBase

```cpp
inline virtual ~GlidePlaneNoiseBase()
```


### function computeRealNoise

```cpp
void computeRealNoise()
```


### function computeRealNoiseStatistics

```cpp
void computeRealNoiseStatistics(
    const PolycrystallineMaterialBase & mat
) const
```


### function rowAndColIndices

```cpp
GridSizeType rowAndColIndices(
    const int & storageIndex
) const
```


### function storageIndex

```cpp
int storageIndex(
    const int & i,
    const int & j
) const
```


localPosthe position vector on the grid 

The grid index periodically wrapped within the gridSize bounds


### function writeFieldSlice

```cpp
void writeFieldSlice() const
```


### function noiseVector

```cpp
const NoiseContainerType & noiseVector() const
```


### function noiseVector

```cpp
NoiseContainerType & noiseVector()
```


### function kCorrelations

```cpp
inline virtual std::array< COMPLEX, N > kCorrelations(
    const Eigen::Matrix< double, 3, 1 > & k,
    const Eigen::Matrix< int, 3, 1 > & kID
) const
```


**Reimplemented by**: [model::MDStackingFaultNoise::kCorrelations](structmodel_1_1_m_d_stacking_fault_noise#function-kcorrelations), [model::AnalyticalSolidSolutionNoise::kCorrelations](structmodel_1_1_analytical_solid_solution_noise#function-kcorrelations), [model::MDSolidSolutionNoise::kCorrelations](structmodel_1_1_m_d_solid_solution_noise#function-kcorrelations)


## Public Attributes Documentation

### variable tag

```cpp
const std::string tag;
```


### variable seed

```cpp
const int seed;
```


### variable gridSize

```cpp
const GridSizeType gridSize;
```


### variable gridSpacing

```cpp
const GridSpacingType gridSpacing;
```


### variable gridLength

```cpp
const GridSpacingType gridLength;
```


### variable invTransposeLatticeBasis

```cpp
const Eigen::Matrix< double, 2, 2 > invTransposeLatticeBasis;
```


### variable NX

```cpp
const int & NX;
```


### variable NY

```cpp
const int & NY;
```


### variable NZ

```cpp
const int & NZ;
```


### variable NK

```cpp
const int NK;
```


### variable NR

```cpp
const int NR;
```


### variable LX

```cpp
const double & LX;
```


### variable LY

```cpp
const double & LY;
```


### variable LZ

```cpp
const double & LZ;
```


-------------------------------

Updated on 2026-08-12 at 16:12:46 +0000
