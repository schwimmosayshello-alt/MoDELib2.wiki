---

![Diagram](images/classmodel_1_1_particle_system_base__inherit__graph.jpg)
title: model::ParticleSystemBase

---

# model::ParticleSystemBase



 [More...](#detailed-description)


`#include <ParticleSystemBase.h>`

Inherits from std::deque< _ParticleType >

Inherited by [model::ParticleSystemParallel< _ParticleType >](classmodel_1_1_particle_system_parallel), [model::ParticleSystemSerial< _ParticleType >](classmodel_1_1_particle_system_serial)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef _ParticleType | **[ParticleType](classmodel_1_1_particle_system_base#typedef-particletype)**  |
| typedef _ParticleType::PositionType | **[PositionType](classmodel_1_1_particle_system_base#typedef-positiontype)**  |
| typedef SpatialCellObserver< _ParticleType, _ParticleType::dim > | **[SpatialCellObserverType](classmodel_1_1_particle_system_base#typedef-spatialcellobservertype)**  |
| typedef SpatialCellObserverType::SpatialCellType | **[SpatialCellType](classmodel_1_1_particle_system_base#typedef-spatialcelltype)**  |
| typedef std::deque< _ParticleType > | **[ParticleContainerType](classmodel_1_1_particle_system_base#typedef-particlecontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename ... AdditionalConstructorTypes\> <br>[ParticleType](classmodel_1_1_particle_system_base#typedef-particletype) * | **[addParticle](classmodel_1_1_particle_system_base#function-addparticle)**(const [PositionType](classmodel_1_1_particle_system_base#typedef-positiontype) & p, const AdditionalConstructorTypes &... args) |
| void | **[clearParticles](classmodel_1_1_particle_system_base#function-clearparticles)**() |
| const [ParticleContainerType](classmodel_1_1_particle_system_base#typedef-particlecontainertype) & | **[particles](classmodel_1_1_particle_system_base#function-particles)**() const |
| const SpatialCellObserverType::CellMapType & | **[cells](classmodel_1_1_particle_system_base#function-cells)**() const |
| template <typename OtherParticleType ,typename FieldType ,typename... OtherSourceTypes\> <br>void | **[computeField](classmodel_1_1_particle_system_base#function-computefield)**(OtherParticleType & part, const OtherSourceTypes &... otherSources) const |
| void | **[setCellSize](classmodel_1_1_particle_system_base#function-setcellsize)**(const double & cellSize) |

## Friends

|                | Name           |
| -------------- | -------------- |
| T & | **[operator<<](classmodel_1_1_particle_system_base#friend-operator<<)**(T & os, const [ParticleSystemBase](classmodel_1_1_particle_system_base)< [ParticleType](classmodel_1_1_particle_system_base#typedef-particletype) > & system)  |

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


Removes all particles from the [ParticleSystem](structmodel_1_1_particle_system)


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

Updated on 2026-08-04 at 19:58:18 +0000
