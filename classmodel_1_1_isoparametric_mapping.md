---

![Diagram](images/classmodel_1_1_isoparametric_mapping__coll__graph.jpg)
title: model::IsoparametricMapping
summary: Class template that defines the isoparametric coordinate transformation between actual and standared domain. 

---

# model::IsoparametricMapping



Class template that defines the isoparametric coordinate transformation between actual and standared domain.  [More...](#detailed-description)


`#include <IsoparametricMapping.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[IsoparametricMapping](classmodel_1_1_isoparametric_mapping#function-isoparametricmapping)**(const ElementType & ele_in) |
| Eigen::Matrix< double, dim, 1 > | **[position](classmodel_1_1_isoparametric_mapping#function-position)**(const Eigen::Matrix< double, 1, dim+1 > & bary) const |
| Eigen::Matrix< double, dim, dim > | **[Fs](classmodel_1_1_isoparametric_mapping#function-fs)**(const Eigen::Matrix< double, 1, dim+1 > & bary) const |
| double | **[J](classmodel_1_1_isoparametric_mapping#function-j)**(const Eigen::Matrix< double, 1, dim+1 > & bary) const |
| double | **[absJ](classmodel_1_1_isoparametric_mapping#function-absj)**(const Eigen::Matrix< double, 1, dim+1 > & bary) const |
| Eigen::Matrix< double, dim, dim > | **[Gs](classmodel_1_1_isoparametric_mapping#function-gs)**(const Eigen::Matrix< double, 1, dim+1 > & bary) const |
| Eigen::Matrix< double, dim, 1 > | **[jGN](classmodel_1_1_isoparametric_mapping#function-jgn)**(const Eigen::Matrix< double, 1, dim+1 > & bary, const int & n) const |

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

Updated on 2026-07-29 at 15:53:54 +0000
