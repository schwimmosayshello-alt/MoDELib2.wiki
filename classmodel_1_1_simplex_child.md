---
title: model::SimplexChild

---

# model::SimplexChild



 [More...](#detailed-description)


`#include <SimplexChild.h>`

Inherits from std::map< SimplexTraits< dim, order+1 >::SimplexIDType, const Simplex< dim, order+1 > *const >, std::map< SimplexTraits< dim, order >::SimplexIDType, const Simplex< dim, order > *const >

Inherited by [model::Simplex< _dim, _dim >](Classes/classmodel_1_1_simplex.md), [model::Simplex< dim, order+1 >](Classes/classmodel_1_1_simplex.md), [model::Simplex< dim, dim-1 >](Classes/classmodel_1_1_simplex.md), [model::Simplex< dim, order >](Classes/classmodel_1_1_simplex.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< dim, [order](Files/triangle_8cpp.md#variable-order) >::[SimplexType](Classes/classmodel_1_1_simplex_child.md#typedef-simplextype) | **[SimplexType](Classes/classmodel_1_1_simplex_child.md#typedef-simplextype)**  |
| typedef std::map< typename [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< dim, [order](Files/triangle_8cpp.md#variable-order) >::SimplexIDType, const [Simplex](Classes/classmodel_1_1_simplex.md)< dim, [order](Files/triangle_8cpp.md#variable-order) > *const  > | **[SiblingsContainerType](Classes/classmodel_1_1_simplex_child.md#typedef-siblingscontainertype)**  |
| typedef [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< dim, [order](Files/triangle_8cpp.md#variable-order)+1 >::[SimplexType](Classes/classmodel_1_1_simplex_child.md#typedef-simplextype) | **[ParentSimplexType](Classes/classmodel_1_1_simplex_child.md#typedef-parentsimplextype)**  |
| typedef std::map< typename [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< dim, [order](Files/triangle_8cpp.md#variable-order)+1 >::SimplexIDType, const [Simplex](Classes/classmodel_1_1_simplex.md)< dim, [order](Files/triangle_8cpp.md#variable-order)+1 > *const  > | **[ParentContainerType](Classes/classmodel_1_1_simplex_child.md#typedef-parentcontainertype)**  |
| typedef [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< dim, [order](Files/triangle_8cpp.md#variable-order)+1 >::SimplexIDType | **[ParentSimplexIDType](Classes/classmodel_1_1_simplex_child.md#typedef-parentsimplexidtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[addToParents](Classes/classmodel_1_1_simplex_child.md#function-addtoparents)**(const [ParentSimplexType](Classes/classmodel_1_1_simplex_child.md#typedef-parentsimplextype) *const pP) |
| void | **[removeFromParents](Classes/classmodel_1_1_simplex_child.md#function-removefromparents)**(const [ParentSimplexType](Classes/classmodel_1_1_simplex_child.md#typedef-parentsimplextype) *const pP) |
| [ParentContainerType](Classes/classmodel_1_1_simplex_child.md#typedef-parentcontainertype) & | **[parents](Classes/classmodel_1_1_simplex_child.md#function-parents)**() |
| const [ParentContainerType](Classes/classmodel_1_1_simplex_child.md#typedef-parentcontainertype) & | **[parents](Classes/classmodel_1_1_simplex_child.md#function-parents)**() const |
| const [SiblingsContainerType](Classes/classmodel_1_1_simplex_child.md#typedef-siblingscontainertype) & | **[siblings](Classes/classmodel_1_1_simplex_child.md#function-siblings)**() const |
| [SiblingsContainerType](Classes/classmodel_1_1_simplex_child.md#typedef-siblingscontainertype) & | **[siblings](Classes/classmodel_1_1_simplex_child.md#function-siblings)**() |
| bool | **[isBoundarySimplex](Classes/classmodel_1_1_simplex_child.md#function-isboundarysimplex)**() const |
| bool | **[isRegionBoundarySimplex](Classes/classmodel_1_1_simplex_child.md#function-isregionboundarysimplex)**() const |
| bool | **[isInRegion](Classes/classmodel_1_1_simplex_child.md#function-isinregion)**(const size_t & rID) const |
| std::set< size_t > | **[regionIDs](Classes/classmodel_1_1_simplex_child.md#function-regionids)**() const |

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


pIDthe ID of the parent [Simplex](Classes/classmodel_1_1_simplex.md)

pPthe pointer to the parent [Simplex](Classes/classmodel_1_1_simplex.md)


Adds pP to the parentContainer.


### function removeFromParents

```cpp
inline void removeFromParents(
    const ParentSimplexType *const pP
)
```


pIDthe ID of the parent [Simplex](Classes/classmodel_1_1_simplex.md)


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

Updated on 2026-07-23 at 17:38:51 +0000