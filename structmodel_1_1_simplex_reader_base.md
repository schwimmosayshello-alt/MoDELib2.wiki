---
title: model::SimplexReaderBase

---

# model::SimplexReaderBase



 [More...](#detailed-description)


`#include <SimplexReader.h>`

Inherits from std::map< size_t, Eigen::Matrix< double, dim, 1 > >, std::map< size_t, std::pair< SimplexTraits< dim, dim >::SimplexIDType, size_t > >

Inherited by [model::SimplexReader< _dim >](Classes/structmodel_1_1_simplex_reader.md), [model::SimplexReader< dim >](Classes/structmodel_1_1_simplex_reader.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::map< size_t, Eigen::Matrix< double, dim, 1 > > | **[NodeContainerType](Classes/structmodel_1_1_simplex_reader_base.md#typedef-nodecontainertype)**  |
| typedef std::map< size_t, std::pair< typename [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< dim, dim >::SimplexIDType, size_t > > | **[ElementContainerType](Classes/structmodel_1_1_simplex_reader_base.md#typedef-elementcontainertype)**  |

## Public Functions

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
struct model::SimplexReaderBase;
```

## Public Types Documentation

### typedef NodeContainerType

```cpp
typedef std::map<size_t,Eigen::Matrix<double,dim,1> > model::SimplexReaderBase< dim >::NodeContainerType;
```


### typedef ElementContainerType

```cpp
typedef std::map<size_t,std::pair<typename SimplexTraits<dim,dim>::SimplexIDType,size_t> > model::SimplexReaderBase< dim >::ElementContainerType;
```


## Public Functions Documentation

### function nodes

```cpp
inline const NodeContainerType & nodes() const
```


### function nodes

```cpp
inline NodeContainerType & nodes()
```


### function elements

```cpp
inline const ElementContainerType & elements() const
```


### function elements

```cpp
inline ElementContainerType & elements()
```


### function clear

```cpp
inline void clear()
```


### function simplexReader

```cpp
inline SimplexReaderBase< dim > & simplexReader()
```


### function simplexReader

```cpp
inline const SimplexReaderBase< dim > & simplexReader() const
```


### function get_P0

```cpp
inline const Eigen::Matrix< double, dim, 1 > & get_P0(
    const typename SimplexTraits< dim, 0 >::SimplexIDType & xID
)
```


-------------------------------

Updated on 2026-07-21 at 19:07:55 +0000