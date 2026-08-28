---

![Diagram](images/structmodel_1_1_stacking_fault_tetrahedra_individual_specification__inherit__graph.jpg)
title: model::StackingFaultTetrahedraIndividualSpecification

---

# model::StackingFaultTetrahedraIndividualSpecification






`#include <StackingFaultTetrahedraIndividualSpecification.h>`

Inherits from [model::MicrostructureSpecificationBase](structmodel_1_1_microstructure_specification_base), [model::StaticID< MicrostructureSpecificationBase >](classmodel_1_1_static_i_d)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[StackingFaultTetrahedraIndividualSpecification](structmodel_1_1_stacking_fault_tetrahedra_individual_specification#function-stackingfaulttetrahedraindividualspecification)**() |
| | **[StackingFaultTetrahedraIndividualSpecification](structmodel_1_1_stacking_fault_tetrahedra_individual_specification#function-stackingfaulttetrahedraindividualspecification)**(const [std::string](triangle_8cpp#variable-string) & fileName) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [std::vector](infinite_displacement_8m#function-vector)< int > | **[planeIDs](structmodel_1_1_stacking_fault_tetrahedra_individual_specification#variable-planeids)**  |
| [std::vector](infinite_displacement_8m#function-vector)< int > | **[areInverted](structmodel_1_1_stacking_fault_tetrahedra_individual_specification#variable-areinverted)**  |
| [std::vector](infinite_displacement_8m#function-vector)< double > | **[sizes](structmodel_1_1_stacking_fault_tetrahedra_individual_specification#variable-sizes)**  |
| Eigen::Matrix< double, Eigen::Dynamic, 3 > | **[basePoints](structmodel_1_1_stacking_fault_tetrahedra_individual_specification#variable-basepoints)**  |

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

### function StackingFaultTetrahedraIndividualSpecification

```cpp
StackingFaultTetrahedraIndividualSpecification()
```


### function StackingFaultTetrahedraIndividualSpecification

```cpp
StackingFaultTetrahedraIndividualSpecification(
    const std::string & fileName
)
```


## Public Attributes Documentation

### variable planeIDs

```cpp
std::vector< int > planeIDs;
```


### variable areInverted

```cpp
std::vector< int > areInverted;
```


### variable sizes

```cpp
std::vector< double > sizes;
```


### variable basePoints

```cpp
Eigen::Matrix< double, Eigen::Dynamic, 3 > basePoints;
```


-------------------------------

Updated on 2026-08-28 at 17:54:00 +0000
