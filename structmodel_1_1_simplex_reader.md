---

![Diagram](images/structmodel_1_1_simplex_reader__inherit__graph.jpg)
title: model::SimplexReader

---

# model::SimplexReader



 [More...](#detailed-description)


`#include <SimplexReader.h>`

Inherits from [model::SimplexReaderBase< dim >](structmodel_1_1_simplex_reader_base), std::map< size_t, Eigen::Matrix< double, dim, 1 > >

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[read](structmodel_1_1_simplex_reader#function-read)**(const int & meshID) |

## Additional inherited members

**Public Types inherited from [model::SimplexReaderBase< dim >](structmodel_1_1_simplex_reader_base)**

|                | Name           |
| -------------- | -------------- |
| typedef std::map< size_t, Eigen::Matrix< double, dim, 1 > > | **[NodeContainerType](structmodel_1_1_simplex_reader_base#typedef-nodecontainertype)**  |
| typedef std::map< size_t, std::pair< typename [SimplexTraits](structmodel_1_1_simplex_traits)< dim, dim >::SimplexIDType, size_t > > | **[ElementContainerType](structmodel_1_1_simplex_reader_base#typedef-elementcontainertype)**  |

**Public Functions inherited from [model::SimplexReaderBase< dim >](structmodel_1_1_simplex_reader_base)**

|                | Name           |
| -------------- | -------------- |
| const [NodeContainerType](structmodel_1_1_simplex_reader_base#typedef-nodecontainertype) & | **[nodes](structmodel_1_1_simplex_reader_base#function-nodes)**() const |
| [NodeContainerType](structmodel_1_1_simplex_reader_base#typedef-nodecontainertype) & | **[nodes](structmodel_1_1_simplex_reader_base#function-nodes)**() |
| const [ElementContainerType](structmodel_1_1_simplex_reader_base#typedef-elementcontainertype) & | **[elements](structmodel_1_1_simplex_reader_base#function-elements)**() const |
| [ElementContainerType](structmodel_1_1_simplex_reader_base#typedef-elementcontainertype) & | **[elements](structmodel_1_1_simplex_reader_base#function-elements)**() |
| void | **[clear](structmodel_1_1_simplex_reader_base#function-clear)**() |
| [SimplexReaderBase](structmodel_1_1_simplex_reader_base)< dim > & | **[simplexReader](structmodel_1_1_simplex_reader_base#function-simplexreader)**() |
| const [SimplexReaderBase](structmodel_1_1_simplex_reader_base)< dim > & | **[simplexReader](structmodel_1_1_simplex_reader_base#function-simplexreader)**() const |
| const Eigen::Matrix< double, dim, 1 > & | **[get_P0](structmodel_1_1_simplex_reader_base#function-get-p0)**(const typename [SimplexTraits](structmodel_1_1_simplex_traits)< dim, 0 >::SimplexIDType & xID) |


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

Updated on 2026-08-28 at 15:28:56 +0000
