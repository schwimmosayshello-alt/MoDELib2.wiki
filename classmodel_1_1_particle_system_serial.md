---
title: model::ParticleSystemSerial
summary: Serial Version (openMP only) 

---

# model::ParticleSystemSerial



Serial Version (openMP only)  [More...](#detailed-description)


`#include <ParticleSystemSerial.h>`

Inherits from [model::ParticleSystemBase< _ParticleType >](Classes/classmodel_1_1_particle_system_base.md), std::deque< _ParticleType >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [ParticleSystemBaseType::SpatialCellType](Classes/classmodel_1_1_particle_system_base.md#typedef-spatialcelltype) | **[SpatialCellType](Classes/classmodel_1_1_particle_system_serial.md#typedef-spatialcelltype)**  |
| typedef [ParticleSystemBaseType::ParticleContainerType](Classes/classmodel_1_1_particle_system_base.md#typedef-particlecontainertype) | **[ParticleContainerType](Classes/classmodel_1_1_particle_system_serial.md#typedef-particlecontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename FieldType ,typename... OtherSourceTypes\> <br>void | **[computeNeighborField](Classes/classmodel_1_1_particle_system_serial.md#function-computeneighborfield)**(const OtherSourceTypes &... otherSources) |
| template <typename OtherParticleType ,typename FieldType ,typename... OtherSourceTypes\> <br>void | **[computeField](Classes/classmodel_1_1_particle_system_serial.md#function-computefield)**(std::deque< OtherParticleType > & fpDeq, const OtherSourceTypes &... otherSources) const |
| template <typename OtherParticleType ,typename FieldType ,typename... OtherSourceTypes\> <br>void | **[computeField](Classes/classmodel_1_1_particle_system_serial.md#function-computefield)**(OtherParticleType & part, const OtherSourceTypes &... otherSources) const |

## Friends

|                | Name           |
| -------------- | -------------- |
| T & | **[operator<<](Classes/classmodel_1_1_particle_system_serial.md#friend-operator<<)**(T & os, const [ParticleContainerType](Classes/classmodel_1_1_particle_system_base.md#typedef-particlecontainertype) & pS)  |

## Additional inherited members

**Public Types inherited from [model::ParticleSystemBase< _ParticleType >](Classes/classmodel_1_1_particle_system_base.md)**

|                | Name           |
| -------------- | -------------- |
| typedef _ParticleType::PositionType | **[PositionType](Classes/classmodel_1_1_particle_system_base.md#typedef-positiontype)**  |
| typedef SpatialCellObserver< _ParticleType, _ParticleType::dim > | **[SpatialCellObserverType](Classes/classmodel_1_1_particle_system_base.md#typedef-spatialcellobservertype)**  |

**Public Functions inherited from [model::ParticleSystemBase< _ParticleType >](Classes/classmodel_1_1_particle_system_base.md)**

|                | Name           |
| -------------- | -------------- |
| template <typename ... AdditionalConstructorTypes\> <br>[ParticleType](Classes/classmodel_1_1_particle_system_base.md#typedef-particletype) * | **[addParticle](Classes/classmodel_1_1_particle_system_base.md#function-addparticle)**(const [PositionType](Classes/classmodel_1_1_particle_system_base.md#typedef-positiontype) & p, const AdditionalConstructorTypes &... args) |
| void | **[clearParticles](Classes/classmodel_1_1_particle_system_base.md#function-clearparticles)**() |
| const [ParticleContainerType](Classes/classmodel_1_1_particle_system_base.md#typedef-particlecontainertype) & | **[particles](Classes/classmodel_1_1_particle_system_base.md#function-particles)**() const |
| const SpatialCellObserverType::CellMapType & | **[cells](Classes/classmodel_1_1_particle_system_base.md#function-cells)**() const |
| void | **[setCellSize](Classes/classmodel_1_1_particle_system_base.md#function-setcellsize)**(const double & cellSize) |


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


-1 loop over all particles in the [ParticleSystem](Classes/structmodel_1_1_particle_system.md) (parallelized in OpenMP)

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

Updated on 2026-07-23 at 17:34:06 +0000