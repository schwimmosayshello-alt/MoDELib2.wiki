---

![Diagram](images/classmodel_1_1_model_m_p_ibase__inherit__graph.jpg)
title: model::ModelMPIbase

---

# model::ModelMPIbase






`#include <ModelMPIbase.h>`

Inherited by [model::ParticleSystemParallel< _ParticleType >](classmodel_1_1_particle_system_parallel)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[ModelMPIbase](classmodel_1_1_model_m_p_ibase#function-modelmpibase)**(int argc, char * argv[]) |
| | **[ModelMPIbase](classmodel_1_1_model_m_p_ibase#function-modelmpibase)**() |
| | **[~ModelMPIbase](classmodel_1_1_model_m_p_ibase#function-~modelmpibase)**() |
| void | **[initMPI](classmodel_1_1_model_m_p_ibase#function-initmpi)**(int argc, char * argv[]) |
| const int & | **[mpiRank](classmodel_1_1_model_m_p_ibase#function-mpirank)**() |
| const int & | **[mpiProcs](classmodel_1_1_model_m_p_ibase#function-mpiprocs)**() |
| const int & | **[mpiInitialized](classmodel_1_1_model_m_p_ibase#function-mpiinitialized)**() |
| const [std::string](triangle_8cpp#variable-string) & | **[processorName](classmodel_1_1_model_m_p_ibase#function-processorname)**() |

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

Updated on 2026-08-12 at 16:23:40 +0000
