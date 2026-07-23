---
title: model::PolycrystallineMaterialBase

---

# model::PolycrystallineMaterialBase






`#include <PolycrystallineMaterialBase.h>`

Inherited by [model::Polycrystal< dim >](Classes/classmodel_1_1_polycrystal.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| const [std::string](Files/triangle_8cpp.md#variable-string) & | **[getMaterialFile](Classes/structmodel_1_1_polycrystalline_material_base.md#function-getmaterialfile)**(const [std::string](Files/triangle_8cpp.md#variable-string) & fileName) |
| | **[PolycrystallineMaterialBase](Classes/structmodel_1_1_polycrystalline_material_base.md#function-polycrystallinematerialbase)**(const [std::string](Files/triangle_8cpp.md#variable-string) & fileName, const double & absoluteTemperature) |
| bool | **[isEnabledPlane](Classes/structmodel_1_1_polycrystalline_material_base.md#function-isenabledplane)**(const [std::string](Files/triangle_8cpp.md#variable-string) & planeStr) const |
| bool | **[isEnabledSlipSystem](Classes/structmodel_1_1_polycrystalline_material_base.md#function-isenabledslipsystem)**(const [std::string](Files/triangle_8cpp.md#variable-string) & ssStr) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr double | **[kB_SI](Classes/structmodel_1_1_polycrystalline_material_base.md#variable-kb-si)**  |
| constexpr double | **[eV2J](Classes/structmodel_1_1_polycrystalline_material_base.md#variable-ev2j)**  |
| const [std::string](Files/triangle_8cpp.md#variable-string) | **[materialFile](Classes/structmodel_1_1_polycrystalline_material_base.md#variable-materialfile)**  |
| const [std::string](Files/triangle_8cpp.md#variable-string) | **[materialName](Classes/structmodel_1_1_polycrystalline_material_base.md#variable-materialname)**  |
| const [std::string](Files/triangle_8cpp.md#variable-string) | **[crystalStructure](Classes/structmodel_1_1_polycrystalline_material_base.md#variable-crystalstructure)**  |
| const int | **[atomsPerUnitCell](Classes/structmodel_1_1_polycrystalline_material_base.md#variable-atomsperunitcell)**  |
| const double | **[T](Classes/structmodel_1_1_polycrystalline_material_base.md#variable-t)**  |
| const double | **[Tm](Classes/structmodel_1_1_polycrystalline_material_base.md#variable-tm)**  |
| const double | **[mu0_SI](Classes/structmodel_1_1_polycrystalline_material_base.md#variable-mu0-si)**  |
| const double | **[mu1_SI](Classes/structmodel_1_1_polycrystalline_material_base.md#variable-mu1-si)**  |
| const double | **[mu_SI](Classes/structmodel_1_1_polycrystalline_material_base.md#variable-mu-si)**  |
| const double | **[nu](Classes/structmodel_1_1_polycrystalline_material_base.md#variable-nu)**  |
| const double | **[E_SI](Classes/structmodel_1_1_polycrystalline_material_base.md#variable-e-si)**  |
| const double | **[rho_SI](Classes/structmodel_1_1_polycrystalline_material_base.md#variable-rho-si)**  |
| const double | **[cs_SI](Classes/structmodel_1_1_polycrystalline_material_base.md#variable-cs-si)**  |
| const double | **[b_SI](Classes/structmodel_1_1_polycrystalline_material_base.md#variable-b-si)**  |
| const double | **[kB](Classes/structmodel_1_1_polycrystalline_material_base.md#variable-kb)**  |
| const double | **[mu](Classes/structmodel_1_1_polycrystalline_material_base.md#variable-mu)**  |
| const double | **[b](Classes/structmodel_1_1_polycrystalline_material_base.md#variable-b)**  |
| const double | **[cs](Classes/structmodel_1_1_polycrystalline_material_base.md#variable-cs)**  |
| const double | **[C1](Classes/structmodel_1_1_polycrystalline_material_base.md#variable-c1)**  |
| const double | **[C2](Classes/structmodel_1_1_polycrystalline_material_base.md#variable-c2)**  |
| const double | **[C3](Classes/structmodel_1_1_polycrystalline_material_base.md#variable-c3)**  |
| const double | **[C4](Classes/structmodel_1_1_polycrystalline_material_base.md#variable-c4)**  |
| const std::set< [std::string](Files/triangle_8cpp.md#variable-string) > | **[enabledSlipSystems](Classes/structmodel_1_1_polycrystalline_material_base.md#variable-enabledslipsystems)**  |
| const std::set< [std::string](Files/triangle_8cpp.md#variable-string) > | **[enabledSecondPhases](Classes/structmodel_1_1_polycrystalline_material_base.md#variable-enabledsecondphases)**  |

## Public Functions Documentation

### function getMaterialFile

```cpp
static const std::string & getMaterialFile(
    const std::string & fileName
)
```


### function PolycrystallineMaterialBase

```cpp
PolycrystallineMaterialBase(
    const std::string & fileName,
    const double & absoluteTemperature
)
```


### function isEnabledPlane

```cpp
bool isEnabledPlane(
    const std::string & planeStr
) const
```


### function isEnabledSlipSystem

```cpp
bool isEnabledSlipSystem(
    const std::string & ssStr
) const
```


## Public Attributes Documentation

### variable kB_SI

```cpp
static constexpr double kB_SI =1.38064852e-23;
```


### variable eV2J

```cpp
static constexpr double eV2J =1.6021766208e-19;
```


### variable materialFile

```cpp
const std::string materialFile;
```


### variable materialName

```cpp
const std::string materialName;
```


### variable crystalStructure

```cpp
const std::string crystalStructure;
```


### variable atomsPerUnitCell

```cpp
const int atomsPerUnitCell;
```


### variable T

```cpp
const double T;
```


### variable Tm

```cpp
const double Tm;
```


### variable mu0_SI

```cpp
const double mu0_SI;
```


### variable mu1_SI

```cpp
const double mu1_SI;
```


### variable mu_SI

```cpp
const double mu_SI;
```


### variable nu

```cpp
const double nu;
```


### variable E_SI

```cpp
const double E_SI;
```


### variable rho_SI

```cpp
const double rho_SI;
```


### variable cs_SI

```cpp
const double cs_SI;
```


### variable b_SI

```cpp
const double b_SI;
```


### variable kB

```cpp
const double kB;
```


### variable mu

```cpp
const double mu;
```


### variable b

```cpp
const double b;
```


### variable cs

```cpp
const double cs;
```


### variable C1

```cpp
const double C1;
```


### variable C2

```cpp
const double C2;
```


### variable C3

```cpp
const double C3;
```


### variable C4

```cpp
const double C4;
```


### variable enabledSlipSystems

```cpp
const std::set< std::string > enabledSlipSystems;
```


### variable enabledSecondPhases

```cpp
const std::set< std::string > enabledSecondPhases;
```


-------------------------------

Updated on 2026-07-23 at 17:34:06 +0000