---
title: Utilities/CRTP.h

---

# Utilities/CRTP.h



## Namespaces

| Name           |
| -------------- |
| **[model](Namespaces/namespacemodel.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[model::CRTP](Classes/classmodel_1_1_c_r_t_p.md)** <br>Implementation of the Curiously Recurring Template Pattern ([CRTP]()). [CRTP]() achieves static polyphormism by offerings access to the derived class within the base class.  |




## Source code

```cpp
/* This file is part of MoDELib, the Mechanics Of Defects Evolution Library.
 *
 *
 * MoDELib is distributed without any warranty under the 
 * GNU General Public License (GPL) v2 <http://www.gnu.org/licenses/>.
 */

#ifndef  model_CRTP_H_
#define model_CRTP_H_

namespace model {
                
                template <typename Derived>
                class CRTP
    {
                        
                protected:
                        
                        Derived&   derived() { return *static_cast<Derived*>(this); }
                        
                        Derived* p_derived() { return  static_cast<Derived*>(this); }
                        
                        const Derived&   derived() const { return *static_cast<const Derived*>(this); }
                        
            const Derived* p_derived() const { return  static_cast<const Derived*>(this); }
                        
                public:
                        CRTP(){
                        }
                                
                };
                
} // namespace model
#endif
```


-------------------------------

Updated on 2026-07-27 at 18:56:12 +0000
