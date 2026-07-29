---

![Diagram](images/structmodel_1_1_env_variable__inherit__graph.jpg)
title: model::EnvVariable
summary: A simple class used to extract environment variables. 

---

# model::EnvVariable



[A](class_a) simple class used to extract environment variables.  [More...](#detailed-description)


`#include <EnvVariable.h>`

Inherits from std::string

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [std::string](triangle_8cpp#variable-string) | **[getVariable](structmodel_1_1_env_variable#function-getvariable)**(const [std::string](triangle_8cpp#variable-string) & varname) |
| | **[EnvVariable](structmodel_1_1_env_variable#function-envvariable)**(const [std::string](triangle_8cpp#variable-string) & varname) |

## Detailed Description

```cpp
struct model::EnvVariable;
```

[A](class_a) simple class used to extract environment variables. 

Sample usage: 

```cpp
#include <iostream>
#include <EnvVariable.h>

int main(){
 model::EnvVariable ev("PATH");
 std::cout<<"PATH is "<<ev<<std::endl;
 return 0;
}
```

## Public Functions Documentation

### function getVariable

```cpp
static inline std::string getVariable(
    const std::string & varname
)
```


### function EnvVariable

```cpp
inline EnvVariable(
    const std::string & varname
)
```


-------------------------------

Updated on 2026-07-29 at 15:38:56 +0000
