---

![Diagram](images/structmodel_1_1_planar_loop_individual_specification__inherit__graph.jpg)
title: model::PlanarLoopIndividualSpecification

---

# model::PlanarLoopIndividualSpecification






`#include <PlanarLoopIndividualSpecification.h>`

Inherits from [model::MicrostructureSpecificationBase](structmodel_1_1_microstructure_specification_base), [model::StaticID< MicrostructureSpecificationBase >](classmodel_1_1_static_i_d)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, 3, 1 > | **[VectorDim](structmodel_1_1_planar_loop_individual_specification#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PlanarLoopIndividualSpecification](structmodel_1_1_planar_loop_individual_specification#function-planarloopindividualspecification)**() |
| | **[PlanarLoopIndividualSpecification](structmodel_1_1_planar_loop_individual_specification#function-planarloopindividualspecification)**(const [std::string](triangle_8cpp#variable-string) & fileName) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| Eigen::Matrix< double, Eigen::Dynamic, 3 > | **[loopPoints](structmodel_1_1_planar_loop_individual_specification#variable-looppoints)**  |
| [VectorDim](structmodel_1_1_planar_loop_individual_specification#typedef-vectordim) | **[burgers](structmodel_1_1_planar_loop_individual_specification#variable-burgers)**  |
| [VectorDim](structmodel_1_1_planar_loop_individual_specification#typedef-vectordim) | **[normal](structmodel_1_1_planar_loop_individual_specification#variable-normal)**  |
| bool | **[allowOutside](structmodel_1_1_planar_loop_individual_specification#variable-allowoutside)**  |
| bool | **[allowOverlap](structmodel_1_1_planar_loop_individual_specification#variable-allowoverlap)**  |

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


## Public Types Documentation

### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,3,1> model::PlanarLoopIndividualSpecification::VectorDim;
```


## Public Functions Documentation

### function PlanarLoopIndividualSpecification

```cpp
PlanarLoopIndividualSpecification()
```


### function PlanarLoopIndividualSpecification

```cpp
PlanarLoopIndividualSpecification(
    const std::string & fileName
)
```


## Public Attributes Documentation

### variable loopPoints

```cpp
Eigen::Matrix< double, Eigen::Dynamic, 3 > loopPoints;
```


### variable burgers

```cpp
VectorDim burgers;
```


### variable normal

```cpp
VectorDim normal;
```


### variable allowOutside

```cpp
bool allowOutside;
```


### variable allowOverlap

```cpp
bool allowOverlap;
```


-------------------------------

Updated on 2026-09-04 at 15:28:06 +0000
