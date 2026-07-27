---
title: model::UniformPeriodicGrid

---

# model::UniformPeriodicGrid



 [More...](#detailed-description)


`#include <UniformPeriodicGrid.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Array< int,dim, 1 > | **[ArrayDimI](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimi)**  |
| typedef Eigen::Array< double, dim, 1 > | **[ArrayDimD](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimd)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[UniformPeriodicGrid](Classes/structmodel_1_1_uniform_periodic_grid.md#function-uniformperiodicgrid)**(const [ArrayDimI](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimi) & gridSize_in, const [ArrayDimD](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimd) & gridSpacing_in) |
| std::array< [ArrayDimI](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimi), [CTM::pow](Classes/structmodel_1_1_c_t_m.md#function-pow)(2, dim)> | **[posToCornerIdx](Classes/structmodel_1_1_uniform_periodic_grid.md#function-postocorneridx)**(const [ArrayDimD](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimd) & localPos) const |
| std::array< [ArrayDimI](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimi), [CTM::pow](Classes/structmodel_1_1_c_t_m.md#function-pow)(2, dim)> | **[posToPeriodicCornerIdx](Classes/structmodel_1_1_uniform_periodic_grid.md#function-postoperiodiccorneridx)**(const [ArrayDimD](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimd) & localPos) const |
| [ArrayDimD](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimd) | **[idxToPos](Classes/structmodel_1_1_uniform_periodic_grid.md#function-idxtopos)**(const [ArrayDimI](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimi) & idx) const |
| std::array< double, [CTM::pow](Classes/structmodel_1_1_c_t_m.md#function-pow)(2, dim)> | **[posToWeights](Classes/structmodel_1_1_uniform_periodic_grid.md#function-postoweights)**(const [ArrayDimD](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimd) & localPos) const |
| std::pair< std::array< [ArrayDimI](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimi), [CTM::pow](Classes/structmodel_1_1_c_t_m.md#function-pow)(2, dim)>, std::array< double, [CTM::pow](Classes/structmodel_1_1_c_t_m.md#function-pow)(2, dim)> > | **[posToPeriodicCornerIdxAndWeights](Classes/structmodel_1_1_uniform_periodic_grid.md#function-postoperiodiccorneridxandweights)**(const [ArrayDimD](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimd) & localPos) const |
| std::pair< [ArrayDimI](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimi), [ArrayDimI](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimi) > | **[posToIdx](Classes/structmodel_1_1_uniform_periodic_grid.md#function-postoidx)**(const [ArrayDimD](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimd) & localPos) const |
| std::pair< [ArrayDimI](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimi), [ArrayDimI](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimi) > | **[posToPeriodicIdx](Classes/structmodel_1_1_uniform_periodic_grid.md#function-postoperiodicidx)**(const [ArrayDimD](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimd) & localPos) const |
| [ArrayDimI](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimi) | **[idxToPeriodicIdx](Classes/structmodel_1_1_uniform_periodic_grid.md#function-idxtoperiodicidx)**(const [ArrayDimI](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimi) & gi) const |
| std::pair< [ArrayDimI](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimi), [ArrayDimI](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimi) > | **[idxToPeriodicIdx](Classes/structmodel_1_1_uniform_periodic_grid.md#function-idxtoperiodicidx)**(const std::pair< [ArrayDimI](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimi), [ArrayDimI](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimi) > & idx) const |
| std::array< [ArrayDimI](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimi), [CTM::pow](Classes/structmodel_1_1_c_t_m.md#function-pow)(2, dim)> | **[cornerIdx](Classes/structmodel_1_1_uniform_periodic_grid.md#function-corneridx)**(const std::pair< [ArrayDimI](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimi), [ArrayDimI](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimi) > & idx) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [ArrayDimI](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimi) | **[gridSize](Classes/structmodel_1_1_uniform_periodic_grid.md#variable-gridsize)**  |
| const [ArrayDimD](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimd) | **[gridSpacing](Classes/structmodel_1_1_uniform_periodic_grid.md#variable-gridspacing)**  |

## Detailed Description

```cpp
template <int dim>
struct model::UniformPeriodicGrid;
```

## Public Types Documentation

### typedef ArrayDimI

```cpp
typedef Eigen::Array<int ,dim,1> model::UniformPeriodicGrid< dim >::ArrayDimI;
```


### typedef ArrayDimD

```cpp
typedef Eigen::Array<double,dim,1> model::UniformPeriodicGrid< dim >::ArrayDimD;
```


## Public Functions Documentation

### function UniformPeriodicGrid

```cpp
UniformPeriodicGrid(
    const ArrayDimI & gridSize_in,
    const ArrayDimD & gridSpacing_in
)
```


### function posToCornerIdx

```cpp
std::array< ArrayDimI, CTM::pow(2, dim)> posToCornerIdx(
    const ArrayDimD & localPos
) const
```


### function posToPeriodicCornerIdx

```cpp
std::array< ArrayDimI, CTM::pow(2, dim)> posToPeriodicCornerIdx(
    const ArrayDimD & localPos
) const
```


### function idxToPos

```cpp
ArrayDimD idxToPos(
    const ArrayDimI & idx
) const
```


### function posToWeights

```cpp
std::array< double, CTM::pow(2, dim)> posToWeights(
    const ArrayDimD & localPos
) const
```


### function posToPeriodicCornerIdxAndWeights

```cpp
std::pair< std::array< ArrayDimI, CTM::pow(2, dim)>, std::array< double, CTM::pow(2, dim)> > posToPeriodicCornerIdxAndWeights(
    const ArrayDimD & localPos
) const
```


### function posToIdx

```cpp
std::pair< ArrayDimI, ArrayDimI > posToIdx(
    const ArrayDimD & localPos
) const
```


localPosthe position vector on the grid 
## \returns The grid indices (possibly outside the gridSize bounds) as the pair (iLow,jLow),(iHIgh,jHigh) 


| s2 | s3 | | |(localPos)| |____+_____ | 
|  |  |
|  -------- | -------- |
| s0    | s1    |



---------------&mdash;* iLow,jLow


### function posToPeriodicIdx

```cpp
std::pair< ArrayDimI, ArrayDimI > posToPeriodicIdx(
    const ArrayDimD & localPos
) const
```


localPosthe position vector on the grid 

The grid index periodically wrapped within the gridSize bounds


### function idxToPeriodicIdx

```cpp
ArrayDimI idxToPeriodicIdx(
    const ArrayDimI & gi
) const
```


githe grid index possibly outside the gridSize bounds 

The grid index periodically wrapped within the gridSize bounds


### function idxToPeriodicIdx

```cpp
std::pair< ArrayDimI, ArrayDimI > idxToPeriodicIdx(
    const std::pair< ArrayDimI, ArrayDimI > & idx
) const
```


githe grid index possibly outside the gridSize bounds 

The grid index periodically wrapped within the gridSize bounds


### function cornerIdx

```cpp
static std::array< ArrayDimI, CTM::pow(2, dim)> cornerIdx(
    const std::pair< ArrayDimI, ArrayDimI > & idx
)
```


## Public Attributes Documentation

### variable gridSize

```cpp
const ArrayDimI gridSize;
```


### variable gridSpacing

```cpp
const ArrayDimD gridSpacing;
```


-------------------------------

Updated on 2026-07-27 at 18:56:10 +0000