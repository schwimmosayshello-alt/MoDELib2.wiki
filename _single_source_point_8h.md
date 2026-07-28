---
title: ParticleInteraction/SingleSourcePoint.h

---

# ParticleInteraction/SingleSourcePoint.h



## Namespaces

| Name           |
| -------------- |
| **[model](Namespaces/namespacemodel.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[model::SingleSourcePoint](Classes/structmodel_1_1_single_source_point.md)**  |




## Source code

```cpp
/* This file is part of MoDELib, the Mechanics Of Defects Evolution Library.
 *
 *
 * MODEL is distributed without any warranty under the
 * GNU General Public License (GPL) v2 <http://www.gnu.org/licenses/>.
 */

#ifndef _model_SingleSourcePoint_h
#define _model_SingleSourcePoint_h

#include <SpatialCellParticle.h>


namespace model
{

    
    
    // template specialization: one or more fields
    template<typename Derived,
    /*    */ typename FieldType>
    struct SingleSourcePoint
    {
        
        bool enabled;

        SingleSourcePoint(const bool& enb) :
        /* base init */ enabled(enb)
        {
            
        }
    };
    
    
    
} // end namespace
#endif
```


-------------------------------

Updated on 2026-07-28 at 14:36:37 +0000
