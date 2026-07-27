---
title: MicrostructureGenerator/tools/MicrostructureGenerator/MicrostructureGenerator.cpp

---

# MicrostructureGenerator/tools/MicrostructureGenerator/MicrostructureGenerator.cpp



## Functions

|                | Name           |
| -------------- | -------------- |
| int | **[main](Files/tools_2_microstructure_generator_2_microstructure_generator_8cpp.md#function-main)**(int argc, char ** argv) |


## Functions Documentation

### function main

```cpp
int main(
    int argc,
    char ** argv
)
```




## Source code

```cpp
/* This file is part of MODEL, the Mechanics Of Defect Evolution Library.
 *
 * Copyright (C) 2015 by Giacomo Po <gpo@ucla.edu>.
 *
 * model is distributed without any warranty under the
 * GNU General Public License (GPL) v2 <http://www.gnu.org/licenses/>.
 */

#include <DislocationDynamicsBase.h>
#include <MicrostructureGenerator.h>

using namespace model;

int main(int argc, char** argv)
{
#ifdef _MODEL_PYBIND11_ // COMPILED WITH PYBIND11
    pybind11::scoped_interpreter guard{};
#endif
    
    const std::string folderName(argc>1? std::string(argv[1]) : "./");
    
    DislocationDynamicsBase<3> ddBase(folderName);
    MicrostructureGenerator mg(ddBase);
    mg.readMicrostructureFile();
    mg.writeConfigFiles(0);
    
    return 0;
}
```


-------------------------------

Updated on 2026-07-27 at 18:56:11 +0000
