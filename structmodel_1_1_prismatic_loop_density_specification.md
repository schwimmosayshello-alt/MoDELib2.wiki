---

![Diagram](images/structmodel_1_1_prismatic_loop_density_specification__inherit__graph.jpg)
title: model::PrismaticLoopDensitySpecification

---

# model::PrismaticLoopDensitySpecification






`#include <PrismaticLoopDensitySpecification.h>`

Inherits from [model::MicrostructureSpecificationBase](structmodel_1_1_microstructure_specification_base), [model::StaticID< MicrostructureSpecificationBase >](classmodel_1_1_static_i_d)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PrismaticLoopDensitySpecification](structmodel_1_1_prismatic_loop_density_specification#function-prismaticloopdensityspecification)**() |
| | **[PrismaticLoopDensitySpecification](structmodel_1_1_prismatic_loop_density_specification#function-prismaticloopdensityspecification)**(const [std::string](triangle_8cpp#variable-string) & fileName) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| double | **[targetDensity](structmodel_1_1_prismatic_loop_density_specification#variable-targetdensity)**  |
| double | **[radiusDistributionMean](structmodel_1_1_prismatic_loop_density_specification#variable-radiusdistributionmean)**  |
| double | **[radiusDistributionStd](structmodel_1_1_prismatic_loop_density_specification#variable-radiusdistributionstd)**  |
| [std::vector](infinite_displacement_8m#function-vector)< int > | **[allowedGrainIDs](structmodel_1_1_prismatic_loop_density_specification#variable-allowedgrainids)**  |
| [std::vector](infinite_displacement_8m#function-vector)< int > | **[allowedSlipSystemIDs](structmodel_1_1_prismatic_loop_density_specification#variable-allowedslipsystemids)**  |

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

### function PrismaticLoopDensitySpecification

```cpp
PrismaticLoopDensitySpecification()
```


### function PrismaticLoopDensitySpecification

```cpp
PrismaticLoopDensitySpecification(
    const std::string & fileName
)
```


## Public Attributes Documentation

### variable targetDensity

```cpp
double targetDensity;
```


### variable radiusDistributionMean

```cpp
double radiusDistributionMean;
```


### variable radiusDistributionStd

```cpp
double radiusDistributionStd;
```


### variable allowedGrainIDs

```cpp
std::vector< int > allowedGrainIDs;
```


### variable allowedSlipSystemIDs

```cpp
std::vector< int > allowedSlipSystemIDs;
```


-------------------------------

Updated on 2026-08-28 at 15:28:56 +0000
