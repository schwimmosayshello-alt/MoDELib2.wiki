---
title: model::Rational

---

# model::Rational



 [More...](#detailed-description)


`#include <Rational.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Rational](Classes/classmodel_1_1_rational.md#function-rational)**() |
| | **[Rational](Classes/classmodel_1_1_rational.md#function-rational)**(const long int & n_in) |
| | **[Rational](Classes/classmodel_1_1_rational.md#function-rational)**(const long int & n_in, const long int & d_in) |
| double | **[asDouble](Classes/classmodel_1_1_rational.md#function-asdouble)**() const |
| bool | **[operator==](Classes/classmodel_1_1_rational.md#function-operator==)**(const long int & other) const |
| bool | **[operator!=](Classes/classmodel_1_1_rational.md#function-operator!=)**(const long int & other) const |
| [Rational](Classes/classmodel_1_1_rational.md) | **[operator*](Classes/classmodel_1_1_rational.md#function-operator*)**(const [Rational](Classes/classmodel_1_1_rational.md) & r2) const |
| [Rational](Classes/classmodel_1_1_rational.md) | **[operator/](Classes/classmodel_1_1_rational.md#function-operator/)**(const [Rational](Classes/classmodel_1_1_rational.md) & r2) const |
| [Rational](Classes/classmodel_1_1_rational.md) | **[operator+](Classes/classmodel_1_1_rational.md#function-operator+)**(const [Rational](Classes/classmodel_1_1_rational.md) & r2) const |
| [Rational](Classes/classmodel_1_1_rational.md) | **[operator-](Classes/classmodel_1_1_rational.md#function-operator-)**(const [Rational](Classes/classmodel_1_1_rational.md) & r2) const |
| [Rational](Classes/classmodel_1_1_rational.md) | **[operator*](Classes/classmodel_1_1_rational.md#function-operator*)**(const long int & i) const |
| [Rational](Classes/classmodel_1_1_rational.md) | **[operator/](Classes/classmodel_1_1_rational.md#function-operator/)**(const long int & i) const |
| [Rational](Classes/classmodel_1_1_rational.md) | **[operator+](Classes/classmodel_1_1_rational.md#function-operator+)**(const long int & i) const |
| [Rational](Classes/classmodel_1_1_rational.md) | **[operator-](Classes/classmodel_1_1_rational.md#function-operator-)**(const long int & i) const |
| | **[Rational](Classes/classmodel_1_1_rational.md#function-rational)**() |
| | **[Rational](Classes/classmodel_1_1_rational.md#function-rational)**(const IntScalarType & n_in) |
| | **[Rational](Classes/classmodel_1_1_rational.md#function-rational)**(const IntScalarType & n_in, const IntScalarType & d_in) |
| double | **[asDouble](Classes/classmodel_1_1_rational.md#function-asdouble)**() const |
| bool | **[operator==](Classes/classmodel_1_1_rational.md#function-operator==)**(const IntScalarType & other) const |
| bool | **[operator!=](Classes/classmodel_1_1_rational.md#function-operator!=)**(const IntScalarType & other) const |
| [Rational](Classes/classmodel_1_1_rational.md) | **[operator*](Classes/classmodel_1_1_rational.md#function-operator*)**(const [Rational](Classes/classmodel_1_1_rational.md) & r2) const |
| [Rational](Classes/classmodel_1_1_rational.md) | **[operator/](Classes/classmodel_1_1_rational.md#function-operator/)**(const [Rational](Classes/classmodel_1_1_rational.md) & r2) const |
| [Rational](Classes/classmodel_1_1_rational.md) | **[operator+](Classes/classmodel_1_1_rational.md#function-operator+)**(const [Rational](Classes/classmodel_1_1_rational.md) & r2) const |
| [Rational](Classes/classmodel_1_1_rational.md) | **[operator-](Classes/classmodel_1_1_rational.md#function-operator-)**(const [Rational](Classes/classmodel_1_1_rational.md) & r2) const |
| [Rational](Classes/classmodel_1_1_rational.md) | **[operator*](Classes/classmodel_1_1_rational.md#function-operator*)**(const IntScalarType & i) const |
| [Rational](Classes/classmodel_1_1_rational.md) | **[operator/](Classes/classmodel_1_1_rational.md#function-operator/)**(const IntScalarType & i) const |
| [Rational](Classes/classmodel_1_1_rational.md) | **[operator+](Classes/classmodel_1_1_rational.md#function-operator+)**(const IntScalarType & i) const |
| [Rational](Classes/classmodel_1_1_rational.md) | **[operator-](Classes/classmodel_1_1_rational.md#function-operator-)**(const IntScalarType & i) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| long int | **[n](Classes/classmodel_1_1_rational.md#variable-n)**  |
| long int | **[d](Classes/classmodel_1_1_rational.md#variable-d)**  |
| IntScalarType | **[n](Classes/classmodel_1_1_rational.md#variable-n)**  |
| IntScalarType | **[d](Classes/classmodel_1_1_rational.md#variable-d)**  |

## Friends

|                | Name           |
| -------------- | -------------- |
| std::ostream & | **[operator<<](Classes/classmodel_1_1_rational.md#friend-operator<<)**(std::ostream & os, const [Rational](Classes/classmodel_1_1_rational.md) & r)  |
| std::ostream & | **[operator<<](Classes/classmodel_1_1_rational.md#friend-operator<<)**(std::ostream & os, const [Rational](Classes/classmodel_1_1_rational.md) & r)  |

## Detailed Description

```cpp
template <typename IntScalarType >
struct model::Rational;
```

## Public Functions Documentation

### function Rational

```cpp
inline Rational()
```


### function Rational

```cpp
inline Rational(
    const long int & n_in
)
```


### function Rational

```cpp
inline Rational(
    const long int & n_in,
    const long int & d_in
)
```


### function asDouble

```cpp
inline double asDouble() const
```


### function operator==

```cpp
inline bool operator==(
    const long int & other
) const
```


### function operator!=

```cpp
inline bool operator!=(
    const long int & other
) const
```


### function operator*

```cpp
inline Rational operator*(
    const Rational & r2
) const
```


### function operator/

```cpp
inline Rational operator/(
    const Rational & r2
) const
```


### function operator+

```cpp
inline Rational operator+(
    const Rational & r2
) const
```


### function operator-

```cpp
inline Rational operator-(
    const Rational & r2
) const
```


### function operator*

```cpp
inline Rational operator*(
    const long int & i
) const
```


### function operator/

```cpp
inline Rational operator/(
    const long int & i
) const
```


### function operator+

```cpp
inline Rational operator+(
    const long int & i
) const
```


### function operator-

```cpp
inline Rational operator-(
    const long int & i
) const
```


### function Rational

```cpp
inline Rational()
```


### function Rational

```cpp
inline Rational(
    const IntScalarType & n_in
)
```


### function Rational

```cpp
inline Rational(
    const IntScalarType & n_in,
    const IntScalarType & d_in
)
```


### function asDouble

```cpp
inline double asDouble() const
```


### function operator==

```cpp
inline bool operator==(
    const IntScalarType & other
) const
```


### function operator!=

```cpp
inline bool operator!=(
    const IntScalarType & other
) const
```


### function operator*

```cpp
inline Rational operator*(
    const Rational & r2
) const
```


### function operator/

```cpp
inline Rational operator/(
    const Rational & r2
) const
```


### function operator+

```cpp
inline Rational operator+(
    const Rational & r2
) const
```


### function operator-

```cpp
inline Rational operator-(
    const Rational & r2
) const
```


### function operator*

```cpp
inline Rational operator*(
    const IntScalarType & i
) const
```


### function operator/

```cpp
inline Rational operator/(
    const IntScalarType & i
) const
```


### function operator+

```cpp
inline Rational operator+(
    const IntScalarType & i
) const
```


### function operator-

```cpp
inline Rational operator-(
    const IntScalarType & i
) const
```


## Public Attributes Documentation

### variable n

```cpp
long int n;
```


### variable d

```cpp
long int d;
```


### variable n

```cpp
IntScalarType n;
```


### variable d

```cpp
IntScalarType d;
```


## Friends

### friend operator<<

```cpp
friend std::ostream & operator<<(
    std::ostream & os,

    const Rational & r
);
```


### friend operator<<

```cpp
friend std::ostream & operator<<(
    std::ostream & os,

    const Rational & r
);
```


-------------------------------

Updated on 2026-07-28 at 14:36:36 +0000