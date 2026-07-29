---

![Diagram](images/structmodel_1_1_m_p_icout__coll__graph.jpg)
title: model::MPIcout

---

# model::MPIcout






`#include <MPIcout.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::basic_ostream< char, std::char_traits< char > > | **[StlEndl_IO](structmodel_1_1_m_p_icout#typedef-stlendl-io)**  |
| typedef [StlEndl_IO](structmodel_1_1_m_p_icout#typedef-stlendl-io) &(*)(StlEndl_IO &) | **[StlEndl](structmodel_1_1_m_p_icout#typedef-stlendl)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[MPIcout](structmodel_1_1_m_p_icout#function-mpicout)**(const [MPIcout](structmodel_1_1_m_p_icout) & ) |
| [MPIcout](structmodel_1_1_m_p_icout) & | **[operator=](structmodel_1_1_m_p_icout#function-operator=)**(const [MPIcout](structmodel_1_1_m_p_icout) & ) |
| | **[MPIcout](structmodel_1_1_m_p_icout#function-mpicout)**() |
| template <typename T \> <br>[MPIcout](structmodel_1_1_m_p_icout) & | **[operator<<](structmodel_1_1_m_p_icout#function-operator<<)**(const T & t) |
| [MPIcout](structmodel_1_1_m_p_icout) & | **[operator<<](structmodel_1_1_m_p_icout#function-operator<<)**([StlEndl](structmodel_1_1_m_p_icout#typedef-stlendl) manip) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| std::ostream & | **[os](structmodel_1_1_m_p_icout#variable-os)**  |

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

Updated on 2026-07-29 at 15:47:13 +0000
