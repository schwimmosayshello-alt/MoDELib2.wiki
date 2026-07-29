---

![Diagram](images/structmodel_1_1_particle_system__inherit__graph.jpg)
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
| | **[ParticleSystem](structmodel_1_1_particle_system#function-particlesystem)**() |
| | **[ParticleSystem](structmodel_1_1_particle_system#function-particlesystem)**(int argc, char * argv[]) |
| | **[ParticleSystem](structmodel_1_1_particle_system#function-particlesystem)**(int argc, char * argv[]) |
| void | **[initMPI](structmodel_1_1_particle_system#function-initmpi)**(int argc, char * argv[]) |

## Detailed Description

```cpp
template <typename _ParticleType >
struct model::ParticleSystem;
```

Class template that stores _ParticleType objects organized in SpatialCell(s) and computes nearest-neighbor and far-field interactions among them. 

[ParticleSystem](structmodel_1_1_particle_system) can be compiled in serial and parallel version, depending whether _MODEL_MPI_ is defined or not. 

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

Updated on 2026-07-29 at 15:56:19 +0000
