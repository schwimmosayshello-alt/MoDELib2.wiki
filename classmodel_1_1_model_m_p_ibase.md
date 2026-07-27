---
title: model::ModelMPIbase

---

# model::ModelMPIbase






`#include <ModelMPIbase.h>`

Inherited by [model::ParticleSystemParallel< _ParticleType >](Classes/classmodel_1_1_particle_system_parallel.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[ModelMPIbase](Classes/classmodel_1_1_model_m_p_ibase.md#function-modelmpibase)**(int argc, char * argv[]) |
| | **[ModelMPIbase](Classes/classmodel_1_1_model_m_p_ibase.md#function-modelmpibase)**() |
| | **[~ModelMPIbase](Classes/classmodel_1_1_model_m_p_ibase.md#function-~modelmpibase)**() |
| void | **[initMPI](Classes/classmodel_1_1_model_m_p_ibase.md#function-initmpi)**(int argc, char * argv[]) |
| const int & | **[mpiRank](Classes/classmodel_1_1_model_m_p_ibase.md#function-mpirank)**() |
| const int & | **[mpiProcs](Classes/classmodel_1_1_model_m_p_ibase.md#function-mpiprocs)**() |
| const int & | **[mpiInitialized](Classes/classmodel_1_1_model_m_p_ibase.md#function-mpiinitialized)**() |
| const [std::string](Files/triangle_8cpp.md#variable-string) & | **[processorName](Classes/classmodel_1_1_model_m_p_ibase.md#function-processorname)**() |

## Public Functions Documentation

### function ModelMPIbase

```cpp
inline ModelMPIbase(
    int argc,
    char * argv[]
)
```


Constructor


### function ModelMPIbase

```cpp
inline ModelMPIbase()
```


### function ~ModelMPIbase

```cpp
inline ~ModelMPIbase()
```


Destructor


### function initMPI

```cpp
static inline void initMPI(
    int argc,
    char * argv[]
)
```


### function mpiRank

```cpp
static inline const int & mpiRank()
```


### function mpiProcs

```cpp
static inline const int & mpiProcs()
```


### function mpiInitialized

```cpp
static inline const int & mpiInitialized()
```


### function processorName

```cpp
static inline const std::string & processorName()
```


-------------------------------

Updated on 2026-07-27 at 18:56:10 +0000