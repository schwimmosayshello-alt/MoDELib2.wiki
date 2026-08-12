---

![Diagram](images/structmodel_1_1_frank_loops_individual_specification__inherit__graph.jpg)
title: model::FrankLoopsIndividualSpecification

---

# model::FrankLoopsIndividualSpecification






`#include <FrankLoopsIndividualSpecification.h>`

Inherits from [model::MicrostructureSpecificationBase](structmodel_1_1_microstructure_specification_base), [model::StaticID< MicrostructureSpecificationBase >](classmodel_1_1_static_i_d)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[FrankLoopsIndividualSpecification](structmodel_1_1_frank_loops_individual_specification#function-frankloopsindividualspecification)**() |
| | **[FrankLoopsIndividualSpecification](structmodel_1_1_frank_loops_individual_specification#function-frankloopsindividualspecification)**(const [std::string](triangle_8cpp#variable-string) & fileName) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [std::vector](infinite_displacement_8m#function-vector)< int > | **[planeIDs](structmodel_1_1_frank_loops_individual_specification#variable-planeids)**  |
| [std::vector](infinite_displacement_8m#function-vector)< double > | **[loopRadii](structmodel_1_1_frank_loops_individual_specification#variable-loopradii)**  |
| Eigen::Matrix< double, Eigen::Dynamic, 3 > | **[loopCenters](structmodel_1_1_frank_loops_individual_specification#variable-loopcenters)**  |
| [std::vector](infinite_displacement_8m#function-vector)< int > | **[loopSides](structmodel_1_1_frank_loops_individual_specification#variable-loopsides)**  |
| [std::vector](infinite_displacement_8m#function-vector)< int > | **[isVacancyLoop](structmodel_1_1_frank_loops_individual_specification#variable-isvacancyloop)**  |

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

### function FrankLoopsIndividualSpecification

```cpp
FrankLoopsIndividualSpecification()
```


### function FrankLoopsIndividualSpecification

```cpp
FrankLoopsIndividualSpecification(
    const std::string & fileName
)
```


## Public Attributes Documentation

### variable planeIDs

```cpp
std::vector< int > planeIDs;
```


### variable loopRadii

```cpp
std::vector< double > loopRadii;
```


### variable loopCenters

```cpp
Eigen::Matrix< double, Eigen::Dynamic, 3 > loopCenters;
```


### variable loopSides

```cpp
std::vector< int > loopSides;
```


### variable isVacancyLoop

```cpp
std::vector< int > isVacancyLoop;
```


-------------------------------

Updated on 2026-08-12 at 15:47:54 +0000
