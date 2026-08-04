---

![Diagram](images/structmodel_1_1_simplex_reader_3_013_01_4__inherit__graph.jpg)
title: model::SimplexReader< 3 >

---

# model::SimplexReader< 3 >






`#include <SimplexReader.h>`

Inherits from [model::SimplexReaderBase< 3 >](structmodel_1_1_simplex_reader_base), std::map< size_t, Eigen::Matrix< double, dim, 1 > >

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[read](structmodel_1_1_simplex_reader_3_013_01_4#function-read)**(const [std::string](triangle_8cpp#variable-string) & meshFileName, const Eigen::Matrix< double, 3, 3 > & A, const Eigen::Matrix< double, 3, 1 > & x0) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dim](structmodel_1_1_simplex_reader_3_013_01_4#variable-dim)**  |

## Additional inherited members

**Public Types inherited from [model::SimplexReaderBase< 3 >](structmodel_1_1_simplex_reader_base)**

|                | Name           |
| -------------- | -------------- |
| typedef std::map< size_t, Eigen::Matrix< double, dim, 1 > > | **[NodeContainerType](structmodel_1_1_simplex_reader_base#typedef-nodecontainertype)**  |
| typedef std::map< size_t, std::pair< typename [SimplexTraits](structmodel_1_1_simplex_traits)< dim, dim >::SimplexIDType, size_t > > | **[ElementContainerType](structmodel_1_1_simplex_reader_base#typedef-elementcontainertype)**  |

**Public Functions inherited from [model::SimplexReaderBase< 3 >](structmodel_1_1_simplex_reader_base)**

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

Updated on 2026-08-04 at 20:05:21 +0000
