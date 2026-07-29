---

![Diagram](images/classmodel_1_1_rational__coll__graph.jpg)
title: model::Rational

---

# model::Rational



 [More...](#detailed-description)


`#include <Rational.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Rational](classmodel_1_1_rational#function-rational)**() |
| | **[Rational](classmodel_1_1_rational#function-rational)**(const long int & n_in) |
| | **[Rational](classmodel_1_1_rational#function-rational)**(const long int & n_in, const long int & d_in) |
| double | **[asDouble](classmodel_1_1_rational#function-asdouble)**() const |
| bool | **[operator==](classmodel_1_1_rational#function-operator==)**(const long int & other) const |
| bool | **[operator!=](classmodel_1_1_rational#function-operator!=)**(const long int & other) const |
| [Rational](classmodel_1_1_rational) | **[operator*](classmodel_1_1_rational#function-operator*)**(const [Rational](classmodel_1_1_rational) & r2) const |
| [Rational](classmodel_1_1_rational) | **[operator/](classmodel_1_1_rational#function-operator/)**(const [Rational](classmodel_1_1_rational) & r2) const |
| [Rational](classmodel_1_1_rational) | **[operator+](classmodel_1_1_rational#function-operator+)**(const [Rational](classmodel_1_1_rational) & r2) const |
| [Rational](classmodel_1_1_rational) | **[operator-](classmodel_1_1_rational#function-operator-)**(const [Rational](classmodel_1_1_rational) & r2) const |
| [Rational](classmodel_1_1_rational) | **[operator*](classmodel_1_1_rational#function-operator*)**(const long int & i) const |
| [Rational](classmodel_1_1_rational) | **[operator/](classmodel_1_1_rational#function-operator/)**(const long int & i) const |
| [Rational](classmodel_1_1_rational) | **[operator+](classmodel_1_1_rational#function-operator+)**(const long int & i) const |
| [Rational](classmodel_1_1_rational) | **[operator-](classmodel_1_1_rational#function-operator-)**(const long int & i) const |
| | **[Rational](classmodel_1_1_rational#function-rational)**() |
| | **[Rational](classmodel_1_1_rational#function-rational)**(const IntScalarType & n_in) |
| | **[Rational](classmodel_1_1_rational#function-rational)**(const IntScalarType & n_in, const IntScalarType & d_in) |
| double | **[asDouble](classmodel_1_1_rational#function-asdouble)**() const |
| bool | **[operator==](classmodel_1_1_rational#function-operator==)**(const IntScalarType & other) const |
| bool | **[operator!=](classmodel_1_1_rational#function-operator!=)**(const IntScalarType & other) const |
| [Rational](classmodel_1_1_rational) | **[operator*](classmodel_1_1_rational#function-operator*)**(const [Rational](classmodel_1_1_rational) & r2) const |
| [Rational](classmodel_1_1_rational) | **[operator/](classmodel_1_1_rational#function-operator/)**(const [Rational](classmodel_1_1_rational) & r2) const |
| [Rational](classmodel_1_1_rational) | **[operator+](classmodel_1_1_rational#function-operator+)**(const [Rational](classmodel_1_1_rational) & r2) const |
| [Rational](classmodel_1_1_rational) | **[operator-](classmodel_1_1_rational#function-operator-)**(const [Rational](classmodel_1_1_rational) & r2) const |
| [Rational](classmodel_1_1_rational) | **[operator*](classmodel_1_1_rational#function-operator*)**(const IntScalarType & i) const |
| [Rational](classmodel_1_1_rational) | **[operator/](classmodel_1_1_rational#function-operator/)**(const IntScalarType & i) const |
| [Rational](classmodel_1_1_rational) | **[operator+](classmodel_1_1_rational#function-operator+)**(const IntScalarType & i) const |
| [Rational](classmodel_1_1_rational) | **[operator-](classmodel_1_1_rational#function-operator-)**(const IntScalarType & i) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| long int | **[n](classmodel_1_1_rational#variable-n)**  |
| long int | **[d](classmodel_1_1_rational#variable-d)**  |
| IntScalarType | **[n](classmodel_1_1_rational#variable-n)**  |
| IntScalarType | **[d](classmodel_1_1_rational#variable-d)**  |

## Friends

|                | Name           |
| -------------- | -------------- |
| std::ostream & | **[operator<<](classmodel_1_1_rational#friend-operator<<)**(std::ostream & os, const [Rational](classmodel_1_1_rational) & r)  |
| std::ostream & | **[operator<<](classmodel_1_1_rational#friend-operator<<)**(std::ostream & os, const [Rational](classmodel_1_1_rational) & r)  |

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

Updated on 2026-07-29 at 15:47:13 +0000
