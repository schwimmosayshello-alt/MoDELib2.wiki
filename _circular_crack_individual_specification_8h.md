---
title: MicrostructureGeneration/CircularCrackIndividualSpecification.h

---

# MicrostructureGeneration/CircularCrackIndividualSpecification.h



## Namespaces

| Name           |
| -------------- |
| **[model](Namespaces/namespacemodel.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[model::CircularCrackIndividualSpecification](Classes/structmodel_1_1_circular_crack_individual_specification.md)**  |




## Source code

```cpp
/* This file is part of MoDELib, the Mechanics Of Defects Evolution Library.
 *
 *
 * MoDELib is distributed without any warranty under the
 * GNU General Public License (GPL) v2 <http://www.gnu.org/licenses/>.
 */

#ifndef model_CircularCrackIndividualSpecification_H_
#define model_CircularCrackIndividualSpecification_H_


#include <string>
#include <vector>
#include <Eigen/Dense>

#include <MicrostructureSpecificationBase.h>

namespace model
{
    struct CircularCrackIndividualSpecification : public MicrostructureSpecificationBase
    {
        
        typedef Eigen::Matrix<double,3,1> VectorDim;
        
        std::vector<double> radii;
        std::vector<int> nodesNumbers;
        std::vector<double> meshSizes;
        Eigen::Matrix<double,Eigen::Dynamic,3> centers;
        Eigen::Matrix<double,Eigen::Dynamic,3> normals;
        
        CircularCrackIndividualSpecification();
        CircularCrackIndividualSpecification(const std::string& fileName);
    };
}
#endif
```


-------------------------------

Updated on 2026-07-21 at 19:07:56 +0000
