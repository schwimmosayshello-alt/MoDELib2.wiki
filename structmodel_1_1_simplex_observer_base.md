---
title: model::SimplexObserverBase

---

# model::SimplexObserverBase



 [More...](#detailed-description)


`#include <SimplexObserver.h>`

Inherits from std::map< SimplexTraits< dim, order >::SimplexIDType, const Simplex< dim, order > *const >

Inherited by [model::SimplexObserverRecursion< dim, dim >](Classes/structmodel_1_1_simplex_observer_recursion.md), [model::SimplexObserverRecursion< dim, order >](Classes/structmodel_1_1_simplex_observer_recursion.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< dim, [order](Files/triangle_8cpp.md#variable-order) >::[SimplexIDType](Classes/structmodel_1_1_simplex_observer_base.md#typedef-simplexidtype) | **[SimplexIDType](Classes/structmodel_1_1_simplex_observer_base.md#typedef-simplexidtype)**  |
| typedef [Simplex](Classes/classmodel_1_1_simplex.md)< dim, [order](Files/triangle_8cpp.md#variable-order) > | **[SimplexType](Classes/structmodel_1_1_simplex_observer_base.md#typedef-simplextype)**  |
| typedef std::map< typename [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< dim, [order](Files/triangle_8cpp.md#variable-order) >::[SimplexIDType](Classes/structmodel_1_1_simplex_observer_base.md#typedef-simplexidtype), const [Simplex](Classes/classmodel_1_1_simplex.md)< dim, [order](Files/triangle_8cpp.md#variable-order) > *const  > | **[SimplexMapType](Classes/structmodel_1_1_simplex_observer_base.md#typedef-simplexmaptype)**  |
| typedef SimplexMapType::const_iterator | **[const_iterator](Classes/structmodel_1_1_simplex_observer_base.md#typedef-const-iterator)**  |
| typedef SimplexMapType::iterator | **[iterator](Classes/structmodel_1_1_simplex_observer_base.md#typedef-iterator)**  |
| typedef std::shared_ptr< [SimplexType](Classes/structmodel_1_1_simplex_observer_base.md#typedef-simplextype) > | **[SharedPtrType](Classes/structmodel_1_1_simplex_observer_base.md#typedef-sharedptrtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| const [SimplexMapType](Classes/structmodel_1_1_simplex_observer_base.md#typedef-simplexmaptype) & | **[simplices](Classes/structmodel_1_1_simplex_observer_base.md#function-simplices)**() const |
| [SharedPtrType](Classes/structmodel_1_1_simplex_observer_base.md#typedef-sharedptrtype) | **[sharedSimplex](Classes/structmodel_1_1_simplex_observer_base.md#function-sharedsimplex)**([SimplicialMesh](Classes/classmodel_1_1_simplicial_mesh.md)< dim > *const mesh, const [SimplexIDType](Classes/structmodel_1_1_simplex_observer_base.md#typedef-simplexidtype) & xID) |
| const [SimplexType](Classes/structmodel_1_1_simplex_observer_base.md#typedef-simplextype) & | **[simplex](Classes/structmodel_1_1_simplex_observer_base.md#function-simplex)**(const [SimplexIDType](Classes/structmodel_1_1_simplex_observer_base.md#typedef-simplexidtype) & xID) const |
| std::array< std::shared_ptr< [Simplex](Classes/classmodel_1_1_simplex.md)< dim, [order](Files/triangle_8cpp.md#variable-order)-1 > >, [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< dim, [order](Files/triangle_8cpp.md#variable-order) >::nFaces > | **[faces](Classes/structmodel_1_1_simplex_observer_base.md#function-faces)**([SimplicialMesh](Classes/classmodel_1_1_simplicial_mesh.md)< dim > *const mesh, const [SimplexIDType](Classes/structmodel_1_1_simplex_observer_base.md#typedef-simplexidtype) & xID) |
| void | **[insertSimplex](Classes/structmodel_1_1_simplex_observer_base.md#function-insertsimplex)**(const [Simplex](Classes/classmodel_1_1_simplex.md)< dim, [order](Files/triangle_8cpp.md#variable-order) > & s) |
| void | **[removeSimplex](Classes/structmodel_1_1_simplex_observer_base.md#function-removesimplex)**(const [Simplex](Classes/classmodel_1_1_simplex.md)< dim, [order](Files/triangle_8cpp.md#variable-order) > & s) |

## Detailed Description

```cpp
template <short int dim,
short int order>
struct model::SimplexObserverBase;
```

## Public Types Documentation

### typedef SimplexIDType

```cpp
typedef SimplexTraits<dim,order>::SimplexIDType model::SimplexObserverBase< dim, order >::SimplexIDType;
```


### typedef SimplexType

```cpp
typedef Simplex<dim,order> model::SimplexObserverBase< dim, order >::SimplexType;
```


### typedef SimplexMapType

```cpp
typedef std::map<typename SimplexTraits<dim,order>::SimplexIDType, const Simplex<dim,order>* const> model::SimplexObserverBase< dim, order >::SimplexMapType;
```


### typedef const_iterator

```cpp
typedef SimplexMapType::const_iterator model::SimplexObserverBase< dim, order >::const_iterator;
```


### typedef iterator

```cpp
typedef SimplexMapType::iterator model::SimplexObserverBase< dim, order >::iterator;
```


### typedef SharedPtrType

```cpp
typedef std::shared_ptr<SimplexType> model::SimplexObserverBase< dim, order >::SharedPtrType;
```


## Public Functions Documentation

### function simplices

```cpp
inline const SimplexMapType & simplices() const
```


### function sharedSimplex

```cpp
inline SharedPtrType sharedSimplex(
    SimplicialMesh< dim > *const mesh,
    const SimplexIDType & xID
)
```


### function simplex

```cpp
inline const SimplexType & simplex(
    const SimplexIDType & xID
) const
```


### function faces

```cpp
inline std::array< std::shared_ptr< Simplex< dim, order-1 > >, SimplexTraits< dim, order >::nFaces > faces(
    SimplicialMesh< dim > *const mesh,
    const SimplexIDType & xID
)
```


### function insertSimplex

```cpp
inline void insertSimplex(
    const Simplex< dim, order > & s
)
```


### function removeSimplex

```cpp
inline void removeSimplex(
    const Simplex< dim, order > & s
)
```


-------------------------------

Updated on 2026-07-23 at 17:38:51 +0000