---

![Diagram](images/classmodel_1_1_particle_system_parallel__inherit__graph.jpg)
title: model::ParticleSystemParallel
summary: Parallel Version (openMPI + openMP) 

---

# model::ParticleSystemParallel



Parallel Version (openMPI + openMP)  [More...](#detailed-description)


`#include <ParticleSystemParallel.h>`

Inherits from [model::ParticleSystemBase< _ParticleType >](classmodel_1_1_particle_system_base), [model::ModelMPIbase](classmodel_1_1_model_m_p_ibase), std::deque< _ParticleType >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [ParticleSystemBaseType::SpatialCellType](classmodel_1_1_particle_system_base#typedef-spatialcelltype) | **[SpatialCellType](classmodel_1_1_particle_system_parallel#typedef-spatialcelltype)**  |
| typedef [ParticleSystemBaseType::ParticleContainerType](classmodel_1_1_particle_system_base#typedef-particlecontainertype) | **[ParticleContainerType](classmodel_1_1_particle_system_parallel#typedef-particlecontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[ParticleSystemParallel](classmodel_1_1_particle_system_parallel#function-particlesystemparallel)**(int argc, char * argv[]) |
| | **[ParticleSystemParallel](classmodel_1_1_particle_system_parallel#function-particlesystemparallel)**() |
| template <typename ... AdditionalConstructorTypes\> <br>[ParticleType](classmodel_1_1_particle_system_base#typedef-particletype) * | **[addParticle](classmodel_1_1_particle_system_parallel#function-addparticle)**(const typename [ParticleSystemBaseType::PositionType](classmodel_1_1_particle_system_base#typedef-positiontype) & p, const AdditionalConstructorTypes &... args) |
| template <typename FieldType ,typename... OtherSourceTypes\> <br>void | **[computeNeighborField](classmodel_1_1_particle_system_parallel#function-computeneighborfield)**(const OtherSourceTypes &... otherSources) |
| template <typename OtherParticleType ,typename FieldType ,typename... OtherSourceTypes\> <br>void | **[computeField](classmodel_1_1_particle_system_parallel#function-computefield)**(std::deque< OtherParticleType > & fpDeq, const OtherSourceTypes &... otherSources) const |
| template <typename OtherParticleType ,typename FieldType ,typename... OtherSourceTypes\> <br>void | **[computeField](classmodel_1_1_particle_system_parallel#function-computefield)**(OtherParticleType & part, const OtherSourceTypes &... otherSources) const |

## Friends

|                | Name           |
| -------------- | -------------- |
| T & | **[operator<<](classmodel_1_1_particle_system_parallel#friend-operator<<)**(T & os, const [ParticleContainerType](classmodel_1_1_particle_system_base#typedef-particlecontainertype) & pS)  |

## Additional inherited members

**Public Types inherited from [model::ParticleSystemBase< _ParticleType >](classmodel_1_1_particle_system_base)**

|                | Name           |
| -------------- | -------------- |
| typedef _ParticleType::PositionType | **[PositionType](classmodel_1_1_particle_system_base#typedef-positiontype)**  |

**Public Functions inherited from [model::ParticleSystemBase< _ParticleType >](classmodel_1_1_particle_system_base)**

|                | Name           |
| -------------- | -------------- |
| void | **[clearParticles](classmodel_1_1_particle_system_base#function-clearparticles)**() |
| const [ParticleContainerType](classmodel_1_1_particle_system_base#typedef-particlecontainertype) & | **[particles](classmodel_1_1_particle_system_base#function-particles)**() const |
| const SpatialCellObserverType::CellMapType & | **[cells](classmodel_1_1_particle_system_base#function-cells)**() const |
| void | **[setCellSize](classmodel_1_1_particle_system_base#function-setcellsize)**(const double & cellSize) |

**Public Functions inherited from [model::ModelMPIbase](classmodel_1_1_model_m_p_ibase)**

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

-1 Partitioning: -1.1 creates a [LPTpartitioner](classmodel_1_1_l_p_tpartitioner)

-1.2 populate the [LPTpartitioner](classmodel_1_1_l_p_tpartitioner) using the particles stored in *this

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

Updated on 2026-08-19 at 15:33:35 +0000
