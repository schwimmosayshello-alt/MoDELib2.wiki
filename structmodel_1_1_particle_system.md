---
title: model::ParticleSystem
summary: Class template that stores _ParticleType objects organized in SpatialCell(s) and computes nearest-neighbor and far-field interactions among them. 

---

# model::ParticleSystem



Class template that stores _ParticleType objects organized in SpatialCell(s) and computes nearest-neighbor and far-field interactions among them.  [More...](#detailed-description)


`#include <ParticleSystem.h>`

Inherits from ifdef _MODEL_MPI_ public ParticleSystemParallel< _ParticleType >else public ParticleSystemSerial< _ParticleType >endif

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[ParticleSystem](Classes/structmodel_1_1_particle_system.md#function-particlesystem)**() |
| | **[ParticleSystem](Classes/structmodel_1_1_particle_system.md#function-particlesystem)**(int argc, char * argv[]) |
| | **[ParticleSystem](Classes/structmodel_1_1_particle_system.md#function-particlesystem)**(int argc, char * argv[]) |
| void | **[initMPI](Classes/structmodel_1_1_particle_system.md#function-initmpi)**(int argc, char * argv[]) |

## Detailed Description

```cpp
template <typename _ParticleType >
struct model::ParticleSystem;
```

Class template that stores _ParticleType objects organized in SpatialCell(s) and computes nearest-neighbor and far-field interactions among them. 

[ParticleSystem](Classes/structmodel_1_1_particle_system.md) can be compiled in serial and parallel version, depending whether _MODEL_MPI_ is defined or not. 

## Public Functions Documentation

### function ParticleSystem

```cpp
inline ParticleSystem()
```


### function ParticleSystem

```cpp
inline ParticleSystem(
    int argc,
    char * argv[]
)
```


### function ParticleSystem

```cpp
inline ParticleSystem(
    int argc,
    char * argv[]
)
```


### function initMPI

```cpp
static inline void initMPI(
    int argc,
    char * argv[]
)
```


Dummy static function, does nothing


-------------------------------

Updated on 2026-07-23 at 17:34:06 +0000