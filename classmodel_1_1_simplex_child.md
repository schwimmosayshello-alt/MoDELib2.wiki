---

![Diagram](images/classmodel_1_1_simplex_child__inherit__graph.jpg)
title: model::SimplexChild

---

# model::SimplexChild



 [More...](#detailed-description)


`#include <SimplexChild.h>`

Inherits from std::map< SimplexTraits< dim, order+1 >::SimplexIDType, const Simplex< dim, order+1 > *const >, std::map< SimplexTraits< dim, order >::SimplexIDType, const Simplex< dim, order > *const >

Inherited by [model::Simplex< _dim, _dim >](classmodel_1_1_simplex), [model::Simplex< dim, order+1 >](classmodel_1_1_simplex), [model::Simplex< dim, dim-1 >](classmodel_1_1_simplex), [model::Simplex< dim, order >](classmodel_1_1_simplex)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [SimplexTraits](structmodel_1_1_simplex_traits)< dim, [order](triangle_8cpp#variable-order) >::[SimplexType](classmodel_1_1_simplex_child#typedef-simplextype) | **[SimplexType](classmodel_1_1_simplex_child#typedef-simplextype)**  |
| typedef std::map< typename [SimplexTraits](structmodel_1_1_simplex_traits)< dim, [order](triangle_8cpp#variable-order) >::SimplexIDType, const [Simplex](classmodel_1_1_simplex)< dim, [order](triangle_8cpp#variable-order) > *const  > | **[SiblingsContainerType](classmodel_1_1_simplex_child#typedef-siblingscontainertype)**  |
| typedef [SimplexTraits](structmodel_1_1_simplex_traits)< dim, [order](triangle_8cpp#variable-order)+1 >::[SimplexType](classmodel_1_1_simplex_child#typedef-simplextype) | **[ParentSimplexType](classmodel_1_1_simplex_child#typedef-parentsimplextype)**  |
| typedef std::map< typename [SimplexTraits](structmodel_1_1_simplex_traits)< dim, [order](triangle_8cpp#variable-order)+1 >::SimplexIDType, const [Simplex](classmodel_1_1_simplex)< dim, [order](triangle_8cpp#variable-order)+1 > *const  > | **[ParentContainerType](classmodel_1_1_simplex_child#typedef-parentcontainertype)**  |
| typedef [SimplexTraits](structmodel_1_1_simplex_traits)< dim, [order](triangle_8cpp#variable-order)+1 >::SimplexIDType | **[ParentSimplexIDType](classmodel_1_1_simplex_child#typedef-parentsimplexidtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[addToParents](classmodel_1_1_simplex_child#function-addtoparents)**(const [ParentSimplexType](classmodel_1_1_simplex_child#typedef-parentsimplextype) *const pP) |
| void | **[removeFromParents](classmodel_1_1_simplex_child#function-removefromparents)**(const [ParentSimplexType](classmodel_1_1_simplex_child#typedef-parentsimplextype) *const pP) |
| [ParentContainerType](classmodel_1_1_simplex_child#typedef-parentcontainertype) & | **[parents](classmodel_1_1_simplex_child#function-parents)**() |
| const [ParentContainerType](classmodel_1_1_simplex_child#typedef-parentcontainertype) & | **[parents](classmodel_1_1_simplex_child#function-parents)**() const |
| const [SiblingsContainerType](classmodel_1_1_simplex_child#typedef-siblingscontainertype) & | **[siblings](classmodel_1_1_simplex_child#function-siblings)**() const |
| [SiblingsContainerType](classmodel_1_1_simplex_child#typedef-siblingscontainertype) & | **[siblings](classmodel_1_1_simplex_child#function-siblings)**() |
| bool | **[isBoundarySimplex](classmodel_1_1_simplex_child#function-isboundarysimplex)**() const |
| bool | **[isRegionBoundarySimplex](classmodel_1_1_simplex_child#function-isregionboundarysimplex)**() const |
| bool | **[isInRegion](classmodel_1_1_simplex_child#function-isinregion)**(const size_t & rID) const |
| std::set< size_t > | **[regionIDs](classmodel_1_1_simplex_child#function-regionids)**() const |

## Detailed Description

```cpp
template <short int dim,
short int order>
class model::SimplexChild;
```

## Public Types Documentation

### typedef SimplexType

```cpp
typedef SimplexTraits<dim,order>::SimplexType model::SimplexChild< dim, order >::SimplexType;
```


### typedef SiblingsContainerType

```cpp
typedef std::map<typename SimplexTraits<dim,order >::SimplexIDType,const Simplex<dim,order >* const> model::SimplexChild< dim, order >::SiblingsContainerType;
```


### typedef ParentSimplexType

```cpp
typedef SimplexTraits<dim,order+1>::SimplexType model::SimplexChild< dim, order >::ParentSimplexType;
```


### typedef ParentContainerType

```cpp
typedef std::map<typename SimplexTraits<dim,order+1>::SimplexIDType,const Simplex<dim,order+1>* const> model::SimplexChild< dim, order >::ParentContainerType;
```


### typedef ParentSimplexIDType

```cpp
typedef SimplexTraits<dim,order+1>::SimplexIDType model::SimplexChild< dim, order >::ParentSimplexIDType;
```


## Public Functions Documentation

### function addToParents

```cpp
inline void addToParents(
    const ParentSimplexType *const pP
)
```


pIDthe ID of the parent [Simplex](classmodel_1_1_simplex)

pPthe pointer to the parent [Simplex](classmodel_1_1_simplex)


Adds pP to the parentContainer.


### function removeFromParents

```cpp
inline void removeFromParents(
    const ParentSimplexType *const pP
)
```


pIDthe ID of the parent [Simplex](classmodel_1_1_simplex)


Removes pID from the parentContainer.


### function parents

```cpp
inline ParentContainerType & parents()
```


### function parents

```cpp
inline const ParentContainerType & parents() const
```


### function siblings

```cpp
inline const SiblingsContainerType & siblings() const
```


### function siblings

```cpp
inline SiblingsContainerType & siblings()
```


### function isBoundarySimplex

```cpp
inline bool isBoundarySimplex() const
```


### function isRegionBoundarySimplex

```cpp
inline bool isRegionBoundarySimplex() const
```


### function isInRegion

```cpp
inline bool isInRegion(
    const size_t & rID
) const
```


### function regionIDs

```cpp
inline std::set< size_t > regionIDs() const
```


-------------------------------

Updated on 2026-08-28 at 17:55:27 +0000
