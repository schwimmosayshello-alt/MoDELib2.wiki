---

![Diagram](images/structmodel_1_1_spherical_inclusion_individual_specification__inherit__graph.jpg)
title: model::SphericalInclusionIndividualSpecification

---

# model::SphericalInclusionIndividualSpecification






`#include <SphericalInclusionIndividualSpecification.h>`

Inherits from [model::MicrostructureSpecificationBase](structmodel_1_1_microstructure_specification_base), [model::StaticID< MicrostructureSpecificationBase >](classmodel_1_1_static_i_d)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[SphericalInclusionIndividualSpecification](structmodel_1_1_spherical_inclusion_individual_specification#function-sphericalinclusionindividualspecification)**() |
| | **[SphericalInclusionIndividualSpecification](structmodel_1_1_spherical_inclusion_individual_specification#function-sphericalinclusionindividualspecification)**(const [std::string](triangle_8cpp#variable-string) & fileName) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [std::vector](infinite_displacement_8m#function-vector)< double > | **[radii_SI](structmodel_1_1_spherical_inclusion_individual_specification#variable-radii-si)**  |
| Eigen::Matrix< double, Eigen::Dynamic, 3 > | **[centers](structmodel_1_1_spherical_inclusion_individual_specification#variable-centers)**  |
| Eigen::Matrix< double, Eigen::Dynamic, 3 *3 > | **[eigenDistortions](structmodel_1_1_spherical_inclusion_individual_specification#variable-eigendistortions)**  |
| [std::vector](infinite_displacement_8m#function-vector)< double > | **[velocityReductionFactors](structmodel_1_1_spherical_inclusion_individual_specification#variable-velocityreductionfactors)**  |
| [std::vector](infinite_displacement_8m#function-vector)< int > | **[phaseIDs](structmodel_1_1_spherical_inclusion_individual_specification#variable-phaseids)**  |
| bool | **[allowOverlap](structmodel_1_1_spherical_inclusion_individual_specification#variable-allowoverlap)**  |
| bool | **[allowOutside](structmodel_1_1_spherical_inclusion_individual_specification#variable-allowoutside)**  |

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

### function SphericalInclusionIndividualSpecification

```cpp
SphericalInclusionIndividualSpecification()
```


### function SphericalInclusionIndividualSpecification

```cpp
SphericalInclusionIndividualSpecification(
    const std::string & fileName
)
```


## Public Attributes Documentation

### variable radii_SI

```cpp
std::vector< double > radii_SI;
```


### variable centers

```cpp
Eigen::Matrix< double, Eigen::Dynamic, 3 > centers;
```


### variable eigenDistortions

```cpp
Eigen::Matrix< double, Eigen::Dynamic, 3 *3 > eigenDistortions;
```


### variable velocityReductionFactors

```cpp
std::vector< double > velocityReductionFactors;
```


### variable phaseIDs

```cpp
std::vector< int > phaseIDs;
```


### variable allowOverlap

```cpp
bool allowOverlap;
```


### variable allowOutside

```cpp
bool allowOutside;
```


-------------------------------

Updated on 2026-07-29 at 15:47:13 +0000
