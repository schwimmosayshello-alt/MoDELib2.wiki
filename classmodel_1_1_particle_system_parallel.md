---
title: model::ParticleSystemParallel
summary: Parallel Version (openMPI + openMP) 

---

# model::ParticleSystemParallel



Parallel Version (openMPI + openMP)  [More...](#detailed-description)


`#include <ParticleSystemParallel.h>`

Inherits from [model::ParticleSystemBase< _ParticleType >](Classes/classmodel_1_1_particle_system_base.md), [model::ModelMPIbase](Classes/classmodel_1_1_model_m_p_ibase.md), std::deque< _ParticleType >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [ParticleSystemBaseType::SpatialCellType](Classes/classmodel_1_1_particle_system_base.md#typedef-spatialcelltype) | **[SpatialCellType](Classes/classmodel_1_1_particle_system_parallel.md#typedef-spatialcelltype)**  |
| typedef [ParticleSystemBaseType::ParticleContainerType](Classes/classmodel_1_1_particle_system_base.md#typedef-particlecontainertype) | **[ParticleContainerType](Classes/classmodel_1_1_particle_system_parallel.md#typedef-particlecontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[ParticleSystemParallel](Classes/classmodel_1_1_particle_system_parallel.md#function-particlesystemparallel)**(int argc, char * argv[]) |
| | **[ParticleSystemParallel](Classes/classmodel_1_1_particle_system_parallel.md#function-particlesystemparallel)**() |
| template <typename ... AdditionalConstructorTypes\> <br>[ParticleType](Classes/classmodel_1_1_particle_system_base.md#typedef-particletype) * | **[addParticle](Classes/classmodel_1_1_particle_system_parallel.md#function-addparticle)**(const typename [ParticleSystemBaseType::PositionType](Classes/classmodel_1_1_particle_system_base.md#typedef-positiontype) & p, const AdditionalConstructorTypes &... args) |
| template <typename FieldType ,typename... OtherSourceTypes\> <br>void | **[computeNeighborField](Classes/classmodel_1_1_particle_system_parallel.md#function-computeneighborfield)**(const OtherSourceTypes &... otherSources) |
| template <typename OtherParticleType ,typename FieldType ,typename... OtherSourceTypes\> <br>void | **[computeField](Classes/classmodel_1_1_particle_system_parallel.md#function-computefield)**(std::deque< OtherParticleType > & fpDeq, const OtherSourceTypes &... otherSources) const |
| template <typename OtherParticleType ,typename FieldType ,typename... OtherSourceTypes\> <br>void | **[computeField](Classes/classmodel_1_1_particle_system_parallel.md#function-computefield)**(OtherParticleType & part, const OtherSourceTypes &... otherSources) const |

## Friends

|                | Name           |
| -------------- | -------------- |
| T & | **[operator<<](Classes/classmodel_1_1_particle_system_parallel.md#friend-operator<<)**(T & os, const [ParticleContainerType](Classes/classmodel_1_1_particle_system_base.md#typedef-particlecontainertype) & pS)  |

## Additional inherited members

**Public Types inherited from [model::ParticleSystemBase< _ParticleType >](Classes/classmodel_1_1_particle_system_base.md)**

|                | Name           |
| -------------- | -------------- |
| typedef _ParticleType::PositionType | **[PositionType](Classes/classmodel_1_1_particle_system_base.md#typedef-positiontype)**  |

**Public Functions inherited from [model::ParticleSystemBase< _ParticleType >](Classes/classmodel_1_1_particle_system_base.md)**

|                | Name           |
| -------------- | -------------- |
| void | **[clearParticles](Classes/classmodel_1_1_particle_system_base.md#function-clearparticles)**() |
| const [ParticleContainerType](Classes/classmodel_1_1_particle_system_base.md#typedef-particlecontainertype) & | **[particles](Classes/classmodel_1_1_particle_system_base.md#function-particles)**() const |
| const SpatialCellObserverType::CellMapType & | **[cells](Classes/classmodel_1_1_particle_system_base.md#function-cells)**() const |
| void | **[setCellSize](Classes/classmodel_1_1_particle_system_base.md#function-setcellsize)**(const double & cellSize) |

**Public Functions inherited from [model::ModelMPIbase](Classes/classmodel_1_1_model_m_p_ibase.md)**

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


## Detailed Description

```cpp
template <typename _ParticleType >
class model::ParticleSystemParallel;
```

Parallel Version (openMPI + openMP) 
## Public Types Documentation

### typedef SpatialCellType

```cpp
typedef ParticleSystemBaseType::SpatialCellType model::ParticleSystemParallel< _ParticleType >::SpatialCellType;
```


### typedef ParticleContainerType

```cpp
typedef ParticleSystemBaseType::ParticleContainerType model::ParticleSystemParallel< _ParticleType >::ParticleContainerType;
```


## Public Functions Documentation

### function ParticleSystemParallel

```cpp
inline ParticleSystemParallel(
    int argc,
    char * argv[]
)
```


### function ParticleSystemParallel

```cpp
inline ParticleSystemParallel()
```


### function addParticle

```cpp
template <typename ... AdditionalConstructorTypes>
inline ParticleType * addParticle(
    const typename ParticleSystemBaseType::PositionType & p,
    const AdditionalConstructorTypes &... args
)
```


Adds a ParticleType particle with position p and an arbitrary (variadic) number of additional constructor parameters.


### function computeNeighborField

```cpp
template <typename FieldType ,
typename... OtherSourceTypes>
inline void computeNeighborField(
    const OtherSourceTypes &... otherSources
)
```


Compute nearest-neighbor particle interaction according to FieldType the number of interactions computed


This member function performs the following operations:

-1 Partitioning: -1.1 creates a [LPTpartitioner](Classes/classmodel_1_1_l_p_tpartitioner.md)

-1.2 populate the [LPTpartitioner](Classes/classmodel_1_1_l_p_tpartitioner.md) using the particles stored in *this

-1.3 partition particles among MPI processes

4- syncronize FieldType::resultVector among processors


### function computeField

```cpp
template <typename OtherParticleType ,
typename FieldType ,
typename... OtherSourceTypes>
inline void computeField(
    std::deque< OtherParticleType > & fpDeq,
    const OtherSourceTypes &... otherSources
) const
```


Compute nearest-neighbor particle interaction according to FieldType the number of interactions computed


Syncronize FieldType::resultVector among processors


### function computeField

```cpp
template <typename OtherParticleType ,
typename FieldType ,
typename... OtherSourceTypes>
inline void computeField(
    OtherParticleType & part,
    const OtherSourceTypes &... otherSources
) const
```


part

otherSourcescomputes the field FieldType for the only particle part, without parallelization


## Friends

### friend operator<<

```cpp
friend T & operator<<(
    T & os,

    const ParticleContainerType & pS
);
```


Operator << use ParticleType specific << operator


-------------------------------

Updated on 2026-07-28 at 15:02:38 +0000