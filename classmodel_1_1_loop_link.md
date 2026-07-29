---

![Diagram](images/classmodel_1_1_loop_link__inherit__graph.jpg)
title: model::LoopLink

---

# model::LoopLink



 [More...](#detailed-description)


`#include <LoopLink.h>`

Inherits from [model::CRTP< Derived >](classmodel_1_1_c_r_t_p)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [TypeTraits](structmodel_1_1_type_traits)< Derived >::[LoopNetworkType](classmodel_1_1_loop_link#typedef-loopnetworktype) | **[LoopNetworkType](classmodel_1_1_loop_link#typedef-loopnetworktype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< Derived >::[LoopNodeType](classmodel_1_1_loop_link#typedef-loopnodetype) | **[LoopNodeType](classmodel_1_1_loop_link#typedef-loopnodetype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< Derived >::[LoopType](classmodel_1_1_loop_link#typedef-looptype) | **[LoopType](classmodel_1_1_loop_link#typedef-looptype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< Derived >::[NetworkLinkType](classmodel_1_1_loop_link#typedef-networklinktype) | **[NetworkLinkType](classmodel_1_1_loop_link#typedef-networklinktype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< Derived >::[FlowType](classmodel_1_1_loop_link#typedef-flowtype) | **[FlowType](classmodel_1_1_loop_link#typedef-flowtype)**  |
| typedef std::array< size_t, 3 > | **[KeyType](classmodel_1_1_loop_link#typedef-keytype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [KeyType](classmodel_1_1_loop_link#typedef-keytype) | **[loopLinkKey](classmodel_1_1_loop_link#function-looplinkkey)**(const std::shared_ptr< [LoopType](classmodel_1_1_loop_link#typedef-looptype) > & loop, const std::shared_ptr< [LoopNodeType](classmodel_1_1_loop_link#typedef-loopnodetype) > & Ni, const std::shared_ptr< [LoopNodeType](classmodel_1_1_loop_link#typedef-loopnodetype) > & Nj) |
| | **[LoopLink](classmodel_1_1_loop_link#function-looplink)**(const std::shared_ptr< [LoopNodeType](classmodel_1_1_loop_link#typedef-loopnodetype) > & so, const std::shared_ptr< [LoopNodeType](classmodel_1_1_loop_link#typedef-loopnodetype) > & si, const std::shared_ptr< [LoopType](classmodel_1_1_loop_link#typedef-looptype) > & pL) |
| | **[~LoopLink](classmodel_1_1_loop_link#function-~looplink)**() |
| const std::shared_ptr< [NetworkLinkType](classmodel_1_1_loop_link#typedef-networklinktype) > & | **[networkLink](classmodel_1_1_loop_link#function-networklink)**() const |
| Derived * | **[twin](classmodel_1_1_loop_link#function-twin)**() const |
| std::shared_ptr< [NetworkLinkType](classmodel_1_1_loop_link#typedef-networklinktype) > | **[getNetworkLink](classmodel_1_1_loop_link#function-getnetworklink)**() |
| void | **[resetNetworkLink](classmodel_1_1_loop_link#function-resetnetworklink)**() |
| const [FlowType](classmodel_1_1_loop_link#typedef-flowtype) & | **[flow](classmodel_1_1_loop_link#function-flow)**() const |
| [std::string](triangle_8cpp#variable-string) | **[tag](classmodel_1_1_loop_link#function-tag)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| int | **[verboseLevel](classmodel_1_1_loop_link#variable-verboselevel)**  |
| const [KeyType](classmodel_1_1_loop_link#typedef-keytype) | **[key](classmodel_1_1_loop_link#variable-key)**  |
| const std::shared_ptr< [LoopNodeType](classmodel_1_1_loop_link#typedef-loopnodetype) > | **[source](classmodel_1_1_loop_link#variable-source)**  |
| const std::shared_ptr< [LoopNodeType](classmodel_1_1_loop_link#typedef-loopnodetype) > | **[sink](classmodel_1_1_loop_link#variable-sink)**  |
| const std::shared_ptr< [LoopType](classmodel_1_1_loop_link#typedef-looptype) > | **[loop](classmodel_1_1_loop_link#variable-loop)**  |
| Derived * | **[prev](classmodel_1_1_loop_link#variable-prev)**  |
| Derived * | **[next](classmodel_1_1_loop_link#variable-next)**  |

## Friends

|                | Name           |
| -------------- | -------------- |
| T & | **[operator<<](classmodel_1_1_loop_link#friend-operator<<)**(T & os, const [LoopLink](classmodel_1_1_loop_link)< Derived > & ll)  |

## Additional inherited members

**Public Functions inherited from [model::CRTP< Derived >](classmodel_1_1_c_r_t_p)**

|                | Name           |
| -------------- | -------------- |
| | **[CRTP](classmodel_1_1_c_r_t_p#function-crtp)**()<br>The default constructor.  |

**Protected Functions inherited from [model::CRTP< Derived >](classmodel_1_1_c_r_t_p)**

|                | Name           |
| -------------- | -------------- |
| Derived & | **[derived](classmodel_1_1_c_r_t_p#function-derived)**()<br>[A](class_a) reference to the derived object.  |
| Derived * | **[p_derived](classmodel_1_1_c_r_t_p#function-p-derived)**()<br>[A](class_a) pointer to the derived object.  |
| const Derived & | **[derived](classmodel_1_1_c_r_t_p#function-derived)**() const<br>[A](class_a) reference to the const derived object.  |
| const Derived * | **[p_derived](classmodel_1_1_c_r_t_p#function-p-derived)**() const<br>[A](class_a) pointer to the const derived object.  |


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

Updated on 2026-07-29 at 15:48:49 +0000
