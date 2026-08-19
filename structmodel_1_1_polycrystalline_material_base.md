---

![Diagram](images/structmodel_1_1_polycrystalline_material_base__inherit__graph.jpg)
title: model::PolycrystallineMaterialBase

---

# model::PolycrystallineMaterialBase






`#include <PolycrystallineMaterialBase.h>`

Inherited by [model::Polycrystal< dim >](classmodel_1_1_polycrystal)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| const [std::string](triangle_8cpp#variable-string) & | **[getMaterialFile](structmodel_1_1_polycrystalline_material_base#function-getmaterialfile)**(const [std::string](triangle_8cpp#variable-string) & fileName) |
| | **[PolycrystallineMaterialBase](structmodel_1_1_polycrystalline_material_base#function-polycrystallinematerialbase)**(const [std::string](triangle_8cpp#variable-string) & fileName, const double & absoluteTemperature) |
| bool | **[isEnabledPlane](structmodel_1_1_polycrystalline_material_base#function-isenabledplane)**(const [std::string](triangle_8cpp#variable-string) & planeStr) const |
| bool | **[isEnabledSlipSystem](structmodel_1_1_polycrystalline_material_base#function-isenabledslipsystem)**(const [std::string](triangle_8cpp#variable-string) & ssStr) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr double | **[kB_SI](structmodel_1_1_polycrystalline_material_base#variable-kb-si)**  |
| constexpr double | **[eV2J](structmodel_1_1_polycrystalline_material_base#variable-ev2j)**  |
| const [std::string](triangle_8cpp#variable-string) | **[materialFile](structmodel_1_1_polycrystalline_material_base#variable-materialfile)**  |
| const [std::string](triangle_8cpp#variable-string) | **[materialName](structmodel_1_1_polycrystalline_material_base#variable-materialname)**  |
| const [std::string](triangle_8cpp#variable-string) | **[crystalStructure](structmodel_1_1_polycrystalline_material_base#variable-crystalstructure)**  |
| const int | **[atomsPerUnitCell](structmodel_1_1_polycrystalline_material_base#variable-atomsperunitcell)**  |
| const double | **[T](structmodel_1_1_polycrystalline_material_base#variable-t)**  |
| const double | **[Tm](structmodel_1_1_polycrystalline_material_base#variable-tm)**  |
| const double | **[mu0_SI](structmodel_1_1_polycrystalline_material_base#variable-mu0-si)**  |
| const double | **[mu1_SI](structmodel_1_1_polycrystalline_material_base#variable-mu1-si)**  |
| const double | **[mu_SI](structmodel_1_1_polycrystalline_material_base#variable-mu-si)**  |
| const double | **[nu](structmodel_1_1_polycrystalline_material_base#variable-nu)**  |
| const double | **[E_SI](structmodel_1_1_polycrystalline_material_base#variable-e-si)**  |
| const double | **[rho_SI](structmodel_1_1_polycrystalline_material_base#variable-rho-si)**  |
| const double | **[cs_SI](structmodel_1_1_polycrystalline_material_base#variable-cs-si)**  |
| const double | **[b_SI](structmodel_1_1_polycrystalline_material_base#variable-b-si)**  |
| const double | **[kB](structmodel_1_1_polycrystalline_material_base#variable-kb)**  |
| const double | **[mu](structmodel_1_1_polycrystalline_material_base#variable-mu)**  |
| const double | **[b](structmodel_1_1_polycrystalline_material_base#variable-b)**  |
| const double | **[cs](structmodel_1_1_polycrystalline_material_base#variable-cs)**  |
| const double | **[C1](structmodel_1_1_polycrystalline_material_base#variable-c1)**  |
| const double | **[C2](structmodel_1_1_polycrystalline_material_base#variable-c2)**  |
| const double | **[C3](structmodel_1_1_polycrystalline_material_base#variable-c3)**  |
| const double | **[C4](structmodel_1_1_polycrystalline_material_base#variable-c4)**  |
| const std::set< [std::string](triangle_8cpp#variable-string) > | **[enabledSlipSystems](structmodel_1_1_polycrystalline_material_base#variable-enabledslipsystems)**  |
| const std::set< [std::string](triangle_8cpp#variable-string) > | **[enabledSecondPhases](structmodel_1_1_polycrystalline_material_base#variable-enabledsecondphases)**  |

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

Updated on 2026-08-19 at 15:33:35 +0000
