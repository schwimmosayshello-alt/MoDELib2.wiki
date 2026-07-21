---
title: model::LoopLink

---

# model::LoopLink



 [More...](#detailed-description)


`#include <LoopLink.h>`

Inherits from [model::CRTP< Derived >](Classes/classmodel_1_1_c_r_t_p.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< Derived >::[LoopNetworkType](Classes/classmodel_1_1_loop_link.md#typedef-loopnetworktype) | **[LoopNetworkType](Classes/classmodel_1_1_loop_link.md#typedef-loopnetworktype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< Derived >::[LoopNodeType](Classes/classmodel_1_1_loop_link.md#typedef-loopnodetype) | **[LoopNodeType](Classes/classmodel_1_1_loop_link.md#typedef-loopnodetype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< Derived >::[LoopType](Classes/classmodel_1_1_loop_link.md#typedef-looptype) | **[LoopType](Classes/classmodel_1_1_loop_link.md#typedef-looptype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< Derived >::[NetworkLinkType](Classes/classmodel_1_1_loop_link.md#typedef-networklinktype) | **[NetworkLinkType](Classes/classmodel_1_1_loop_link.md#typedef-networklinktype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< Derived >::[FlowType](Classes/classmodel_1_1_loop_link.md#typedef-flowtype) | **[FlowType](Classes/classmodel_1_1_loop_link.md#typedef-flowtype)**  |
| typedef std::array< size_t, 3 > | **[KeyType](Classes/classmodel_1_1_loop_link.md#typedef-keytype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [KeyType](Classes/classmodel_1_1_loop_link.md#typedef-keytype) | **[loopLinkKey](Classes/classmodel_1_1_loop_link.md#function-looplinkkey)**(const std::shared_ptr< [LoopType](Classes/classmodel_1_1_loop_link.md#typedef-looptype) > & loop, const std::shared_ptr< [LoopNodeType](Classes/classmodel_1_1_loop_link.md#typedef-loopnodetype) > & Ni, const std::shared_ptr< [LoopNodeType](Classes/classmodel_1_1_loop_link.md#typedef-loopnodetype) > & Nj) |
| | **[LoopLink](Classes/classmodel_1_1_loop_link.md#function-looplink)**(const std::shared_ptr< [LoopNodeType](Classes/classmodel_1_1_loop_link.md#typedef-loopnodetype) > & so, const std::shared_ptr< [LoopNodeType](Classes/classmodel_1_1_loop_link.md#typedef-loopnodetype) > & si, const std::shared_ptr< [LoopType](Classes/classmodel_1_1_loop_link.md#typedef-looptype) > & pL) |
| | **[~LoopLink](Classes/classmodel_1_1_loop_link.md#function-~looplink)**() |
| const std::shared_ptr< [NetworkLinkType](Classes/classmodel_1_1_loop_link.md#typedef-networklinktype) > & | **[networkLink](Classes/classmodel_1_1_loop_link.md#function-networklink)**() const |
| Derived * | **[twin](Classes/classmodel_1_1_loop_link.md#function-twin)**() const |
| std::shared_ptr< [NetworkLinkType](Classes/classmodel_1_1_loop_link.md#typedef-networklinktype) > | **[getNetworkLink](Classes/classmodel_1_1_loop_link.md#function-getnetworklink)**() |
| void | **[resetNetworkLink](Classes/classmodel_1_1_loop_link.md#function-resetnetworklink)**() |
| const [FlowType](Classes/classmodel_1_1_loop_link.md#typedef-flowtype) & | **[flow](Classes/classmodel_1_1_loop_link.md#function-flow)**() const |
| [std::string](Files/triangle_8cpp.md#variable-string) | **[tag](Classes/classmodel_1_1_loop_link.md#function-tag)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| int | **[verboseLevel](Classes/classmodel_1_1_loop_link.md#variable-verboselevel)**  |
| const [KeyType](Classes/classmodel_1_1_loop_link.md#typedef-keytype) | **[key](Classes/classmodel_1_1_loop_link.md#variable-key)**  |
| const std::shared_ptr< [LoopNodeType](Classes/classmodel_1_1_loop_link.md#typedef-loopnodetype) > | **[source](Classes/classmodel_1_1_loop_link.md#variable-source)**  |
| const std::shared_ptr< [LoopNodeType](Classes/classmodel_1_1_loop_link.md#typedef-loopnodetype) > | **[sink](Classes/classmodel_1_1_loop_link.md#variable-sink)**  |
| const std::shared_ptr< [LoopType](Classes/classmodel_1_1_loop_link.md#typedef-looptype) > | **[loop](Classes/classmodel_1_1_loop_link.md#variable-loop)**  |
| Derived * | **[prev](Classes/classmodel_1_1_loop_link.md#variable-prev)**  |
| Derived * | **[next](Classes/classmodel_1_1_loop_link.md#variable-next)**  |

## Friends

|                | Name           |
| -------------- | -------------- |
| T & | **[operator<<](Classes/classmodel_1_1_loop_link.md#friend-operator<<)**(T & os, const [LoopLink](Classes/classmodel_1_1_loop_link.md)< Derived > & ll)  |

## Additional inherited members

**Public Functions inherited from [model::CRTP< Derived >](Classes/classmodel_1_1_c_r_t_p.md)**

|                | Name           |
| -------------- | -------------- |
| | **[CRTP](Classes/classmodel_1_1_c_r_t_p.md#function-crtp)**()<br>The default constructor.  |

**Protected Functions inherited from [model::CRTP< Derived >](Classes/classmodel_1_1_c_r_t_p.md)**

|                | Name           |
| -------------- | -------------- |
| Derived & | **[derived](Classes/classmodel_1_1_c_r_t_p.md#function-derived)**()<br>[A](Classes/class_a.md) reference to the derived object.  |
| Derived * | **[p_derived](Classes/classmodel_1_1_c_r_t_p.md#function-p-derived)**()<br>[A](Classes/class_a.md) pointer to the derived object.  |
| const Derived & | **[derived](Classes/classmodel_1_1_c_r_t_p.md#function-derived)**() const<br>[A](Classes/class_a.md) reference to the const derived object.  |
| const Derived * | **[p_derived](Classes/classmodel_1_1_c_r_t_p.md#function-p-derived)**() const<br>[A](Classes/class_a.md) pointer to the const derived object.  |


## Detailed Description

```cpp
template <typename Derived >
class model::LoopLink;
```

## Public Types Documentation

### typedef LoopNetworkType

```cpp
typedef TypeTraits<Derived>::LoopNetworkType model::LoopLink< Derived >::LoopNetworkType;
```


### typedef LoopNodeType

```cpp
typedef TypeTraits<Derived>::LoopNodeType model::LoopLink< Derived >::LoopNodeType;
```


### typedef LoopType

```cpp
typedef TypeTraits<Derived>::LoopType model::LoopLink< Derived >::LoopType;
```


### typedef NetworkLinkType

```cpp
typedef TypeTraits<Derived>::NetworkLinkType model::LoopLink< Derived >::NetworkLinkType;
```


### typedef FlowType

```cpp
typedef TypeTraits<Derived>::FlowType model::LoopLink< Derived >::FlowType;
```


### typedef KeyType

```cpp
typedef std::array<size_t,3> model::LoopLink< Derived >::KeyType;
```


## Public Functions Documentation

### function loopLinkKey

```cpp
static inline KeyType loopLinkKey(
    const std::shared_ptr< LoopType > & loop,
    const std::shared_ptr< LoopNodeType > & Ni,
    const std::shared_ptr< LoopNodeType > & Nj
)
```


### function LoopLink

```cpp
inline LoopLink(
    const std::shared_ptr< LoopNodeType > & so,
    const std::shared_ptr< LoopNodeType > & si,
    const std::shared_ptr< LoopType > & pL
)
```


### function ~LoopLink

```cpp
inline ~LoopLink()
```


### function networkLink

```cpp
inline const std::shared_ptr< NetworkLinkType > & networkLink() const
```


### function twin

```cpp
inline Derived * twin() const
```


### function getNetworkLink

```cpp
inline std::shared_ptr< NetworkLinkType > getNetworkLink()
```


### function resetNetworkLink

```cpp
inline void resetNetworkLink()
```


### function flow

```cpp
inline const FlowType & flow() const
```


a reference to the loop flow


### function tag

```cpp
inline std::string tag() const
```


the string "i->j" where i is source->sID and j=sink->sID


## Public Attributes Documentation

### variable verboseLevel

```cpp
static int verboseLevel =0;
```


### variable key

```cpp
const KeyType key;
```


### variable source

```cpp
const std::shared_ptr< LoopNodeType > source;
```


### variable sink

```cpp
const std::shared_ptr< LoopNodeType > sink;
```


### variable loop

```cpp
const std::shared_ptr< LoopType > loop;
```


### variable prev

```cpp
Derived * prev;
```


### variable next

```cpp
Derived * next;
```


## Friends

### friend operator<<

```cpp
friend T & operator<<(
    T & os,

    const LoopLink< Derived > & ll
);
```


-------------------------------

Updated on 2026-07-21 at 19:07:55 +0000