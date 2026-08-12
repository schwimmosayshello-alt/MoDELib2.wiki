---

![Diagram](images/classmodel_1_1_particle_system_serial__inherit__graph.jpg)
title: model::ParticleSystemSerial
summary: Serial Version (openMP only) 

---

# model::ParticleSystemSerial



Serial Version (openMP only)  [More...](#detailed-description)


`#include <ParticleSystemSerial.h>`

Inherits from [model::ParticleSystemBase< _ParticleType >](classmodel_1_1_particle_system_base), std::deque< _ParticleType >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [ParticleSystemBaseType::SpatialCellType](classmodel_1_1_particle_system_base#typedef-spatialcelltype) | **[SpatialCellType](classmodel_1_1_particle_system_serial#typedef-spatialcelltype)**  |
| typedef [ParticleSystemBaseType::ParticleContainerType](classmodel_1_1_particle_system_base#typedef-particlecontainertype) | **[ParticleContainerType](classmodel_1_1_particle_system_serial#typedef-particlecontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename FieldType ,typename... OtherSourceTypes\> <br>void | **[computeNeighborField](classmodel_1_1_particle_system_serial#function-computeneighborfield)**(const OtherSourceTypes &... otherSources) |
| template <typename OtherParticleType ,typename FieldType ,typename... OtherSourceTypes\> <br>void | **[computeField](classmodel_1_1_particle_system_serial#function-computefield)**(std::deque< OtherParticleType > & fpDeq, const OtherSourceTypes &... otherSources) const |
| template <typename OtherParticleType ,typename FieldType ,typename... OtherSourceTypes\> <br>void | **[computeField](classmodel_1_1_particle_system_serial#function-computefield)**(OtherParticleType & part, const OtherSourceTypes &... otherSources) const |

## Friends

|                | Name           |
| -------------- | -------------- |
| T & | **[operator<<](classmodel_1_1_particle_system_serial#friend-operator<<)**(T & os, const [ParticleContainerType](classmodel_1_1_particle_system_base#typedef-particlecontainertype) & pS)  |

## Additional inherited members

**Public Types inherited from [model::ParticleSystemBase< _ParticleType >](classmodel_1_1_particle_system_base)**

|                | Name           |
| -------------- | -------------- |
| typedef _ParticleType::PositionType | **[PositionType](classmodel_1_1_particle_system_base#typedef-positiontype)**  |
| typedef SpatialCellObserver< _ParticleType, _ParticleType::dim > | **[SpatialCellObserverType](classmodel_1_1_particle_system_base#typedef-spatialcellobservertype)**  |

**Public Functions inherited from [model::ParticleSystemBase< _ParticleType >](classmodel_1_1_particle_system_base)**

|                | Name           |
| -------------- | -------------- |
| template <typename ... AdditionalConstructorTypes\> <br>[ParticleType](classmodel_1_1_particle_system_base#typedef-particletype) * | **[addParticle](classmodel_1_1_particle_system_base#function-addparticle)**(const [PositionType](classmodel_1_1_particle_system_base#typedef-positiontype) & p, const AdditionalConstructorTypes &... args) |
| void | **[clearParticles](classmodel_1_1_particle_system_base#function-clearparticles)**() |
| const [ParticleContainerType](classmodel_1_1_particle_system_base#typedef-particlecontainertype) & | **[particles](classmodel_1_1_particle_system_base#function-particles)**() const |
| const SpatialCellObserverType::CellMapType & | **[cells](classmodel_1_1_particle_system_base#function-cells)**() const |
| void | **[setCellSize](classmodel_1_1_particle_system_base#function-setcellsize)**(const double & cellSize) |


## Detailed Description

```cpp
template <typename _ParticleType >
class model::ParticleSystemSerial;
```

Serial Version (openMP only) 
## Public Types Documentation

### typedef SpatialCellType

```cpp
typedef ParticleSystemBaseType::SpatialCellType model::ParticleSystemSerial< _ParticleType >::SpatialCellType;
```


### typedef ParticleContainerType

```cpp
typedef ParticleSystemBaseType::ParticleContainerType model::ParticleSystemSerial< _ParticleType >::ParticleContainerType;
```


## Public Functions Documentation

### function computeNeighborField

```cpp
template <typename FieldType ,
typename... OtherSourceTypes>
inline void computeNeighborField(
    const OtherSourceTypes &... otherSources
)
```


-1 loop over all particles in the [ParticleSystem](structmodel_1_1_particle_system) (parallelized in OpenMP)

-2 loop over neighbor cells of current particle

-3 loop over particles in the current neighbor cell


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


-2 loop over neighbor cells of current particle

-3 loop over particles in the current neighbor cell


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


Operator<< use ParticleType-specific operator<<


-------------------------------

Updated on 2026-08-12 at 16:21:11 +0000
