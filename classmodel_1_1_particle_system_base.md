---
title: model::ParticleSystemBase

---

# model::ParticleSystemBase



 [More...](#detailed-description)


`#include <ParticleSystemBase.h>`

Inherits from std::deque< _ParticleType >

Inherited by [model::ParticleSystemParallel< _ParticleType >](Classes/classmodel_1_1_particle_system_parallel.md), [model::ParticleSystemSerial< _ParticleType >](Classes/classmodel_1_1_particle_system_serial.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef _ParticleType | **[ParticleType](Classes/classmodel_1_1_particle_system_base.md#typedef-particletype)**  |
| typedef _ParticleType::PositionType | **[PositionType](Classes/classmodel_1_1_particle_system_base.md#typedef-positiontype)**  |
| typedef SpatialCellObserver< _ParticleType, _ParticleType::dim > | **[SpatialCellObserverType](Classes/classmodel_1_1_particle_system_base.md#typedef-spatialcellobservertype)**  |
| typedef SpatialCellObserverType::SpatialCellType | **[SpatialCellType](Classes/classmodel_1_1_particle_system_base.md#typedef-spatialcelltype)**  |
| typedef std::deque< _ParticleType > | **[ParticleContainerType](Classes/classmodel_1_1_particle_system_base.md#typedef-particlecontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename ... AdditionalConstructorTypes\> <br>[ParticleType](Classes/classmodel_1_1_particle_system_base.md#typedef-particletype) * | **[addParticle](Classes/classmodel_1_1_particle_system_base.md#function-addparticle)**(const [PositionType](Classes/classmodel_1_1_particle_system_base.md#typedef-positiontype) & p, const AdditionalConstructorTypes &... args) |
| void | **[clearParticles](Classes/classmodel_1_1_particle_system_base.md#function-clearparticles)**() |
| const [ParticleContainerType](Classes/classmodel_1_1_particle_system_base.md#typedef-particlecontainertype) & | **[particles](Classes/classmodel_1_1_particle_system_base.md#function-particles)**() const |
| const SpatialCellObserverType::CellMapType & | **[cells](Classes/classmodel_1_1_particle_system_base.md#function-cells)**() const |
| template <typename OtherParticleType ,typename FieldType ,typename... OtherSourceTypes\> <br>void | **[computeField](Classes/classmodel_1_1_particle_system_base.md#function-computefield)**(OtherParticleType & part, const OtherSourceTypes &... otherSources) const |
| void | **[setCellSize](Classes/classmodel_1_1_particle_system_base.md#function-setcellsize)**(const double & cellSize) |

## Friends

|                | Name           |
| -------------- | -------------- |
| T & | **[operator<<](Classes/classmodel_1_1_particle_system_base.md#friend-operator<<)**(T & os, const [ParticleSystemBase](Classes/classmodel_1_1_particle_system_base.md)< [ParticleType](Classes/classmodel_1_1_particle_system_base.md#typedef-particletype) > & system)  |

## Detailed Description

```cpp
template <typename _ParticleType >
class model::ParticleSystemBase;
```

## Public Types Documentation

### typedef ParticleType

```cpp
typedef _ParticleType model::ParticleSystemBase< _ParticleType >::ParticleType;
```


### typedef PositionType

```cpp
typedef _ParticleType::PositionType model::ParticleSystemBase< _ParticleType >::PositionType;
```


### typedef SpatialCellObserverType

```cpp
typedef SpatialCellObserver<_ParticleType,_ParticleType::dim> model::ParticleSystemBase< _ParticleType >::SpatialCellObserverType;
```


### typedef SpatialCellType

```cpp
typedef SpatialCellObserverType::SpatialCellType model::ParticleSystemBase< _ParticleType >::SpatialCellType;
```


### typedef ParticleContainerType

```cpp
typedef std::deque<_ParticleType> model::ParticleSystemBase< _ParticleType >::ParticleContainerType;
```


## Public Functions Documentation

### function addParticle

```cpp
template <typename ... AdditionalConstructorTypes>
inline ParticleType * addParticle(
    const PositionType & p,
    const AdditionalConstructorTypes &... args
)
```


Adds a ParticleType particle with position p and an arbitrary (variadic) number of additional constructor parameters. a pointer to the newly created particle


### function clearParticles

```cpp
inline void clearParticles()
```


Removes all particles from the [ParticleSystem](Classes/structmodel_1_1_particle_system.md)


### function particles

```cpp
inline const ParticleContainerType & particles() const
```


### function cells

```cpp
inline const SpatialCellObserverType::CellMapType & cells() const
```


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


-2 loop over neighbor cells of current particle

-3 loop over particles in the current neighbor cell


### function setCellSize

```cpp
static inline void setCellSize(
    const double & cellSize
)
```


## Friends

### friend operator<<

```cpp
friend T & operator<<(
    T & os,

    const ParticleSystemBase< ParticleType > & system
);
```


Operator << uses ParticleType-specific operator <<


-------------------------------

Updated on 2026-07-28 at 14:46:04 +0000