---
title: DislocationDynamics/DislocationVelocitySolverBase.h

---

# DislocationDynamics/DislocationVelocitySolverBase.h



## Namespaces

| Name           |
| -------------- |
| **[model](Namespaces/namespacemodel.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[model::DislocationVelocitySolverBase](Classes/structmodel_1_1_dislocation_velocity_solver_base.md)**  |




## Source code

```cpp
/* This file is part of MoDELib, the Mechanics Of Defects Evolution Library.
 *
 *
 * MoDELib is distributed without any warranty under the
 * GNU General Public License (GPL) v2 <http://www.gnu.org/licenses/>.
 */

#ifndef model_DislocationVelocitySolverBase_h_
#define model_DislocationVelocitySolverBase_h_

#include <memory>
#include <Eigen/Dense>
#include <DislocationDynamicsModule.h>

namespace model
{
    
    template <typename DislocationNetworkType>
    struct DislocationVelocitySolverBase
    {
        const DislocationNetworkType& DN;

        DislocationVelocitySolverBase(const DislocationNetworkType& );
        virtual ~DislocationVelocitySolverBase() = default;

        virtual Eigen::VectorXd getNodeVelocities() const = 0;
    };
    
}
#endif
```


-------------------------------

Updated on 2026-07-28 at 14:46:05 +0000
