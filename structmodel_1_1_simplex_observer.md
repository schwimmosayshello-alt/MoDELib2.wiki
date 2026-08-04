---

![Diagram](images/structmodel_1_1_simplex_observer__inherit__graph.jpg)
title: model::SimplexObserver

---

# model::SimplexObserver



 [More...](#detailed-description)


`#include <SimplexObserver.h>`

Inherits from [model::SimplexObserverRecursion< dim, dim >](structmodel_1_1_simplex_observer_recursion), [model::SimplexObserverBase< dim, order >](structmodel_1_1_simplex_observer_base), std::map< SimplexTraits< dim, order >::SimplexIDType, const Simplex< dim, order > *const >

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <short int o\> <br>[SimplexObserverBase](structmodel_1_1_simplex_observer_base)< dim, o > & | **[observer](structmodel_1_1_simplex_observer#function-observer)**() |
| template <short int o\> <br>const [SimplexObserverBase](structmodel_1_1_simplex_observer_base)< dim, o > & | **[observer](structmodel_1_1_simplex_observer#function-observer)**() const |
| void | **[info](structmodel_1_1_simplex_observer#function-info)**() const |

## Additional inherited members

**Public Types inherited from [model::SimplexObserverBase< dim, order >](structmodel_1_1_simplex_observer_base)**

|                | Name           |
| -------------- | -------------- |
| typedef [SimplexTraits](structmodel_1_1_simplex_traits)< dim, [order](triangle_8cpp#variable-order) >::[SimplexIDType](structmodel_1_1_simplex_observer_base#typedef-simplexidtype) | **[SimplexIDType](structmodel_1_1_simplex_observer_base#typedef-simplexidtype)**  |
| typedef [Simplex](classmodel_1_1_simplex)< dim, [order](triangle_8cpp#variable-order) > | **[SimplexType](structmodel_1_1_simplex_observer_base#typedef-simplextype)**  |
| typedef std::map< typename [SimplexTraits](structmodel_1_1_simplex_traits)< dim, [order](triangle_8cpp#variable-order) >::[SimplexIDType](structmodel_1_1_simplex_observer_base#typedef-simplexidtype), const [Simplex](classmodel_1_1_simplex)< dim, [order](triangle_8cpp#variable-order) > *const  > | **[SimplexMapType](structmodel_1_1_simplex_observer_base#typedef-simplexmaptype)**  |
| typedef SimplexMapType::const_iterator | **[const_iterator](structmodel_1_1_simplex_observer_base#typedef-const-iterator)**  |
| typedef SimplexMapType::iterator | **[iterator](structmodel_1_1_simplex_observer_base#typedef-iterator)**  |
| typedef std::shared_ptr< [SimplexType](structmodel_1_1_simplex_observer_base#typedef-simplextype) > | **[SharedPtrType](structmodel_1_1_simplex_observer_base#typedef-sharedptrtype)**  |

**Public Functions inherited from [model::SimplexObserverBase< dim, order >](structmodel_1_1_simplex_observer_base)**

|                | Name           |
| -------------- | -------------- |
| const [SimplexMapType](structmodel_1_1_simplex_observer_base#typedef-simplexmaptype) & | **[simplices](structmodel_1_1_simplex_observer_base#function-simplices)**() const |
| [SharedPtrType](structmodel_1_1_simplex_observer_base#typedef-sharedptrtype) | **[sharedSimplex](structmodel_1_1_simplex_observer_base#function-sharedsimplex)**([SimplicialMesh](classmodel_1_1_simplicial_mesh)< dim > *const mesh, const [SimplexIDType](structmodel_1_1_simplex_observer_base#typedef-simplexidtype) & xID) |
| const [SimplexType](structmodel_1_1_simplex_observer_base#typedef-simplextype) & | **[simplex](structmodel_1_1_simplex_observer_base#function-simplex)**(const [SimplexIDType](structmodel_1_1_simplex_observer_base#typedef-simplexidtype) & xID) const |
| std::array< std::shared_ptr< [Simplex](classmodel_1_1_simplex)< dim, [order](triangle_8cpp#variable-order)-1 > >, [SimplexTraits](structmodel_1_1_simplex_traits)< dim, [order](triangle_8cpp#variable-order) >::nFaces > | **[faces](structmodel_1_1_simplex_observer_base#function-faces)**([SimplicialMesh](classmodel_1_1_simplicial_mesh)< dim > *const mesh, const [SimplexIDType](structmodel_1_1_simplex_observer_base#typedef-simplexidtype) & xID) |
| void | **[insertSimplex](structmodel_1_1_simplex_observer_base#function-insertsimplex)**(const [Simplex](classmodel_1_1_simplex)< dim, [order](triangle_8cpp#variable-order) > & s) |
| void | **[removeSimplex](structmodel_1_1_simplex_observer_base#function-removesimplex)**(const [Simplex](classmodel_1_1_simplex)< dim, [order](triangle_8cpp#variable-order) > & s) |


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

Updated on 2026-08-04 at 20:14:33 +0000
