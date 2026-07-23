---
title: model::CircularCrackIndividualSpecification

---

# model::CircularCrackIndividualSpecification






`#include <CircularCrackIndividualSpecification.h>`

Inherits from [model::MicrostructureSpecificationBase](Classes/structmodel_1_1_microstructure_specification_base.md), [model::StaticID< MicrostructureSpecificationBase >](Classes/classmodel_1_1_static_i_d.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, 3, 1 > | **[VectorDim](Classes/structmodel_1_1_circular_crack_individual_specification.md#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[CircularCrackIndividualSpecification](Classes/structmodel_1_1_circular_crack_individual_specification.md#function-circularcrackindividualspecification)**() |
| | **[CircularCrackIndividualSpecification](Classes/structmodel_1_1_circular_crack_individual_specification.md#function-circularcrackindividualspecification)**(const [std::string](Files/triangle_8cpp.md#variable-string) & fileName) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< double > | **[radii](Classes/structmodel_1_1_circular_crack_individual_specification.md#variable-radii)**  |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< int > | **[nodesNumbers](Classes/structmodel_1_1_circular_crack_individual_specification.md#variable-nodesnumbers)**  |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< double > | **[meshSizes](Classes/structmodel_1_1_circular_crack_individual_specification.md#variable-meshsizes)**  |
| Eigen::Matrix< double, Eigen::Dynamic, 3 > | **[centers](Classes/structmodel_1_1_circular_crack_individual_specification.md#variable-centers)**  |
| Eigen::Matrix< double, Eigen::Dynamic, 3 > | **[normals](Classes/structmodel_1_1_circular_crack_individual_specification.md#variable-normals)**  |

## Additional inherited members

**Public Functions inherited from [model::MicrostructureSpecificationBase](Classes/structmodel_1_1_microstructure_specification_base.md)**

|                | Name           |
| -------------- | -------------- |
| | **[MicrostructureSpecificationBase](Classes/structmodel_1_1_microstructure_specification_base.md#function-microstructurespecificationbase)**(const [std::string](Files/triangle_8cpp.md#variable-string) & type_in, const [std::string](Files/triangle_8cpp.md#variable-string) & style_in) |
| | **[MicrostructureSpecificationBase](Classes/structmodel_1_1_microstructure_specification_base.md#function-microstructurespecificationbase)**(const [std::string](Files/triangle_8cpp.md#variable-string) & type_in, const [std::string](Files/triangle_8cpp.md#variable-string) & style_in, const [std::string](Files/triangle_8cpp.md#variable-string) & fileName) |

**Public Attributes inherited from [model::MicrostructureSpecificationBase](Classes/structmodel_1_1_microstructure_specification_base.md)**

|                | Name           |
| -------------- | -------------- |
| const [std::string](Files/triangle_8cpp.md#variable-string) | **[type](Classes/structmodel_1_1_microstructure_specification_base.md#variable-type)**  |
| const [std::string](Files/triangle_8cpp.md#variable-string) | **[style](Classes/structmodel_1_1_microstructure_specification_base.md#variable-style)**  |
| const [std::string](Files/triangle_8cpp.md#variable-string) | **[tag](Classes/structmodel_1_1_microstructure_specification_base.md#variable-tag)**  |
| const std::unique_ptr< [TextFileParser](Classes/classmodel_1_1_text_file_parser.md) > | **[parser](Classes/structmodel_1_1_microstructure_specification_base.md#variable-parser)**  |

**Public Functions inherited from [model::StaticID< MicrostructureSpecificationBase >](Classes/classmodel_1_1_static_i_d.md)**

|                | Name           |
| -------------- | -------------- |
| | **[StaticID](Classes/classmodel_1_1_static_i_d.md#function-staticid)**() |
| | **[StaticID](Classes/classmodel_1_1_static_i_d.md#function-staticid)**(const [StaticID](Classes/classmodel_1_1_static_i_d.md) & ) |
| size_t | **[nextID](Classes/classmodel_1_1_static_i_d.md#function-nextid)**() |
| size_t & | **[get_count](Classes/classmodel_1_1_static_i_d.md#function-get-count)**() |
| void | **[set_count](Classes/classmodel_1_1_static_i_d.md#function-set-count)**(const size_t & newCount) |
| void | **[force_count](Classes/classmodel_1_1_static_i_d.md#function-force-count)**(const size_t & newCount) |
| void | **[set_increment](Classes/classmodel_1_1_static_i_d.md#function-set-increment)**(const size_t & newIncrement) |

**Public Attributes inherited from [model::StaticID< MicrostructureSpecificationBase >](Classes/classmodel_1_1_static_i_d.md)**

|                | Name           |
| -------------- | -------------- |
| const size_t | **[sID](Classes/classmodel_1_1_static_i_d.md#variable-sid)** <br>The static ID of this.  |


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

Updated on 2026-07-23 at 17:38:51 +0000