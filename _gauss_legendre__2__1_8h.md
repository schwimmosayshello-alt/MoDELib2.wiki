---
title: Quadrature/GaussLegendre_2_1.h

---

# Quadrature/GaussLegendre_2_1.h



## Namespaces

| Name           |
| -------------- |
| **[model](Namespaces/namespacemodel.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[model::GaussLegendre< 2, 1 >](Classes/structmodel_1_1_gauss_legendre_3_012_00_011_01_4.md)**  |




## Source code

```cpp
 /* This file is part of MoDELib, the Mechanics Of Defects Evolution Library. 
 * 
 * 
 * MoDELib is distributed without any warranty under the 
 * GNU General Public License (GPL) v2 <http://www.gnu.org/licenses/>. 
 */

#ifndef model_GAUSSLEGENDRE_2_1_H_
#define model_GAUSSLEGENDRE_2_1_H_

namespace model{

        template <>
        struct GaussLegendre<2,1>{
                static Eigen::Matrix<double,3,1> abcsissasAndWeights(){
                        Eigen::Matrix<double,1,3> aw;
                        aw<< 3.333333333333333e-01, 3.333333333333333e-01, 5.000000000000000e-01;
                        return aw.transpose();
                }
        };
/*************************************************/
} 
#endif 
```


-------------------------------

Updated on 2026-07-21 at 18:38:12 +0000
