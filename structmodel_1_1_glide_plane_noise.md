---

![Diagram](images/structmodel_1_1_glide_plane_noise__inherit__graph.jpg)
title: model::GlidePlaneNoise

---

# model::GlidePlaneNoise






`#include <GlidePlaneNoise.h>`

Inherits from std::map< std::string, std::shared_ptr< GlidePlaneNoiseBase< 2 > > >, std::map< std::string, std::shared_ptr< GlidePlaneNoiseBase< 1 > > >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, 3, 1 > | **[VectorDim](structmodel_1_1_glide_plane_noise#typedef-vectordim)**  |
| typedef [NoiseTraitsBase::GridSizeType](structmodel_1_1_noise_traits_base#typedef-gridsizetype) | **[GridSizeType](structmodel_1_1_glide_plane_noise#typedef-gridsizetype)**  |
| typedef std::map< [std::string](triangle_8cpp#variable-string), std::shared_ptr< [GlidePlaneNoiseBase](structmodel_1_1_glide_plane_noise_base)< 2 > > > | **[SolidSolutionNoiseContainer](structmodel_1_1_glide_plane_noise#typedef-solidsolutionnoisecontainer)**  |
| typedef std::map< [std::string](triangle_8cpp#variable-string), std::shared_ptr< [GlidePlaneNoiseBase](structmodel_1_1_glide_plane_noise_base)< 1 > > > | **[StackingFaultNoiseContainer](structmodel_1_1_glide_plane_noise#typedef-stackingfaultnoisecontainer)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[GlidePlaneNoise](structmodel_1_1_glide_plane_noise#function-glideplanenoise)**(const [PolycrystallineMaterialBase](structmodel_1_1_polycrystalline_material_base) & mat) |
| std::tuple< double, double, double > | **[gridInterp](structmodel_1_1_glide_plane_noise#function-gridinterp)**(const Eigen::Matrix< double, 2, 1 > & localPos) const |
| std::tuple< double, double, double > | **[gridVal](structmodel_1_1_glide_plane_noise#function-gridval)**(const Eigen::Array< int, 2, 1 > & idx) const |
| const [SolidSolutionNoiseContainer](structmodel_1_1_glide_plane_noise#typedef-solidsolutionnoisecontainer) & | **[solidSolutionNoise](structmodel_1_1_glide_plane_noise#function-solidsolutionnoise)**() const |
| [SolidSolutionNoiseContainer](structmodel_1_1_glide_plane_noise#typedef-solidsolutionnoisecontainer) & | **[solidSolutionNoise](structmodel_1_1_glide_plane_noise#function-solidsolutionnoise)**() |
| const [StackingFaultNoiseContainer](structmodel_1_1_glide_plane_noise#typedef-stackingfaultnoisecontainer) & | **[stackingFaultNoise](structmodel_1_1_glide_plane_noise#function-stackingfaultnoise)**() const |
| [StackingFaultNoiseContainer](structmodel_1_1_glide_plane_noise#typedef-stackingfaultnoisecontainer) & | **[stackingFaultNoise](structmodel_1_1_glide_plane_noise#function-stackingfaultnoise)**() |

## Public Types Documentation

### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,3,1> model::GlidePlaneNoise::VectorDim;
```


### typedef GridSizeType

```cpp
typedef NoiseTraitsBase::GridSizeType model::GlidePlaneNoise::GridSizeType;
```


### typedef SolidSolutionNoiseContainer

```cpp
typedef std::map<std::string,std::shared_ptr<GlidePlaneNoiseBase<2> > > model::GlidePlaneNoise::SolidSolutionNoiseContainer;
```


### typedef StackingFaultNoiseContainer

```cpp
typedef std::map<std::string,std::shared_ptr<GlidePlaneNoiseBase<1> > > model::GlidePlaneNoise::StackingFaultNoiseContainer;
```


## Public Functions Documentation

### function GlidePlaneNoise

```cpp
GlidePlaneNoise(
    const PolycrystallineMaterialBase & mat
)
```


### function gridInterp

```cpp
std::tuple< double, double, double > gridInterp(
    const Eigen::Matrix< double, 2, 1 > & localPos
) const
```


### function gridVal

```cpp
std::tuple< double, double, double > gridVal(
    const Eigen::Array< int, 2, 1 > & idx
) const
```


### function solidSolutionNoise

```cpp
const SolidSolutionNoiseContainer & solidSolutionNoise() const
```


### function solidSolutionNoise

```cpp
SolidSolutionNoiseContainer & solidSolutionNoise()
```


### function stackingFaultNoise

```cpp
const StackingFaultNoiseContainer & stackingFaultNoise() const
```


### function stackingFaultNoise

```cpp
StackingFaultNoiseContainer & stackingFaultNoise()
```


-------------------------------

Updated on 2026-08-04 at 20:08:53 +0000
