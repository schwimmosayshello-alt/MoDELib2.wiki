---
title: Utilities/NumericPrecision.h

---

# Utilities/NumericPrecision.h



## Namespaces

| Name           |
| -------------- |
| **[model](Namespaces/namespacemodel.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[model::NumericPrecision](Classes/structmodel_1_1_numeric_precision.md)**  |
| struct | **[model::NumericPrecision< double >](Classes/structmodel_1_1_numeric_precision_3_01double_01_4.md)**  |
| struct | **[model::NumericPrecision< float >](Classes/structmodel_1_1_numeric_precision_3_01float_01_4.md)**  |




## Source code

```cpp
/* This file is part of MoDELib, the Mechanics Of Defects Evolution Library.
 *
 *
 * MoDELib is distributed without any warranty under the 
 * GNU General Public License (GPL) v2 <http://www.gnu.org/licenses/>.
 */

#ifndef model_NumericPrecision_H_
#define model_NumericPrecision_H_

#include <cfloat>

namespace model
{
        
    template<typename T>
    struct NumericPrecision
    {
        static constexpr T epsilon=DBL_EPSILON;
    };

    template<>
    struct NumericPrecision<double>
    {
        static constexpr double epsilon=DBL_EPSILON;
    };

    
    template<>
    struct NumericPrecision<float>
    {
        static constexpr double epsilon=FLT_EPSILON;
    };

} // namespace model
#endif
```


-------------------------------

Updated on 2026-07-28 at 14:46:05 +0000
