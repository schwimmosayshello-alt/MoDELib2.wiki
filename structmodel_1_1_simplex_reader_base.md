---

![Diagram](images/structmodel_1_1_simplex_reader_base__inherit__graph.jpg)
title: model::SimplexReaderBase

---

# model::SimplexReaderBase



 [More...](#detailed-description)


`#include <SimplexReader.h>`

Inherits from std::map< size_t, Eigen::Matrix< double, dim, 1 > >, std::map< size_t, std::pair< SimplexTraits< dim, dim >::SimplexIDType, size_t > >

Inherited by [model::SimplexReader< _dim >](structmodel_1_1_simplex_reader), [model::SimplexReader< dim >](structmodel_1_1_simplex_reader)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::map< size_t, Eigen::Matrix< double, dim, 1 > > | **[NodeContainerType](structmodel_1_1_simplex_reader_base#typedef-nodecontainertype)**  |
| typedef std::map< size_t, std::pair< typename [SimplexTraits](structmodel_1_1_simplex_traits)< dim, dim >::SimplexIDType, size_t > > | **[ElementContainerType](structmodel_1_1_simplex_reader_base#typedef-elementcontainertype)**  |

## Public Functions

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

Updated on 2026-10-02 at 16:59:02 +0000
