---
title: model::SimplexObserverRecursion< dim, 0 >

---

# model::SimplexObserverRecursion< dim, 0 >



 [More...](#detailed-description)


`#include <SimplexObserver.h>`

Inherits from [model::SimplexObserverBase< dim, 0 >](Classes/structmodel_1_1_simplex_observer_base.md), std::map< SimplexTraits< dim, order >::SimplexIDType, const Simplex< dim, order > *const >

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[info](Classes/structmodel_1_1_simplex_observer_recursion_3_01dim_00_010_01_4.md#function-info)**() const |

## Additional inherited members

**Public Types inherited from [model::SimplexObserverBase< dim, 0 >](Classes/structmodel_1_1_simplex_observer_base.md)**

|                | Name           |
| -------------- | -------------- |
| typedef [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< dim, [order](Files/triangle_8cpp.md#variable-order) >::[SimplexIDType](Classes/structmodel_1_1_simplex_observer_base.md#typedef-simplexidtype) | **[SimplexIDType](Classes/structmodel_1_1_simplex_observer_base.md#typedef-simplexidtype)**  |
| typedef [Simplex](Classes/classmodel_1_1_simplex.md)< dim, [order](Files/triangle_8cpp.md#variable-order) > | **[SimplexType](Classes/structmodel_1_1_simplex_observer_base.md#typedef-simplextype)**  |
| typedef std::map< typename [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< dim, [order](Files/triangle_8cpp.md#variable-order) >::[SimplexIDType](Classes/structmodel_1_1_simplex_observer_base.md#typedef-simplexidtype), const [Simplex](Classes/classmodel_1_1_simplex.md)< dim, [order](Files/triangle_8cpp.md#variable-order) > *const  > | **[SimplexMapType](Classes/structmodel_1_1_simplex_observer_base.md#typedef-simplexmaptype)**  |
| typedef SimplexMapType::const_iterator | **[const_iterator](Classes/structmodel_1_1_simplex_observer_base.md#typedef-const-iterator)**  |
| typedef SimplexMapType::iterator | **[iterator](Classes/structmodel_1_1_simplex_observer_base.md#typedef-iterator)**  |
| typedef std::shared_ptr< [SimplexType](Classes/structmodel_1_1_simplex_observer_base.md#typedef-simplextype) > | **[SharedPtrType](Classes/structmodel_1_1_simplex_observer_base.md#typedef-sharedptrtype)**  |

**Public Functions inherited from [model::SimplexObserverBase< dim, 0 >](Classes/structmodel_1_1_simplex_observer_base.md)**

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
struct model::SimplexObserverRecursion< dim, 0 >;
```

## Public Functions Documentation

### function info

```cpp
inline void info() const
```


-------------------------------

Updated on 2026-07-28 at 15:02:38 +0000