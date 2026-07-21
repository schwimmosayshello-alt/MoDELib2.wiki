---
title: model::EnvVariable
summary: A simple class used to extract environment variables. 

---

# model::EnvVariable



[A](Classes/class_a.md) simple class used to extract environment variables.  [More...](#detailed-description)


`#include <EnvVariable.h>`

Inherits from std::string

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [std::string](Files/triangle_8cpp.md#variable-string) | **[getVariable](Classes/structmodel_1_1_env_variable.md#function-getvariable)**(const [std::string](Files/triangle_8cpp.md#variable-string) & varname) |
| | **[EnvVariable](Classes/structmodel_1_1_env_variable.md#function-envvariable)**(const [std::string](Files/triangle_8cpp.md#variable-string) & varname) |

## Detailed Description

```cpp
struct model::EnvVariable;
```

[A](Classes/class_a.md) simple class used to extract environment variables. 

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

Updated on 2026-07-21 at 19:07:55 +0000