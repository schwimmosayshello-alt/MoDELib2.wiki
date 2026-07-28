---
title: Utilities/InstanceCount.h

---

# Utilities/InstanceCount.h



## Namespaces

| Name           |
| -------------- |
| **[model](Namespaces/namespacemodel.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[model::InstanceCount](Classes/classmodel_1_1_instance_count.md)** <br>[A](Classes/class_a.md) class template that implements a counter of the number of instances of Derived type that are created at runtime. It also provides a unique increasing static identifier (sID) for each instance.  |




## Source code

```cpp
/* This file is part of MoDELib, the Mechanics Of Defects Evolution Library.
 *
 *
 * MoDELib is distributed without any warranty under the 
 * GNU General Public License (GPL) v2 <http://www.gnu.org/licenses/>.
 */

#ifndef model_InstanceCount_H_
#define model_InstanceCount_H_

//#include <modelMacros.h> // model_checkInput

namespace model
{
        
        /************************************************************/  
        /************************************************************/
        template<typename Derived>
        class InstanceCount
    {

                
                // The incremental counters
                static size_t count;
                
        public:
                

                
        /**********************************************************************/
                InstanceCount()
        {
            count+=1;
                }
                
        /**********************************************************************/
                InstanceCount(const InstanceCount&) 
        {
            count+=1;
                }
        
        /**********************************************************************/
        ~InstanceCount()
        {
            count-=1;
        }
        
        /**********************************************************************/
        static size_t& counter()
        {
            return count;
        }
                

                

                
        };
        
        template<typename Derived>
        size_t InstanceCount<Derived>::count = 0;
        
} // namespace model
#endif
```


-------------------------------

Updated on 2026-07-28 at 14:36:37 +0000
