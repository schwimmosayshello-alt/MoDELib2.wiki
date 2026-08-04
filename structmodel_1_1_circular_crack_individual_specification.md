---

![Diagram](images/structmodel_1_1_circular_crack_individual_specification__inherit__graph.jpg)
title: model::CircularCrackIndividualSpecification

---

# model::CircularCrackIndividualSpecification






`#include <CircularCrackIndividualSpecification.h>`

Inherits from [model::MicrostructureSpecificationBase](structmodel_1_1_microstructure_specification_base), [model::StaticID< MicrostructureSpecificationBase >](classmodel_1_1_static_i_d)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, 3, 1 > | **[VectorDim](structmodel_1_1_circular_crack_individual_specification#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[CircularCrackIndividualSpecification](structmodel_1_1_circular_crack_individual_specification#function-circularcrackindividualspecification)**() |
| | **[CircularCrackIndividualSpecification](structmodel_1_1_circular_crack_individual_specification#function-circularcrackindividualspecification)**(const [std::string](triangle_8cpp#variable-string) & fileName) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [std::vector](infinite_displacement_8m#function-vector)< double > | **[radii](structmodel_1_1_circular_crack_individual_specification#variable-radii)**  |
| [std::vector](infinite_displacement_8m#function-vector)< int > | **[nodesNumbers](structmodel_1_1_circular_crack_individual_specification#variable-nodesnumbers)**  |
| [std::vector](infinite_displacement_8m#function-vector)< double > | **[meshSizes](structmodel_1_1_circular_crack_individual_specification#variable-meshsizes)**  |
| Eigen::Matrix< double, Eigen::Dynamic, 3 > | **[centers](structmodel_1_1_circular_crack_individual_specification#variable-centers)**  |
| Eigen::Matrix< double, Eigen::Dynamic, 3 > | **[normals](structmodel_1_1_circular_crack_individual_specification#variable-normals)**  |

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
typedef Eigen::Matrix<double,3,1> model::CircularCrackIndividualSpecification::VectorDim;
```


## Public Functions Documentation

### function CircularCrackIndividualSpecification

```cpp
CircularCrackIndividualSpecification()
```


### function CircularCrackIndividualSpecification

```cpp
CircularCrackIndividualSpecification(
    const std::string & fileName
)
```


## Public Attributes Documentation

### variable radii

```cpp
std::vector< double > radii;
```


### variable nodesNumbers

```cpp
std::vector< int > nodesNumbers;
```


### variable meshSizes

```cpp
std::vector< double > meshSizes;
```


### variable centers

```cpp
Eigen::Matrix< double, Eigen::Dynamic, 3 > centers;
```


### variable normals

```cpp
Eigen::Matrix< double, Eigen::Dynamic, 3 > normals;
```


-------------------------------

Updated on 2026-08-04 at 20:08:53 +0000
