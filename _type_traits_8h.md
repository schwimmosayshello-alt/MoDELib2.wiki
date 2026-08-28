---
title: Utilities/TypeTraits.h

---

# Utilities/TypeTraits.h



## Namespaces

| Name           |
| -------------- |
| **[model](namespacemodel)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[model::TypeTraits](structmodel_1_1_type_traits)**  |




## Source code

```cpp
/* This file is part of MoDELib, the Mechanics Of Defects Evolution Library.
 *
 *
 * MoDELib is distributed without any warranty under the 
 * GNU General Public License (GPL) v2 <http://www.gnu.org/licenses/>.
 */


#ifndef model_TYPETRAITS_H_
#define model_TYPETRAITS_H_

#include <assert.h>

namespace model
{
        
        template <typename T>
        struct TypeTraits
    {
                
                TypeTraits()
        {
                        assert(0 && "YOU MUST DEFINE A TypeTraits SPECIALIZATION FOR YOUR CLASS.");
                }
        };
        
}
#endif
```


-------------------------------

Updated on 2026-08-28 at 17:55:29 +0000
