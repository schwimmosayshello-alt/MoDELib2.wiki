---

![Diagram](images/classmodel_1_1_v_t_k_generator__inherit__graph.jpg)
title: model::VTKGenerator

---

# model::VTKGenerator






`#include <VTKGenerator.h>`

Inherits from MicrostructureGeneratorBase

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[VTKGenerator](classmodel_1_1_v_t_k_generator#function-vtkgenerator)**(const [std::string](triangle_8cpp#variable-string) & fileName) |
| void | **[generateIndividual](classmodel_1_1_v_t_k_generator#function-generateindividual)**([MicrostructureGenerator](classmodel_1_1_microstructure_generator) & mg) override |
| void | **[generateDensity](classmodel_1_1_v_t_k_generator#function-generatedensity)**([MicrostructureGenerator](classmodel_1_1_microstructure_generator) & mg) override |

## Public Functions Documentation

### function VTKGenerator

```cpp
VTKGenerator(
    const std::string & fileName
)
```


### function generateIndividual

```cpp
void generateIndividual(
    MicrostructureGenerator & mg
) override
```


### function generateDensity

```cpp
void generateDensity(
    MicrostructureGenerator & mg
) override
```


-------------------------------

Updated on 2026-08-28 at 17:54:00 +0000
