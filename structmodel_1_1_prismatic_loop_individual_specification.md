---

![Diagram](images/structmodel_1_1_prismatic_loop_individual_specification__inherit__graph.jpg)
title: model::PrismaticLoopIndividualSpecification

---

# model::PrismaticLoopIndividualSpecification






`#include <PrismaticLoopIndividualSpecification.h>`

Inherits from [model::MicrostructureSpecificationBase](structmodel_1_1_microstructure_specification_base), [model::StaticID< MicrostructureSpecificationBase >](classmodel_1_1_static_i_d)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PrismaticLoopIndividualSpecification](structmodel_1_1_prismatic_loop_individual_specification#function-prismaticloopindividualspecification)**() |
| | **[PrismaticLoopIndividualSpecification](structmodel_1_1_prismatic_loop_individual_specification#function-prismaticloopindividualspecification)**(const [std::string](triangle_8cpp#variable-string) & fileName) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [std::vector](infinite_displacement_8m#function-vector)< int > | **[slipSystemIDs](structmodel_1_1_prismatic_loop_individual_specification#variable-slipsystemids)**  |
| [std::vector](infinite_displacement_8m#function-vector)< double > | **[loopRadii](structmodel_1_1_prismatic_loop_individual_specification#variable-loopradii)**  |
| Eigen::Matrix< double, Eigen::Dynamic, 3 > | **[loopCenters](structmodel_1_1_prismatic_loop_individual_specification#variable-loopcenters)**  |
| [std::vector](infinite_displacement_8m#function-vector)< double > | **[glideSteps](structmodel_1_1_prismatic_loop_individual_specification#variable-glidesteps)**  |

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

### function PrismaticLoopIndividualSpecification

```cpp
PrismaticLoopIndividualSpecification()
```


### function PrismaticLoopIndividualSpecification

```cpp
PrismaticLoopIndividualSpecification(
    const std::string & fileName
)
```


## Public Attributes Documentation

### variable slipSystemIDs

```cpp
std::vector< int > slipSystemIDs;
```


### variable loopRadii

```cpp
std::vector< double > loopRadii;
```


### variable loopCenters

```cpp
Eigen::Matrix< double, Eigen::Dynamic, 3 > loopCenters;
```


### variable glideSteps

```cpp
std::vector< double > glideSteps;
```


-------------------------------

Updated on 2026-07-29 at 15:38:56 +0000
