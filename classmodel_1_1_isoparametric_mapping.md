---
title: model::IsoparametricMapping
summary: Class template that defines the isoparametric coordinate transformation between actual and standared domain. 

---

# model::IsoparametricMapping



Class template that defines the isoparametric coordinate transformation between actual and standared domain.  [More...](#detailed-description)


`#include <IsoparametricMapping.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[IsoparametricMapping](Classes/classmodel_1_1_isoparametric_mapping.md#function-isoparametricmapping)**(const ElementType & ele_in) |
| Eigen::Matrix< double, dim, 1 > | **[position](Classes/classmodel_1_1_isoparametric_mapping.md#function-position)**(const Eigen::Matrix< double, 1, dim+1 > & bary) const |
| Eigen::Matrix< double, dim, dim > | **[Fs](Classes/classmodel_1_1_isoparametric_mapping.md#function-fs)**(const Eigen::Matrix< double, 1, dim+1 > & bary) const |
| double | **[J](Classes/classmodel_1_1_isoparametric_mapping.md#function-j)**(const Eigen::Matrix< double, 1, dim+1 > & bary) const |
| double | **[absJ](Classes/classmodel_1_1_isoparametric_mapping.md#function-absj)**(const Eigen::Matrix< double, 1, dim+1 > & bary) const |
| Eigen::Matrix< double, dim, dim > | **[Gs](Classes/classmodel_1_1_isoparametric_mapping.md#function-gs)**(const Eigen::Matrix< double, 1, dim+1 > & bary) const |
| Eigen::Matrix< double, dim, 1 > | **[jGN](Classes/classmodel_1_1_isoparametric_mapping.md#function-jgn)**(const Eigen::Matrix< double, 1, dim+1 > & bary, const int & n) const |

## Detailed Description

```cpp
template <typename ElementType >
class model::IsoparametricMapping;
```

Class template that defines the isoparametric coordinate transformation between actual and standared domain. 
## Public Functions Documentation

### function IsoparametricMapping

```cpp
inline IsoparametricMapping(
    const ElementType & ele_in
)
```


### function position

```cpp
inline Eigen::Matrix< double, dim, 1 > position(
    const Eigen::Matrix< double, 1, dim+1 > & bary
) const
```


barythe vector of baricentric coordinates 

the position in the actual domain corresponding to bary.


### function Fs

```cpp
inline Eigen::Matrix< double, dim, dim > Fs(
    const Eigen::Matrix< double, 1, dim+1 > & bary
) const
```


barythe vector of baricentric coordinates 

the Jacobian matrix dx_i / ds_j, evaulated at bary.


### function J

```cpp
inline double J(
    const Eigen::Matrix< double, 1, dim+1 > & bary
) const
```


barythe vector of baricentric coordinates 

the absolute value of the determinant of the Jacobian matrix dx_i / ds_j, evaulated at bary.


### function absJ

```cpp
inline double absJ(
    const Eigen::Matrix< double, 1, dim+1 > & bary
) const
```


barythe vector of baricentric coordinates 

the absolute value of the determinant of the Jacobian matrix dx_i / ds_j, evaulated at bary.


### function Gs

```cpp
inline Eigen::Matrix< double, dim, dim > Gs(
    const Eigen::Matrix< double, 1, dim+1 > & bary
) const
```


barythe vector of baricentric coordinates 

the inverse Jacobian matrix ds_i / dx_j, evaulated at bary.


### function jGN

```cpp
inline Eigen::Matrix< double, dim, 1 > jGN(
    const Eigen::Matrix< double, 1, dim+1 > & bary,
    const int & n
) const
```


-------------------------------

Updated on 2026-07-23 at 17:38:50 +0000