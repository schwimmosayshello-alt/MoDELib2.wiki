---
title: model::SimplexReader< 3 >

---

# model::SimplexReader< 3 >






`#include <SimplexReader.h>`

Inherits from [model::SimplexReaderBase< 3 >](Classes/structmodel_1_1_simplex_reader_base.md), std::map< size_t, Eigen::Matrix< double, dim, 1 > >

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[read](Classes/structmodel_1_1_simplex_reader_3_013_01_4.md#function-read)**(const [std::string](Files/triangle_8cpp.md#variable-string) & meshFileName, const Eigen::Matrix< double, 3, 3 > & A, const Eigen::Matrix< double, 3, 1 > & x0) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dim](Classes/structmodel_1_1_simplex_reader_3_013_01_4.md#variable-dim)**  |

## Additional inherited members

**Public Types inherited from [model::SimplexReaderBase< 3 >](Classes/structmodel_1_1_simplex_reader_base.md)**

|                | Name           |
| -------------- | -------------- |
| typedef std::map< size_t, Eigen::Matrix< double, dim, 1 > > | **[NodeContainerType](Classes/structmodel_1_1_simplex_reader_base.md#typedef-nodecontainertype)**  |
| typedef std::map< size_t, std::pair< typename [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< dim, dim >::SimplexIDType, size_t > > | **[ElementContainerType](Classes/structmodel_1_1_simplex_reader_base.md#typedef-elementcontainertype)**  |

**Public Functions inherited from [model::SimplexReaderBase< 3 >](Classes/structmodel_1_1_simplex_reader_base.md)**

|                | Name           |
| -------------- | -------------- |
| const [NodeContainerType](Classes/structmodel_1_1_simplex_reader_base.md#typedef-nodecontainertype) & | **[nodes](Classes/structmodel_1_1_simplex_reader_base.md#function-nodes)**() const |
| [NodeContainerType](Classes/structmodel_1_1_simplex_reader_base.md#typedef-nodecontainertype) & | **[nodes](Classes/structmodel_1_1_simplex_reader_base.md#function-nodes)**() |
| const [ElementContainerType](Classes/structmodel_1_1_simplex_reader_base.md#typedef-elementcontainertype) & | **[elements](Classes/structmodel_1_1_simplex_reader_base.md#function-elements)**() const |
| [ElementContainerType](Classes/structmodel_1_1_simplex_reader_base.md#typedef-elementcontainertype) & | **[elements](Classes/structmodel_1_1_simplex_reader_base.md#function-elements)**() |
| void | **[clear](Classes/structmodel_1_1_simplex_reader_base.md#function-clear)**() |
| [SimplexReaderBase](Classes/structmodel_1_1_simplex_reader_base.md)< dim > & | **[simplexReader](Classes/structmodel_1_1_simplex_reader_base.md#function-simplexreader)**() |
| const [SimplexReaderBase](Classes/structmodel_1_1_simplex_reader_base.md)< dim > & | **[simplexReader](Classes/structmodel_1_1_simplex_reader_base.md#function-simplexreader)**() const |
| const Eigen::Matrix< double, dim, 1 > & | **[get_P0](Classes/structmodel_1_1_simplex_reader_base.md#function-get-p0)**(const typename [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< dim, 0 >::SimplexIDType & xID) |


## Public Functions Documentation

### function read

```cpp
inline void read(
    const std::string & meshFileName,
    const Eigen::Matrix< double, 3, 3 > & A,
    const Eigen::Matrix< double, 3, 1 > & x0
)
```


## Public Attributes Documentation

### variable dim

```cpp
static constexpr int dim =3;
```


-------------------------------

Updated on 2026-07-23 at 17:38:51 +0000