---
title: model::SimplexObserver

---

# model::SimplexObserver



 [More...](#detailed-description)


`#include <SimplexObserver.h>`

Inherits from [model::SimplexObserverRecursion< dim, dim >](Classes/structmodel_1_1_simplex_observer_recursion.md), [model::SimplexObserverBase< dim, order >](Classes/structmodel_1_1_simplex_observer_base.md), std::map< SimplexTraits< dim, order >::SimplexIDType, const Simplex< dim, order > *const >

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <short int o\> <br>[SimplexObserverBase](Classes/structmodel_1_1_simplex_observer_base.md)< dim, o > & | **[observer](Classes/structmodel_1_1_simplex_observer.md#function-observer)**() |
| template <short int o\> <br>const [SimplexObserverBase](Classes/structmodel_1_1_simplex_observer_base.md)< dim, o > & | **[observer](Classes/structmodel_1_1_simplex_observer.md#function-observer)**() const |
| void | **[info](Classes/structmodel_1_1_simplex_observer.md#function-info)**() const |

## Additional inherited members

**Public Types inherited from [model::SimplexObserverBase< dim, order >](Classes/structmodel_1_1_simplex_observer_base.md)**

|                | Name           |
| -------------- | -------------- |
| typedef [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< dim, [order](Files/triangle_8cpp.md#variable-order) >::[SimplexIDType](Classes/structmodel_1_1_simplex_observer_base.md#typedef-simplexidtype) | **[SimplexIDType](Classes/structmodel_1_1_simplex_observer_base.md#typedef-simplexidtype)**  |
| typedef [Simplex](Classes/classmodel_1_1_simplex.md)< dim, [order](Files/triangle_8cpp.md#variable-order) > | **[SimplexType](Classes/structmodel_1_1_simplex_observer_base.md#typedef-simplextype)**  |
| typedef std::map< typename [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< dim, [order](Files/triangle_8cpp.md#variable-order) >::[SimplexIDType](Classes/structmodel_1_1_simplex_observer_base.md#typedef-simplexidtype), const [Simplex](Classes/classmodel_1_1_simplex.md)< dim, [order](Files/triangle_8cpp.md#variable-order) > *const  > | **[SimplexMapType](Classes/structmodel_1_1_simplex_observer_base.md#typedef-simplexmaptype)**  |
| typedef SimplexMapType::const_iterator | **[const_iterator](Classes/structmodel_1_1_simplex_observer_base.md#typedef-const-iterator)**  |
| typedef SimplexMapType::iterator | **[iterator](Classes/structmodel_1_1_simplex_observer_base.md#typedef-iterator)**  |
| typedef std::shared_ptr< [SimplexType](Classes/structmodel_1_1_simplex_observer_base.md#typedef-simplextype) > | **[SharedPtrType](Classes/structmodel_1_1_simplex_observer_base.md#typedef-sharedptrtype)**  |

**Public Functions inherited from [model::SimplexObserverBase< dim, order >](Classes/structmodel_1_1_simplex_observer_base.md)**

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
template <short int dim>
struct model::SimplexObserver;
```

## Public Functions Documentation

### function observer

```cpp
template <short int o>
inline SimplexObserverBase< dim, o > & observer()
```


### function observer

```cpp
template <short int o>
inline const SimplexObserverBase< dim, o > & observer() const
```


### function info

```cpp
inline void info() const
```


-------------------------------

Updated on 2026-07-19 at 19:11:58 +0000