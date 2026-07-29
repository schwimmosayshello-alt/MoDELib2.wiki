---

![Diagram](images/classmodel_1_1_finite_element__inherit__graph.jpg)
title: model::FiniteElement

---

# model::FiniteElement



 [More...](#detailed-description)


`#include <FiniteElement.h>`

Inherits from std::map< SimplexTraits< _ElementType::dim, _ElementType::dim >::SimplexIDType, _ElementType >, std::deque< _ElementType::NodeType >, std::map< Eigen::Matrix< double, _ElementType::dim, 1 >, _ElementType::NodeType *const, CompareVectorsByComponent< double, _ElementType::dim, float > >, std::map< size_t, std::deque< const _ElementType::NodeType * > >, std::map< size_t, const _ElementType::NodeType *const >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef _ElementType | **[ElementType](classmodel_1_1_finite_element#typedef-elementtype)**  |
| typedef [FiniteElement](classmodel_1_1_finite_element)< [ElementType](classmodel_1_1_finite_element#typedef-elementtype) > | **[FiniteElementType](classmodel_1_1_finite_element#typedef-finiteelementtype)**  |
| typedef ElementType::NodeType | **[NodeType](classmodel_1_1_finite_element#typedef-nodetype)**  |
| typedef std::deque< const [NodeType](classmodel_1_1_finite_element#typedef-nodetype) * > | **[NodeListType](classmodel_1_1_finite_element#typedef-nodelisttype)**  |
| typedef std::map< size_t, [NodeListType](classmodel_1_1_finite_element#typedef-nodelisttype) > | **[NodeListContainerType](classmodel_1_1_finite_element#typedef-nodelistcontainertype)**  |
| typedef [SimplicialMesh](classmodel_1_1_simplicial_mesh)< [dim](classmodel_1_1_finite_element#variable-dim) > | **[MeshType](classmodel_1_1_finite_element#typedef-meshtype)**  |
| typedef std::map< typename [SimplexTraits](structmodel_1_1_simplex_traits)< _ElementType::dim, _ElementType::dim >::SimplexIDType, _ElementType > | **[ElementContainerType](classmodel_1_1_finite_element#typedef-elementcontainertype)**  |
| typedef std::deque< typename _ElementType::NodeType > | **[NodeContainerType](classmodel_1_1_finite_element#typedef-nodecontainertype)**  |
| typedef std::map< Eigen::Matrix< double, _ElementType::dim, 1 >, typename _ElementType::NodeType *const, [CompareVectorsByComponent](structmodel_1_1_compare_vectors_by_component)< double, _ElementType::dim, float > > | **[NodeFinderType](classmodel_1_1_finite_element#typedef-nodefindertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[FiniteElement](classmodel_1_1_finite_element#function-finiteelement)**(const [SimplicialMesh](classmodel_1_1_simplicial_mesh)< [dim](classmodel_1_1_finite_element#variable-dim) > & m) |
| template <char name,int nComponents\> <br>[TrialFunction](classmodel_1_1_trial_function)< name, nComponents, [FiniteElementType](classmodel_1_1_finite_element#typedef-finiteelementtype) > | **[trial](classmodel_1_1_finite_element#function-trial)**() |
| const [ElementContainerType](classmodel_1_1_finite_element#typedef-elementcontainertype) & | **[elements](classmodel_1_1_finite_element#function-elements)**() const |
| size_t | **[elementSize](classmodel_1_1_finite_element#function-elementsize)**() const |
| const [NodeContainerType](classmodel_1_1_finite_element#typedef-nodecontainertype) & | **[nodes](classmodel_1_1_finite_element#function-nodes)**() const |
| size_t | **[nodeSize](classmodel_1_1_finite_element#function-nodesize)**() const |
| const [NodeType](classmodel_1_1_finite_element#typedef-nodetype) & | **[node](classmodel_1_1_finite_element#function-node)**(const size_t & n) const |
| const [NodeFinderType](classmodel_1_1_finite_element#typedef-nodefindertype) & | **[nodeFinder](classmodel_1_1_finite_element#function-nodefinder)**() const |
| const Eigen::Matrix< double, [dim](classmodel_1_1_finite_element#variable-dim), 1 > & | **[xMin](classmodel_1_1_finite_element#function-xmin)**() const |
| const double & | **[xMin](classmodel_1_1_finite_element#function-xmin)**(const int & k) const |
| const Eigen::Matrix< double, [dim](classmodel_1_1_finite_element#variable-dim), 1 > & | **[xMax](classmodel_1_1_finite_element#function-xmax)**() const |
| const double & | **[xMax](classmodel_1_1_finite_element#function-xmax)**(const int & k) const |
| const Eigen::Matrix< double, [dim](classmodel_1_1_finite_element#variable-dim), 1 > & | **[xMean](classmodel_1_1_finite_element#function-xmean)**() const |
| const double & | **[xMean](classmodel_1_1_finite_element#function-xmean)**(const int & k) const |
| template <typename BndType ,int qOrder,template< short unsigned int, size_t > class QuadratureRule\> <br>[IntegrationDomain](structmodel_1_1_integration_domain)< [FiniteElementType](classmodel_1_1_finite_element#typedef-finiteelementtype), 1, qOrder, QuadratureRule > | **[boundary](classmodel_1_1_finite_element#function-boundary)**() const |
| template <typename DomainType ,int qOrder,template< short unsigned int, size_t > class QuadratureRule\> <br>[IntegrationDomain](structmodel_1_1_integration_domain)< [FiniteElementType](classmodel_1_1_finite_element#typedef-finiteelementtype), 0, qOrder, QuadratureRule > | **[domain](classmodel_1_1_finite_element#function-domain)**() const |
| const std::map< size_t, const typename _ElementType::NodeType *const  > & | **[mesh2femIDmap](classmodel_1_1_finite_element#function-mesh2femidmap)**() const |
| std::map< size_t, const typename _ElementType::NodeType *const  > & | **[mesh2femIDmap](classmodel_1_1_finite_element#function-mesh2femidmap)**() |
| template <typename NodeSelectorType ,typename... NodeSelectorArgs\> <br>size_t | **[createNodeList](classmodel_1_1_finite_element#function-createnodelist)**(const NodeSelectorArgs &... args) |
| void | **[clearNodeLists](classmodel_1_1_finite_element#function-clearnodelists)**() |
| const [NodeListType](classmodel_1_1_finite_element#typedef-nodelisttype) & | **[nodeList](classmodel_1_1_finite_element#function-nodelist)**(const size_t & k) const |
| std::pair< bool, const [ElementType](classmodel_1_1_finite_element#typedef-elementtype) * > | **[search](classmodel_1_1_finite_element#function-search)**(const Eigen::Matrix< double, [dim](classmodel_1_1_finite_element#variable-dim), 1 > & P) const |
| std::pair< bool, const [ElementType](classmodel_1_1_finite_element#typedef-elementtype) * > | **[searchWithGuess](classmodel_1_1_finite_element#function-searchwithguess)**(const Eigen::Matrix< double, [dim](classmodel_1_1_finite_element#variable-dim), 1 > & P, const [Simplex](classmodel_1_1_simplex)< [dim](classmodel_1_1_finite_element#variable-dim), [dim](classmodel_1_1_finite_element#variable-dim) > *const guess) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[dim](classmodel_1_1_finite_element#variable-dim)**  |
| constexpr static int | **[nodesPerElement](classmodel_1_1_finite_element#variable-nodesperelement)**  |
| const [MeshType](classmodel_1_1_finite_element#typedef-meshtype) & | **[mesh](classmodel_1_1_finite_element#variable-mesh)**  |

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


s[A](class_a) const reference to a [SimplicialMesh](classmodel_1_1_simplicial_mesh) on which *this [FiniteElement](classmodel_1_1_finite_element) is constructed.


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


the number of elements in the [FiniteElement](classmodel_1_1_finite_element)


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


nthe n-th node stored in *this [FiniteElement](classmodel_1_1_finite_element)

a reference to the n-th node in *this [FiniteElement](classmodel_1_1_finite_element)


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

a pair, where: -pair.first is a boolean indicating whether the search succesfully found a [Simplex<dim,dim>](classmodel_1_1_simplex_3_01dim_00_01dim_01_4) which includes P. -pair.second is a pointer to the last [Simplex<dim,dim>](classmodel_1_1_simplex_3_01dim_00_01dim_01_4) searched.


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

a pair, where: -pair.first is a boolean indicating whether the search succesfully found a [Simplex<dim,dim>](classmodel_1_1_simplex_3_01dim_00_01dim_01_4) which includes P. -pair.second is a pointer to the last [Simplex<dim,dim>](classmodel_1_1_simplex_3_01dim_00_01dim_01_4) searched.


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

Updated on 2026-07-29 at 15:47:13 +0000
