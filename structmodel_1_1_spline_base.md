---

![Diagram](images/structmodel_1_1_spline_base__coll__graph.jpg)
title: model::SplineBase

---

# model::SplineBase



 [More...](#detailed-description)


`#include <SplineBase.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr double | **[chordal](structmodel_1_1_spline_base#variable-chordal)**  |
| constexpr double | **[centripetal](structmodel_1_1_spline_base#variable-centripetal)**  |
| constexpr double | **[uniform](structmodel_1_1_spline_base#variable-uniform)**  |
| constexpr int | **[Ncoeff](structmodel_1_1_spline_base#variable-ncoeff)**  |
| constexpr int | **[pOrder](structmodel_1_1_spline_base#variable-porder)**  |
| constexpr int | **[Ndof](structmodel_1_1_spline_base#variable-ndof)**  |

## Detailed Description

```cpp
template <int dim,
int corder>
struct model::SplineBase;
```

## Public Attributes Documentation

### variable chordal

```cpp
static constexpr double chordal =1.0;
```


### variable centripetal

```cpp
static constexpr double centripetal =0.5;
```


### variable uniform

```cpp
static constexpr double uniform =0.0;
```


### variable Ncoeff

```cpp
static constexpr int Ncoeff = 2*(corder+1);
```


### variable pOrder

```cpp
static constexpr int pOrder = 2*corder+1;
```


### variable Ndof

```cpp
static constexpr int Ndof = dim*Ncoeff;
```


-------------------------------

Updated on 2026-07-29 at 15:38:56 +0000
