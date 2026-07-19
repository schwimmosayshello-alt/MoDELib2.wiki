---
title: MicrostructureGeneration/SphericalInclusionDensitySpecification.h

---

# MicrostructureGeneration/SphericalInclusionDensitySpecification.h



## Namespaces

| Name           |
| -------------- |
| **[model](Namespaces/namespacemodel.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[model::SphericalInclusionDensitySpecification](Classes/structmodel_1_1_spherical_inclusion_density_specification.md)**  |




## Source code

```cpp
/* This file is part of MoDELib, the Mechanics Of Defects Evolution Library.
 *
 *
 * MoDELib is distributed without any warranty under the
 * GNU General Public License (GPL) v2 <http://www.gnu.org/licenses/>.
 */

#ifndef model_SphericalInclusionDensitySpecification_H_
#define model_SphericalInclusionDensitySpecification_H_


#include <string>
#include <vector>
#include <Eigen/Dense>

#include <MicrostructureSpecificationBase.h>

namespace model
{
    struct SphericalInclusionDensitySpecification : public MicrostructureSpecificationBase
    {
        
        static constexpr int dim=3;
        
        double targetDensity;
        double diameterLognormalDistribution_M;
        double diameterLognormalDistribution_S;
        double diameterLognormalDistribution_A;
        Eigen::Matrix<double,1,dim*dim> transformationEigenDistortion;
        Eigen::Matrix<double,1,dim> patternVector_SI;
        bool allowOverlap;
        bool allowOutside;
        double velocityReductionFactor;
        int phaseID;

        SphericalInclusionDensitySpecification();
        SphericalInclusionDensitySpecification(const std::string& fileName);
    };
}
#endif
```


-------------------------------

Updated on 2026-07-19 at 19:11:59 +0000
