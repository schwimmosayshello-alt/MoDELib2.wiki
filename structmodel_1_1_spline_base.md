---
title: model::SplineBase

---

# model::SplineBase



 [More...](#detailed-description)


`#include <SplineBase.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr double | **[chordal](Classes/structmodel_1_1_spline_base.md#variable-chordal)**  |
| constexpr double | **[centripetal](Classes/structmodel_1_1_spline_base.md#variable-centripetal)**  |
| constexpr double | **[uniform](Classes/structmodel_1_1_spline_base.md#variable-uniform)**  |
| constexpr int | **[Ncoeff](Classes/structmodel_1_1_spline_base.md#variable-ncoeff)**  |
| constexpr int | **[pOrder](Classes/structmodel_1_1_spline_base.md#variable-porder)**  |
| constexpr int | **[Ndof](Classes/structmodel_1_1_spline_base.md#variable-ndof)**  |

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

Updated on 2026-07-21 at 19:07:55 +0000