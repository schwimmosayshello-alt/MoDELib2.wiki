---
title: DislocationMobilities/DislocationMobilitySelector.h

---

# DislocationMobilities/DislocationMobilitySelector.h



## Namespaces

| Name           |
| -------------- |
| **[model](Namespaces/namespacemodel.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[model::DislocationMobilitySelector](Classes/structmodel_1_1_dislocation_mobility_selector.md)**  |




## Source code

```cpp
/* This file is part of MoDELib, the Mechanics Of Defects Evolution Library.
 *
 *
 * MoDELib is distributed without any warranty under the
 * GNU General Public License (GPL) v2 <http://www.gnu.org/licenses/>.
 */

#ifndef _model_DislocationMobilitySelector_h_
#define _model_DislocationMobilitySelector_h_

#include <string>
#include <memory>
#include <DislocationMobility.h>
#include <DislocationMobilityBase.h>
//#include <DislocationMobilityFCC.h>
//#include <DislocationMobilityBCC.h>
//#include <DislocationMobilityHEXbasal.h>
//#include <DislocationMobilityHEXprismatic.h>
//#include <DislocationMobilityHEXpyramidal.h>
//#include <DislocationMobilityPy.h>

namespace model
{
    
    struct DislocationMobilitySelector
    {
        
//        const std::string defaultStr;
//        
//        DislocationMobilitySelector(const std::string& defaultStr_in);
//                
//        std::shared_ptr<DislocationMobilityBase> getMobility(const std::string& dislocationMobilityType,
//                                                             const PolycrystallineMaterialBase& material) const;
        
//        DislocationMobilitySelector(const std::string& inputStr);
                
        std::shared_ptr<DislocationMobility> getMobility(const PolycrystallineMaterialBase& material,
                                                         const std::string& tag) const;
        
        std::shared_ptr<DislocationMobilityBase> getMobilityBase(const PolycrystallineMaterialBase& material,
                                                                 const std::string& tag) const;

        
    };
    
    
}
#endif
```


-------------------------------

Updated on 2026-07-28 at 14:36:37 +0000
