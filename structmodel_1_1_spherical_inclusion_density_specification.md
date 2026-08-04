---

![Diagram](images/structmodel_1_1_spherical_inclusion_density_specification__inherit__graph.jpg)
title: model::SphericalInclusionDensitySpecification

---

# model::SphericalInclusionDensitySpecification






`#include <SphericalInclusionDensitySpecification.h>`

Inherits from [model::MicrostructureSpecificationBase](structmodel_1_1_microstructure_specification_base), [model::StaticID< MicrostructureSpecificationBase >](classmodel_1_1_static_i_d)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[SphericalInclusionDensitySpecification](structmodel_1_1_spherical_inclusion_density_specification#function-sphericalinclusiondensityspecification)**() |
| | **[SphericalInclusionDensitySpecification](structmodel_1_1_spherical_inclusion_density_specification#function-sphericalinclusiondensityspecification)**(const [std::string](triangle_8cpp#variable-string) & fileName) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dim](structmodel_1_1_spherical_inclusion_density_specification#variable-dim)**  |
| double | **[targetDensity](structmodel_1_1_spherical_inclusion_density_specification#variable-targetdensity)**  |
| double | **[diameterLognormalDistribution_M](structmodel_1_1_spherical_inclusion_density_specification#variable-diameterlognormaldistribution-m)**  |
| double | **[diameterLognormalDistribution_S](structmodel_1_1_spherical_inclusion_density_specification#variable-diameterlognormaldistribution-s)**  |
| double | **[diameterLognormalDistribution_A](structmodel_1_1_spherical_inclusion_density_specification#variable-diameterlognormaldistribution-a)**  |
| Eigen::Matrix< double, 1, [dim](structmodel_1_1_spherical_inclusion_density_specification#variable-dim) *[dim](structmodel_1_1_spherical_inclusion_density_specification#variable-dim) > | **[transformationEigenDistortion](structmodel_1_1_spherical_inclusion_density_specification#variable-transformationeigendistortion)**  |
| Eigen::Matrix< double, 1, [dim](structmodel_1_1_spherical_inclusion_density_specification#variable-dim) > | **[patternVector_SI](structmodel_1_1_spherical_inclusion_density_specification#variable-patternvector-si)**  |
| bool | **[allowOverlap](structmodel_1_1_spherical_inclusion_density_specification#variable-allowoverlap)**  |
| bool | **[allowOutside](structmodel_1_1_spherical_inclusion_density_specification#variable-allowoutside)**  |
| double | **[velocityReductionFactor](structmodel_1_1_spherical_inclusion_density_specification#variable-velocityreductionfactor)**  |
| int | **[phaseID](structmodel_1_1_spherical_inclusion_density_specification#variable-phaseid)**  |

## Additional inherited members

**Public Functions inherited from [model::MicrostructureSpecificationBase](structmodel_1_1_microstructure_specification_base)**

|                | Name           |
| -------------- | -------------- |
| | **[MicrostructureSpecificationBase](structmodel_1_1_microstructure_specification_base#function-microstructurespecificationbase)**(const [std::string](triangle_8cpp#variable-string) & type_in, const [std::string](triangle_8cpp#variable-string) & style_in) |
| | **[MicrostructureSpecificationBase](structmodel_1_1_microstructure_specification_base#function-microstructurespecificationbase)**(const [std::string](triangle_8cpp#variable-string) & type_in, const [std::string](triangle_8cpp#variable-string) & style_in, const [std::string](triangle_8cpp#variable-string) & fileName) |

**Public Attributes inherited from [model::MicrostructureSpecificationBase](structmodel_1_1_microstructure_specification_base)**

|                | Name           |
| -------------- | -------------- |
| const [std::string](triangle_8cpp#variable-string) | **[type](structmodel_1_1_microstructure_specification_base#variable-type)**  |
| const [std::string](triangle_8cpp#variable-string) | **[style](structmodel_1_1_microstructure_specification_base#variable-style)**  |
| const [std::string](triangle_8cpp#variable-string) | **[tag](structmodel_1_1_microstructure_specification_base#variable-tag)**  |
| const std::unique_ptr< [TextFileParser](classmodel_1_1_text_file_parser) > | **[parser](structmodel_1_1_microstructure_specification_base#variable-parser)**  |

**Public Functions inherited from [model::StaticID< MicrostructureSpecificationBase >](classmodel_1_1_static_i_d)**

|                | Name           |
| -------------- | -------------- |
| | **[StaticID](classmodel_1_1_static_i_d#function-staticid)**() |
| | **[StaticID](classmodel_1_1_static_i_d#function-staticid)**(const [StaticID](classmodel_1_1_static_i_d) & ) |
| size_t | **[nextID](classmodel_1_1_static_i_d#function-nextid)**() |
| size_t & | **[get_count](classmodel_1_1_static_i_d#function-get-count)**() |
| void | **[set_count](classmodel_1_1_static_i_d#function-set-count)**(const size_t & newCount) |
| void | **[force_count](classmodel_1_1_static_i_d#function-force-count)**(const size_t & newCount) |
| void | **[set_increment](classmodel_1_1_static_i_d#function-set-increment)**(const size_t & newIncrement) |

**Public Attributes inherited from [model::StaticID< MicrostructureSpecificationBase >](classmodel_1_1_static_i_d)**

|                | Name           |
| -------------- | -------------- |
| const size_t | **[sID](classmodel_1_1_static_i_d#variable-sid)** <br>The static ID of this.  |


## Public Functions Documentation

### function SphericalInclusionDensitySpecification

```cpp
SphericalInclusionDensitySpecification()
```


### function SphericalInclusionDensitySpecification

```cpp
SphericalInclusionDensitySpecification(
    const std::string & fileName
)
```


## Public Attributes Documentation

### variable dim

```cpp
static constexpr int dim =3;
```


### variable targetDensity

```cpp
double targetDensity;
```


### variable diameterLognormalDistribution_M

```cpp
double diameterLognormalDistribution_M;
```


### variable diameterLognormalDistribution_S

```cpp
double diameterLognormalDistribution_S;
```


### variable diameterLognormalDistribution_A

```cpp
double diameterLognormalDistribution_A;
```


### variable transformationEigenDistortion

```cpp
Eigen::Matrix< double, 1, dim *dim > transformationEigenDistortion;
```


### variable patternVector_SI

```cpp
Eigen::Matrix< double, 1, dim > patternVector_SI;
```


### variable allowOverlap

```cpp
bool allowOverlap;
```


### variable allowOutside

```cpp
bool allowOutside;
```


### variable velocityReductionFactor

```cpp
double velocityReductionFactor;
```


### variable phaseID

```cpp
int phaseID;
```


-------------------------------

Updated on 2026-08-04 at 19:20:27 +0000
