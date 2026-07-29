---

![Diagram](images/structmodel_1_1_uniform_periodic_grid__coll__graph.jpg)
title: model::UniformPeriodicGrid

---

# model::UniformPeriodicGrid



 [More...](#detailed-description)


`#include <UniformPeriodicGrid.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Array< int,dim, 1 > | **[ArrayDimI](structmodel_1_1_uniform_periodic_grid#typedef-arraydimi)**  |
| typedef Eigen::Array< double, dim, 1 > | **[ArrayDimD](structmodel_1_1_uniform_periodic_grid#typedef-arraydimd)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[UniformPeriodicGrid](structmodel_1_1_uniform_periodic_grid#function-uniformperiodicgrid)**(const [ArrayDimI](structmodel_1_1_uniform_periodic_grid#typedef-arraydimi) & gridSize_in, const [ArrayDimD](structmodel_1_1_uniform_periodic_grid#typedef-arraydimd) & gridSpacing_in) |
| std::array< [ArrayDimI](structmodel_1_1_uniform_periodic_grid#typedef-arraydimi), [CTM::pow](structmodel_1_1_c_t_m#function-pow)(2, dim)> | **[posToCornerIdx](structmodel_1_1_uniform_periodic_grid#function-postocorneridx)**(const [ArrayDimD](structmodel_1_1_uniform_periodic_grid#typedef-arraydimd) & localPos) const |
| std::array< [ArrayDimI](structmodel_1_1_uniform_periodic_grid#typedef-arraydimi), [CTM::pow](structmodel_1_1_c_t_m#function-pow)(2, dim)> | **[posToPeriodicCornerIdx](structmodel_1_1_uniform_periodic_grid#function-postoperiodiccorneridx)**(const [ArrayDimD](structmodel_1_1_uniform_periodic_grid#typedef-arraydimd) & localPos) const |
| [ArrayDimD](structmodel_1_1_uniform_periodic_grid#typedef-arraydimd) | **[idxToPos](structmodel_1_1_uniform_periodic_grid#function-idxtopos)**(const [ArrayDimI](structmodel_1_1_uniform_periodic_grid#typedef-arraydimi) & idx) const |
| std::array< double, [CTM::pow](structmodel_1_1_c_t_m#function-pow)(2, dim)> | **[posToWeights](structmodel_1_1_uniform_periodic_grid#function-postoweights)**(const [ArrayDimD](structmodel_1_1_uniform_periodic_grid#typedef-arraydimd) & localPos) const |
| std::pair< std::array< [ArrayDimI](structmodel_1_1_uniform_periodic_grid#typedef-arraydimi), [CTM::pow](structmodel_1_1_c_t_m#function-pow)(2, dim)>, std::array< double, [CTM::pow](structmodel_1_1_c_t_m#function-pow)(2, dim)> > | **[posToPeriodicCornerIdxAndWeights](structmodel_1_1_uniform_periodic_grid#function-postoperiodiccorneridxandweights)**(const [ArrayDimD](structmodel_1_1_uniform_periodic_grid#typedef-arraydimd) & localPos) const |
| std::pair< [ArrayDimI](structmodel_1_1_uniform_periodic_grid#typedef-arraydimi), [ArrayDimI](structmodel_1_1_uniform_periodic_grid#typedef-arraydimi) > | **[posToIdx](structmodel_1_1_uniform_periodic_grid#function-postoidx)**(const [ArrayDimD](structmodel_1_1_uniform_periodic_grid#typedef-arraydimd) & localPos) const |
| std::pair< [ArrayDimI](structmodel_1_1_uniform_periodic_grid#typedef-arraydimi), [ArrayDimI](structmodel_1_1_uniform_periodic_grid#typedef-arraydimi) > | **[posToPeriodicIdx](structmodel_1_1_uniform_periodic_grid#function-postoperiodicidx)**(const [ArrayDimD](structmodel_1_1_uniform_periodic_grid#typedef-arraydimd) & localPos) const |
| [ArrayDimI](structmodel_1_1_uniform_periodic_grid#typedef-arraydimi) | **[idxToPeriodicIdx](structmodel_1_1_uniform_periodic_grid#function-idxtoperiodicidx)**(const [ArrayDimI](structmodel_1_1_uniform_periodic_grid#typedef-arraydimi) & gi) const |
| std::pair< [ArrayDimI](structmodel_1_1_uniform_periodic_grid#typedef-arraydimi), [ArrayDimI](structmodel_1_1_uniform_periodic_grid#typedef-arraydimi) > | **[idxToPeriodicIdx](structmodel_1_1_uniform_periodic_grid#function-idxtoperiodicidx)**(const std::pair< [ArrayDimI](structmodel_1_1_uniform_periodic_grid#typedef-arraydimi), [ArrayDimI](structmodel_1_1_uniform_periodic_grid#typedef-arraydimi) > & idx) const |
| std::array< [ArrayDimI](structmodel_1_1_uniform_periodic_grid#typedef-arraydimi), [CTM::pow](structmodel_1_1_c_t_m#function-pow)(2, dim)> | **[cornerIdx](structmodel_1_1_uniform_periodic_grid#function-corneridx)**(const std::pair< [ArrayDimI](structmodel_1_1_uniform_periodic_grid#typedef-arraydimi), [ArrayDimI](structmodel_1_1_uniform_periodic_grid#typedef-arraydimi) > & idx) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [ArrayDimI](structmodel_1_1_uniform_periodic_grid#typedef-arraydimi) | **[gridSize](structmodel_1_1_uniform_periodic_grid#variable-gridsize)**  |
| const [ArrayDimD](structmodel_1_1_uniform_periodic_grid#typedef-arraydimd) | **[gridSpacing](structmodel_1_1_uniform_periodic_grid#variable-gridspacing)**  |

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

Updated on 2026-07-29 at 15:53:54 +0000
