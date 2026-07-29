---
title: Utilities/EnvVariable.h

---

# Utilities/EnvVariable.h



## Namespaces

| Name           |
| -------------- |
| **[model](namespacemodel)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[model::EnvVariable](structmodel_1_1_env_variable)** <br>[A](class_a) simple class used to extract environment variables.  |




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

Updated on 2026-07-29 at 15:48:50 +0000
