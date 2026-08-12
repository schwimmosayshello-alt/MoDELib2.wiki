---
title: DislocationDynamics/DislocationNetworkRemesh.h

---

# DislocationDynamics/DislocationNetworkRemesh.h



## Namespaces

| Name           |
| -------------- |
| **[model](namespacemodel)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[model::DislocationNetworkRemesh](classmodel_1_1_dislocation_network_remesh)** <br>Class template that handles the nodal remesh of the [DislocationNetwork](classmodel_1_1_dislocation_network).  |




## Source code

```cpp
/* This file is part of MoDELib, the Mechanics Of Defects Evolution Library.
 *
 *
 * MoDELib is distributed without any warranty under the
 * GNU General Public License (GPL) v2 <http://www.gnu.org/licenses/>.
 */

#ifndef model_DislocationNetworkRemesh_h_
#define model_DislocationNetworkRemesh_h_

#include <DislocationDynamicsModule.h>

namespace model
{
    
    template <typename DislocationNetworkType>
    class DislocationNetworkRemesh
    {
        
        typedef TypeTraits<DislocationNetworkType> TraitsType;
        static constexpr int dim=TraitsType::dim;
        typedef typename TraitsType::VectorDim VectorDim;
        typedef typename TraitsType::VectorLowerDim VectorLowerDim;

        
        DislocationNetworkType& DN;
        
    public:
        
        const double Lmax;
        const double Lmin;
        const double absoluteAreaThreshold;
        const double relativeAreaThreshold;
        const short unsigned int remeshFrequency;
        
        DislocationNetworkRemesh(DislocationNetworkType& DN_in);
        void remesh(const long int &runID);
        void remeshByRemoval();
        void remeshByExpansion();
        void contractBoundaryNodes(); //This function contracts boundary nodes if they are at the same position and share atleast one same neightbors
        void contract0chordSegments();
        void remove0AreaLoopAcrossBnd();
        void removeCollapsedLoops();
//        static double minMeshSize(const SimplicialMesh<dim> &mesh);
    };
    
} // namespace model
#endif
```


-------------------------------

Updated on 2026-08-12 at 15:55:22 +0000
