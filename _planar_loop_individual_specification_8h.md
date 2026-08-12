---
title: MicrostructureGeneration/PlanarLoopIndividualSpecification.h

---

# MicrostructureGeneration/PlanarLoopIndividualSpecification.h



## Namespaces

| Name           |
| -------------- |
| **[model](namespacemodel)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[model::PlanarLoopIndividualSpecification](structmodel_1_1_planar_loop_individual_specification)**  |




## Source code

```cpp
/* This file is part of MoDELib, the Mechanics Of Defects Evolution Library.
 *
 *
 * MoDELib is distributed without any warranty under the
 * GNU General Public License (GPL) v2 <http://www.gnu.org/licenses/>.
 */

#ifndef model_PlanarLoopIndividualSpecification_H_
#define model_PlanarLoopIndividualSpecification_H_


#include <string>
#include <vector>
#include <Eigen/Dense>

#include <MicrostructureSpecificationBase.h>

namespace model
{
    struct PlanarLoopIndividualSpecification : public MicrostructureSpecificationBase
    {
        
        typedef Eigen::Matrix<double,3,1> VectorDim;
        
        Eigen::Matrix<double,Eigen::Dynamic,3> loopPoints;
        VectorDim burgers;
        VectorDim normal;
        bool allowOutside;
        bool allowOverlap;
        
        PlanarLoopIndividualSpecification();
        PlanarLoopIndividualSpecification(const std::string& fileName);
    };
}
#endif
```


-------------------------------

Updated on 2026-08-12 at 16:16:28 +0000
