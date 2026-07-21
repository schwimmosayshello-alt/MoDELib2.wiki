---
title: Lattices/RationalOrthogonalApproximation.h

---

# Lattices/RationalOrthogonalApproximation.h



## Namespaces

| Name           |
| -------------- |
| **[model](Namespaces/namespacemodel.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[model::RationalOrthogonalApproximation](Classes/classmodel_1_1_rational_orthogonal_approximation.md)**  |




## Source code

```cpp
/* This file is part of PIL, the Particle Interaction Library.
 *
 *
 * MODEL is distributed without any warranty under the
 * GNU General Public License (GPL) v2 <http://www.gnu.org/licenses/>.
 */

#ifndef model_RationalOrthogonalApproximation_h_
#define model_RationalOrthogonalApproximation_h_

#include <iostream>
#include <iomanip>
#include <cfloat> // FLT_EPSILON
#include <assert.h> // FLT_EPSILON
#include <utility>
#include <Eigen/Dense>
#include <Eigen/Geometry>

// #include <RoundEigen.h>


namespace model
{
    class RationalOrthogonalApproximation
    {
        
        /**********************************************************************/
        static std::pair<Eigen::Matrix<long int,3,3>,long int> compute(const double& angle,
                                                                       const Eigen::Matrix<double,3,1>& axis,
                                                                       const double& maxDen);
        
        const std::pair<Eigen::Matrix<long int,3,3>,long int> resultPair;
        
        
    public:
        
        const Eigen::Matrix<long int,3,3>& m;
        const long int& den;

        
        /**********************************************************************/
        RationalOrthogonalApproximation(const double& angle,
                                    const Eigen::Matrix<double,3,1>& axis,
                                    const long int& maxDen) ;
    };
    
}
#endif
```


-------------------------------

Updated on 2026-07-21 at 19:07:56 +0000
