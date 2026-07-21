---
title: model::SimplexReader

---

# model::SimplexReader



 [More...](#detailed-description)


`#include <SimplexReader.h>`

Inherits from [model::SimplexReaderBase< dim >](Classes/structmodel_1_1_simplex_reader_base.md), std::map< size_t, Eigen::Matrix< double, dim, 1 > >

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[read](Classes/structmodel_1_1_simplex_reader.md#function-read)**(const int & meshID) |

## Additional inherited members

**Public Types inherited from [model::SimplexReaderBase< dim >](Classes/structmodel_1_1_simplex_reader_base.md)**

|                | Name           |
| -------------- | -------------- |
| typedef std::map< size_t, Eigen::Matrix< double, dim, 1 > > | **[NodeContainerType](Classes/structmodel_1_1_simplex_reader_base.md#typedef-nodecontainertype)**  |
| typedef std::map< size_t, std::pair< typename [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< dim, dim >::SimplexIDType, size_t > > | **[ElementContainerType](Classes/structmodel_1_1_simplex_reader_base.md#typedef-elementcontainertype)**  |

**Public Functions inherited from [model::SimplexReaderBase< dim >](Classes/structmodel_1_1_simplex_reader_base.md)**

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


## Detailed Description

```cpp
template <int dim>
struct model::SimplexReader;
```

## Public Functions Documentation

### function read

```cpp
inline void read(
    const int & meshID
)
```


-------------------------------

Updated on 2026-07-21 at 19:07:55 +0000