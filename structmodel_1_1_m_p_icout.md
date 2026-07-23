---
title: model::MPIcout

---

# model::MPIcout






`#include <MPIcout.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::basic_ostream< char, std::char_traits< char > > | **[StlEndl_IO](Classes/structmodel_1_1_m_p_icout.md#typedef-stlendl-io)**  |
| typedef [StlEndl_IO](Classes/structmodel_1_1_m_p_icout.md#typedef-stlendl-io) &(*)(StlEndl_IO &) | **[StlEndl](Classes/structmodel_1_1_m_p_icout.md#typedef-stlendl)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[MPIcout](Classes/structmodel_1_1_m_p_icout.md#function-mpicout)**(const [MPIcout](Classes/structmodel_1_1_m_p_icout.md) & ) |
| [MPIcout](Classes/structmodel_1_1_m_p_icout.md) & | **[operator=](Classes/structmodel_1_1_m_p_icout.md#function-operator=)**(const [MPIcout](Classes/structmodel_1_1_m_p_icout.md) & ) |
| | **[MPIcout](Classes/structmodel_1_1_m_p_icout.md#function-mpicout)**() |
| template <typename T \> <br>[MPIcout](Classes/structmodel_1_1_m_p_icout.md) & | **[operator<<](Classes/structmodel_1_1_m_p_icout.md#function-operator<<)**(const T & t) |
| [MPIcout](Classes/structmodel_1_1_m_p_icout.md) & | **[operator<<](Classes/structmodel_1_1_m_p_icout.md#function-operator<<)**([StlEndl](Classes/structmodel_1_1_m_p_icout.md#typedef-stlendl) manip) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| std::ostream & | **[os](Classes/structmodel_1_1_m_p_icout.md#variable-os)**  |

## Public Types Documentation

### typedef StlEndl_IO

```cpp
typedef std::basic_ostream<char, std::char_traits<char> > model::MPIcout::StlEndl_IO;
```


### typedef StlEndl

```cpp
typedef StlEndl_IO&(* model::MPIcout::StlEndl) (StlEndl_IO &);
```


## Public Functions Documentation

### function MPIcout

```cpp
inline MPIcout(
    const MPIcout & 
)
```


Copy constructor is private (no copying allowed)


### function operator=

```cpp
inline MPIcout & operator=(
    const MPIcout & 
)
```


Assignment operator is private (no assignment allowed)


### function MPIcout

```cpp
inline MPIcout()
```


### function operator<<

```cpp
template <typename T >
inline MPIcout & operator<<(
    const T & t
)
```


### function operator<<

```cpp
inline MPIcout & operator<<(
    StlEndl manip
)
```


Overload << for Std::endl


## Public Attributes Documentation

### variable os

```cpp
std::ostream & os;
```


-------------------------------

Updated on 2026-07-23 at 17:38:51 +0000