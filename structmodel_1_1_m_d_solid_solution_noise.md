---

![Diagram](images/structmodel_1_1_m_d_solid_solution_noise__inherit__graph.jpg)
title: model::MDSolidSolutionNoise

---

# model::MDSolidSolutionNoise






`#include <MDSolidSolutionNoise.h>`

Inherits from [model::GlidePlaneNoiseBase< 2 >](structmodel_1_1_glide_plane_noise_base), [model::UniformPeriodicGrid< 2 >](structmodel_1_1_uniform_periodic_grid), std::vector< NoiseType >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [NoiseTraits](structmodel_1_1_noise_traits)< 2 >::[REAL_SCALAR](structmodel_1_1_m_d_solid_solution_noise#typedef-real-scalar) | **[REAL_SCALAR](structmodel_1_1_m_d_solid_solution_noise#typedef-real-scalar)**  |
| typedef [NoiseTraits](structmodel_1_1_noise_traits)< 2 >::[COMPLEX](structmodel_1_1_m_d_solid_solution_noise#typedef-complex) | **[COMPLEX](structmodel_1_1_m_d_solid_solution_noise#typedef-complex)**  |
| typedef [NoiseTraits](structmodel_1_1_noise_traits)< 2 >::[GridSizeType](structmodel_1_1_m_d_solid_solution_noise#typedef-gridsizetype) | **[GridSizeType](structmodel_1_1_m_d_solid_solution_noise#typedef-gridsizetype)**  |
| typedef [NoiseTraitsBase::GridSpacingType](structmodel_1_1_noise_traits_base#typedef-gridspacingtype) | **[GridSpacingType](structmodel_1_1_m_d_solid_solution_noise#typedef-gridspacingtype)**  |
| typedef [NoiseTraits](structmodel_1_1_noise_traits)< 2 >::[NoiseType](structmodel_1_1_m_d_solid_solution_noise#typedef-noisetype) | **[NoiseType](structmodel_1_1_m_d_solid_solution_noise#typedef-noisetype)**  |
| typedef [NoiseTraits](structmodel_1_1_noise_traits)< 2 >::[NoiseContainerType](structmodel_1_1_m_d_solid_solution_noise#typedef-noisecontainertype) | **[NoiseContainerType](structmodel_1_1_m_d_solid_solution_noise#typedef-noisecontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[MDSolidSolutionNoise](structmodel_1_1_m_d_solid_solution_noise#function-mdsolidsolutionnoise)**(const [PolycrystallineMaterialBase](structmodel_1_1_polycrystalline_material_base) & mat, const [std::string](triangle_8cpp#variable-string) & tag, const [std::string](triangle_8cpp#variable-string) & correlationFile_xz, const [std::string](triangle_8cpp#variable-string) & correlationFile_yz, const int & seed, const [GridSizeType](structmodel_1_1_m_d_solid_solution_noise#typedef-gridsizetype) & gridSize, const [GridSpacingType](structmodel_1_1_m_d_solid_solution_noise#typedef-gridspacingtype) & gridSpacing, const Eigen::Matrix< double, 2, 2 > & latticeBasis, const double & a_Cai_in) |
| virtual std::array< [COMPLEX](structmodel_1_1_m_d_solid_solution_noise#typedef-complex), 2 > | **[kCorrelations](structmodel_1_1_m_d_solid_solution_noise#function-kcorrelations)**(const Eigen::Matrix< double, 3, 1 > & kv, const Eigen::Matrix< int, 3, 1 > & kvID) const override |
| void | **[SolidSolutionCorrelationReader](structmodel_1_1_m_d_solid_solution_noise#function-solidsolutioncorrelationreader)**(const [std::string](triangle_8cpp#variable-string) & correlationFile, [REAL_SCALAR](structmodel_1_1_m_d_solid_solution_noise#typedef-real-scalar) * Rr, const int & NR) |
| [GridSizeType](structmodel_1_1_m_d_solid_solution_noise#typedef-gridsizetype) | **[readVTKfileDimension](structmodel_1_1_m_d_solid_solution_noise#function-readvtkfiledimension)**(const char * fname) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [COMPLEX](structmodel_1_1_m_d_solid_solution_noise#typedef-complex) * | **[Rk_xz](structmodel_1_1_m_d_solid_solution_noise#variable-rk-xz)**  |
| [COMPLEX](structmodel_1_1_m_d_solid_solution_noise#typedef-complex) * | **[Rk_yz](structmodel_1_1_m_d_solid_solution_noise#variable-rk-yz)**  |
| const [REAL_SCALAR](structmodel_1_1_m_d_solid_solution_noise#typedef-real-scalar) | **[a_cai](structmodel_1_1_m_d_solid_solution_noise#variable-a-cai)**  |
| [REAL_SCALAR](structmodel_1_1_m_d_solid_solution_noise#typedef-real-scalar) | **[eNormFactor](structmodel_1_1_m_d_solid_solution_noise#variable-enormfactor)**  |
| [REAL_SCALAR](structmodel_1_1_m_d_solid_solution_noise#typedef-real-scalar) | **[fftScaleFactor](structmodel_1_1_m_d_solid_solution_noise#variable-fftscalefactor)**  |

## Additional inherited members

**Public Functions inherited from [model::GlidePlaneNoiseBase< 2 >](structmodel_1_1_glide_plane_noise_base)**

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

**Public Attributes inherited from [model::GlidePlaneNoiseBase< 2 >](structmodel_1_1_glide_plane_noise_base)**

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

**Public Attributes inherited from [model::UniformPeriodicGrid< 2 >](structmodel_1_1_uniform_periodic_grid)**

|                | Name           |
| -------------- | -------------- |
| const [ArrayDimI](structmodel_1_1_uniform_periodic_grid#typedef-arraydimi) | **[gridSize](structmodel_1_1_uniform_periodic_grid#variable-gridsize)**  |
| const [ArrayDimD](structmodel_1_1_uniform_periodic_grid#typedef-arraydimd) | **[gridSpacing](structmodel_1_1_uniform_periodic_grid#variable-gridspacing)**  |


## Public Types Documentation

### typedef REAL_SCALAR

```cpp
typedef NoiseTraits<2>::REAL_SCALAR model::MDSolidSolutionNoise::REAL_SCALAR;
```


### typedef COMPLEX

```cpp
typedef NoiseTraits<2>::COMPLEX model::MDSolidSolutionNoise::COMPLEX;
```


### typedef GridSizeType

```cpp
typedef NoiseTraits<2>::GridSizeType model::MDSolidSolutionNoise::GridSizeType;
```


### typedef GridSpacingType

```cpp
typedef NoiseTraitsBase::GridSpacingType model::MDSolidSolutionNoise::GridSpacingType;
```


### typedef NoiseType

```cpp
typedef NoiseTraits<2>::NoiseType model::MDSolidSolutionNoise::NoiseType;
```


### typedef NoiseContainerType

```cpp
typedef NoiseTraits<2>::NoiseContainerType model::MDSolidSolutionNoise::NoiseContainerType;
```


## Public Functions Documentation

### function MDSolidSolutionNoise

```cpp
MDSolidSolutionNoise(
    const PolycrystallineMaterialBase & mat,
    const std::string & tag,
    const std::string & correlationFile_xz,
    const std::string & correlationFile_yz,
    const int & seed,
    const GridSizeType & gridSize,
    const GridSpacingType & gridSpacing,
    const Eigen::Matrix< double, 2, 2 > & latticeBasis,
    const double & a_Cai_in
)
```


### function kCorrelations

```cpp
virtual std::array< COMPLEX, 2 > kCorrelations(
    const Eigen::Matrix< double, 3, 1 > & kv,
    const Eigen::Matrix< int, 3, 1 > & kvID
) const override
```


**Reimplements**: [model::GlidePlaneNoiseBase::kCorrelations](structmodel_1_1_glide_plane_noise_base#function-kcorrelations)


### function SolidSolutionCorrelationReader

```cpp
static void SolidSolutionCorrelationReader(
    const std::string & correlationFile,
    REAL_SCALAR * Rr,
    const int & NR
)
```


### function readVTKfileDimension

```cpp
static GridSizeType readVTKfileDimension(
    const char * fname
)
```


## Public Attributes Documentation

### variable Rk_xz

```cpp
COMPLEX * Rk_xz;
```


### variable Rk_yz

```cpp
COMPLEX * Rk_yz;
```


### variable a_cai

```cpp
const REAL_SCALAR a_cai;
```


### variable eNormFactor

```cpp
REAL_SCALAR eNormFactor;
```


### variable fftScaleFactor

```cpp
REAL_SCALAR fftScaleFactor;
```


-------------------------------

Updated on 2026-08-20 at 20:47:03 +0000
