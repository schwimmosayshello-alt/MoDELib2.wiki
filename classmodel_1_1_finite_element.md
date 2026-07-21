---
title: model::FiniteElement

---

# model::FiniteElement



 [More...](#detailed-description)


`#include <FiniteElement.h>`

Inherits from std::map< SimplexTraits< _ElementType::dim, _ElementType::dim >::SimplexIDType, _ElementType >, std::deque< _ElementType::NodeType >, std::map< Eigen::Matrix< double, _ElementType::dim, 1 >, _ElementType::NodeType *const, CompareVectorsByComponent< double, _ElementType::dim, float > >, std::map< size_t, std::deque< const _ElementType::NodeType * > >, std::map< size_t, const _ElementType::NodeType *const >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef _ElementType | **[ElementType](Classes/classmodel_1_1_finite_element.md#typedef-elementtype)**  |
| typedef [FiniteElement](Classes/classmodel_1_1_finite_element.md)< [ElementType](Classes/classmodel_1_1_finite_element.md#typedef-elementtype) > | **[FiniteElementType](Classes/classmodel_1_1_finite_element.md#typedef-finiteelementtype)**  |
| typedef ElementType::NodeType | **[NodeType](Classes/classmodel_1_1_finite_element.md#typedef-nodetype)**  |
| typedef std::deque< const [NodeType](Classes/classmodel_1_1_finite_element.md#typedef-nodetype) * > | **[NodeListType](Classes/classmodel_1_1_finite_element.md#typedef-nodelisttype)**  |
| typedef std::map< size_t, [NodeListType](Classes/classmodel_1_1_finite_element.md#typedef-nodelisttype) > | **[NodeListContainerType](Classes/classmodel_1_1_finite_element.md#typedef-nodelistcontainertype)**  |
| typedef [SimplicialMesh](Classes/classmodel_1_1_simplicial_mesh.md)< [dim](Classes/classmodel_1_1_finite_element.md#variable-dim) > | **[MeshType](Classes/classmodel_1_1_finite_element.md#typedef-meshtype)**  |
| typedef std::map< typename [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< _ElementType::dim, _ElementType::dim >::SimplexIDType, _ElementType > | **[ElementContainerType](Classes/classmodel_1_1_finite_element.md#typedef-elementcontainertype)**  |
| typedef std::deque< typename _ElementType::NodeType > | **[NodeContainerType](Classes/classmodel_1_1_finite_element.md#typedef-nodecontainertype)**  |
| typedef std::map< Eigen::Matrix< double, _ElementType::dim, 1 >, typename _ElementType::NodeType *const, [CompareVectorsByComponent](Classes/structmodel_1_1_compare_vectors_by_component.md)< double, _ElementType::dim, float > > | **[NodeFinderType](Classes/classmodel_1_1_finite_element.md#typedef-nodefindertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[FiniteElement](Classes/classmodel_1_1_finite_element.md#function-finiteelement)**(const [SimplicialMesh](Classes/classmodel_1_1_simplicial_mesh.md)< [dim](Classes/classmodel_1_1_finite_element.md#variable-dim) > & m) |
| template <char name,int nComponents\> <br>[TrialFunction](Classes/classmodel_1_1_trial_function.md)< name, nComponents, [FiniteElementType](Classes/classmodel_1_1_finite_element.md#typedef-finiteelementtype) > | **[trial](Classes/classmodel_1_1_finite_element.md#function-trial)**() |
| const [ElementContainerType](Classes/classmodel_1_1_finite_element.md#typedef-elementcontainertype) & | **[elements](Classes/classmodel_1_1_finite_element.md#function-elements)**() const |
| size_t | **[elementSize](Classes/classmodel_1_1_finite_element.md#function-elementsize)**() const |
| const [NodeContainerType](Classes/classmodel_1_1_finite_element.md#typedef-nodecontainertype) & | **[nodes](Classes/classmodel_1_1_finite_element.md#function-nodes)**() const |
| size_t | **[nodeSize](Classes/classmodel_1_1_finite_element.md#function-nodesize)**() const |
| const [NodeType](Classes/classmodel_1_1_finite_element.md#typedef-nodetype) & | **[node](Classes/classmodel_1_1_finite_element.md#function-node)**(const size_t & n) const |
| const [NodeFinderType](Classes/classmodel_1_1_finite_element.md#typedef-nodefindertype) & | **[nodeFinder](Classes/classmodel_1_1_finite_element.md#function-nodefinder)**() const |
| const Eigen::Matrix< double, [dim](Classes/classmodel_1_1_finite_element.md#variable-dim), 1 > & | **[xMin](Classes/classmodel_1_1_finite_element.md#function-xmin)**() const |
| const double & | **[xMin](Classes/classmodel_1_1_finite_element.md#function-xmin)**(const int & k) const |
| const Eigen::Matrix< double, [dim](Classes/classmodel_1_1_finite_element.md#variable-dim), 1 > & | **[xMax](Classes/classmodel_1_1_finite_element.md#function-xmax)**() const |
| const double & | **[xMax](Classes/classmodel_1_1_finite_element.md#function-xmax)**(const int & k) const |
| const Eigen::Matrix< double, [dim](Classes/classmodel_1_1_finite_element.md#variable-dim), 1 > & | **[xMean](Classes/classmodel_1_1_finite_element.md#function-xmean)**() const |
| const double & | **[xMean](Classes/classmodel_1_1_finite_element.md#function-xmean)**(const int & k) const |
| template <typename BndType ,int qOrder,template< short unsigned int, size_t > class QuadratureRule\> <br>[IntegrationDomain](Classes/structmodel_1_1_integration_domain.md)< [FiniteElementType](Classes/classmodel_1_1_finite_element.md#typedef-finiteelementtype), 1, qOrder, QuadratureRule > | **[boundary](Classes/classmodel_1_1_finite_element.md#function-boundary)**() const |
| template <typename DomainType ,int qOrder,template< short unsigned int, size_t > class QuadratureRule\> <br>[IntegrationDomain](Classes/structmodel_1_1_integration_domain.md)< [FiniteElementType](Classes/classmodel_1_1_finite_element.md#typedef-finiteelementtype), 0, qOrder, QuadratureRule > | **[domain](Classes/classmodel_1_1_finite_element.md#function-domain)**() const |
| const std::map< size_t, const typename _ElementType::NodeType *const  > & | **[mesh2femIDmap](Classes/classmodel_1_1_finite_element.md#function-mesh2femidmap)**() const |
| std::map< size_t, const typename _ElementType::NodeType *const  > & | **[mesh2femIDmap](Classes/classmodel_1_1_finite_element.md#function-mesh2femidmap)**() |
| template <typename NodeSelectorType ,typename... NodeSelectorArgs\> <br>size_t | **[createNodeList](Classes/classmodel_1_1_finite_element.md#function-createnodelist)**(const NodeSelectorArgs &... args) |
| void | **[clearNodeLists](Classes/classmodel_1_1_finite_element.md#function-clearnodelists)**() |
| const [NodeListType](Classes/classmodel_1_1_finite_element.md#typedef-nodelisttype) & | **[nodeList](Classes/classmodel_1_1_finite_element.md#function-nodelist)**(const size_t & k) const |
| std::pair< bool, const [ElementType](Classes/classmodel_1_1_finite_element.md#typedef-elementtype) * > | **[search](Classes/classmodel_1_1_finite_element.md#function-search)**(const Eigen::Matrix< double, [dim](Classes/classmodel_1_1_finite_element.md#variable-dim), 1 > & P) const |
| std::pair< bool, const [ElementType](Classes/classmodel_1_1_finite_element.md#typedef-elementtype) * > | **[searchWithGuess](Classes/classmodel_1_1_finite_element.md#function-searchwithguess)**(const Eigen::Matrix< double, [dim](Classes/classmodel_1_1_finite_element.md#variable-dim), 1 > & P, const [Simplex](Classes/classmodel_1_1_simplex.md)< [dim](Classes/classmodel_1_1_finite_element.md#variable-dim), [dim](Classes/classmodel_1_1_finite_element.md#variable-dim) > *const guess) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[dim](Classes/classmodel_1_1_finite_element.md#variable-dim)**  |
| constexpr static int | **[nodesPerElement](Classes/classmodel_1_1_finite_element.md#variable-nodesperelement)**  |
| const [MeshType](Classes/classmodel_1_1_finite_element.md#typedef-meshtype) & | **[mesh](Classes/classmodel_1_1_finite_element.md#variable-mesh)**  |

## Detailed Description

```cpp
template <typename _ElementType >
class model::FiniteElement;
```

## Public Types Documentation

### typedef ElementType

```cpp
typedef _ElementType model::FiniteElement< _ElementType >::ElementType;
```


### typedef FiniteElementType

```cpp
typedef FiniteElement<ElementType> model::FiniteElement< _ElementType >::FiniteElementType;
```


### typedef NodeType

```cpp
typedef ElementType::NodeType model::FiniteElement< _ElementType >::NodeType;
```


### typedef NodeListType

```cpp
typedef std::deque<const NodeType*> model::FiniteElement< _ElementType >::NodeListType;
```


### typedef NodeListContainerType

```cpp
typedef std::map<size_t,NodeListType> model::FiniteElement< _ElementType >::NodeListContainerType;
```


### typedef MeshType

```cpp
typedef SimplicialMesh<dim> model::FiniteElement< _ElementType >::MeshType;
```


### typedef ElementContainerType

```cpp
typedef std::map<typename SimplexTraits<_ElementType::dim,_ElementType::dim>::SimplexIDType, _ElementType> model::FiniteElement< _ElementType >::ElementContainerType;
```


### typedef NodeContainerType

```cpp
typedef std::deque<typename _ElementType::NodeType> model::FiniteElement< _ElementType >::NodeContainerType;
```


### typedef NodeFinderType

```cpp
typedef std::map<Eigen::Matrix<double,_ElementType::dim,1>, typename _ElementType::NodeType* const, CompareVectorsByComponent<double,_ElementType::dim,float> > model::FiniteElement< _ElementType >::NodeFinderType;
```


## Public Functions Documentation

### function FiniteElement

```cpp
inline FiniteElement(
    const SimplicialMesh< dim > & m
)
```


s[A](Classes/class_a.md) const reference to a [SimplicialMesh](Classes/classmodel_1_1_simplicial_mesh.md) on which *this [FiniteElement](Classes/classmodel_1_1_finite_element.md) is constructed.


### function trial

```cpp
template <char name,
int nComponents>
inline TrialFunction< name, nComponents, FiniteElementType > trial()
```


### function elements

```cpp
inline const ElementContainerType & elements() const
```


### function elementSize

```cpp
inline size_t elementSize() const
```


the number of elements in the [FiniteElement](Classes/classmodel_1_1_finite_element.md)


### function nodes

```cpp
inline const NodeContainerType & nodes() const
```


### function nodeSize

```cpp
inline size_t nodeSize() const
```


### function node

```cpp
inline const NodeType & node(
    const size_t & n
) const
```


nthe n-th node stored in *this [FiniteElement](Classes/classmodel_1_1_finite_element.md)

a reference to the n-th node in *this [FiniteElement](Classes/classmodel_1_1_finite_element.md)


### function nodeFinder

```cpp
inline const NodeFinderType & nodeFinder() const
```


### function xMin

```cpp
inline const Eigen::Matrix< double, dim, 1 > & xMin() const
```


### function xMin

```cpp
inline const double & xMin(
    const int & k
) const
```


### function xMax

```cpp
inline const Eigen::Matrix< double, dim, 1 > & xMax() const
```


### function xMax

```cpp
inline const double & xMax(
    const int & k
) const
```


### function xMean

```cpp
inline const Eigen::Matrix< double, dim, 1 > & xMean() const
```


### function xMean

```cpp
inline const double & xMean(
    const int & k
) const
```


### function boundary

```cpp
template <typename BndType ,
int qOrder,
template< short unsigned int, size_t > class QuadratureRule>
inline IntegrationDomain< FiniteElementType, 1, qOrder, QuadratureRule > boundary() const
```


### function domain

```cpp
template <typename DomainType ,
int qOrder,
template< short unsigned int, size_t > class QuadratureRule>
inline IntegrationDomain< FiniteElementType, 0, qOrder, QuadratureRule > domain() const
```


### function mesh2femIDmap

```cpp
inline const std::map< size_t, const typename _ElementType::NodeType *const  > & mesh2femIDmap() const
```


### function mesh2femIDmap

```cpp
inline std::map< size_t, const typename _ElementType::NodeType *const  > & mesh2femIDmap()
```


### function createNodeList

```cpp
template <typename NodeSelectorType ,
typename... NodeSelectorArgs>
inline size_t createNodeList(
    const NodeSelectorArgs &... args
)
```


### function clearNodeLists

```cpp
inline void clearNodeLists()
```


### function nodeList

```cpp
inline const NodeListType & nodeList(
    const size_t & k
) const
```


### function search

```cpp
inline std::pair< bool, const ElementType * > search(
    const Eigen::Matrix< double, dim, 1 > & P
) const
```


Pposition to search for 

a pair, where: -pair.first is a boolean indicating whether the search succesfully found a [Simplex<dim,dim>](Classes/classmodel_1_1_simplex_3_01dim_00_01dim_01_4.md) which includes P. -pair.second is a pointer to the last [Simplex<dim,dim>](Classes/classmodel_1_1_simplex_3_01dim_00_01dim_01_4.md) searched.


By default the search starts at this->begin()->second


### function searchWithGuess

```cpp
inline std::pair< bool, const ElementType * > searchWithGuess(
    const Eigen::Matrix< double, dim, 1 > & P,
    const Simplex< dim, dim > *const guess
) const
```


Pposition to search for 

guessSimplex* where the search starts 

a pair, where: -pair.first is a boolean indicating whether the search succesfully found a [Simplex<dim,dim>](Classes/classmodel_1_1_simplex_3_01dim_00_01dim_01_4.md) which includes P. -pair.second is a pointer to the last [Simplex<dim,dim>](Classes/classmodel_1_1_simplex_3_01dim_00_01dim_01_4.md) searched.


## Public Attributes Documentation

### variable dim

```cpp
static constexpr static int dim =ElementType::dim;
```


### variable nodesPerElement

```cpp
static constexpr static int nodesPerElement =ElementType::nodesPerElement;
```


### variable mesh

```cpp
const MeshType & mesh;
```


-------------------------------

Updated on 2026-07-21 at 19:11:21 +0000