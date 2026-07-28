---
title: Utilities/EnvVariable.h

---

# Utilities/EnvVariable.h



## Namespaces

| Name           |
| -------------- |
| **[model](Namespaces/namespacemodel.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[model::EnvVariable](Classes/structmodel_1_1_env_variable.md)** <br>[A](Classes/class_a.md) simple class used to extract environment variables.  |




## Source code

```cpp
/* This file is part of MoDELib, the Mechanics Of Defects Evolution Library.
 *
 *
 * MoDELib is distributed without any warranty under the 
 * GNU General Public License (GPL) v2 <http://www.gnu.org/licenses/>.
 */

#ifndef model_ENVVARIABLE_H_
#define model_ENVVARIABLE_H_

#include <cstdlib>
#include <string.h>
#include <assert.h>

namespace model {

        /************************************************************/  
        /************************************************************/
        struct EnvVariable : public std::string {
        
        /******************************/
        static std::string getVariable(const std::string& varname){
                const char *tmpvar = std::getenv (varname.c_str());
                assert(tmpvar!=0 && *tmpvar!='\0' && "FAILED TO GET ENVIRONMENT VARIABLE.");
                return tmpvar;
        }

        
        /******************************/
        EnvVariable(const std::string& varname) : std::string(getVariable(varname)) {}

        };

        /************************************************************/  
        /************************************************************/
} // namespace model
#endif
```


-------------------------------

Updated on 2026-07-28 at 14:46:05 +0000
