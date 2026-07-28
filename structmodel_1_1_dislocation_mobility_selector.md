---
title: model::DislocationMobilitySelector

---

# model::DislocationMobilitySelector






`#include <DislocationMobilitySelector.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| std::shared_ptr< [DislocationMobility](Classes/structmodel_1_1_dislocation_mobility.md) > | **[getMobility](Classes/structmodel_1_1_dislocation_mobility_selector.md#function-getmobility)**(const [PolycrystallineMaterialBase](Classes/structmodel_1_1_polycrystalline_material_base.md) & material, const [std::string](Files/triangle_8cpp.md#variable-string) & tag) const |
| std::shared_ptr< [DislocationMobilityBase](Classes/structmodel_1_1_dislocation_mobility_base.md) > | **[getMobilityBase](Classes/structmodel_1_1_dislocation_mobility_selector.md#function-getmobilitybase)**(const [PolycrystallineMaterialBase](Classes/structmodel_1_1_polycrystalline_material_base.md) & material, const [std::string](Files/triangle_8cpp.md#variable-string) & tag) const |

## Public Functions Documentation

### function getMobility

```cpp
std::shared_ptr< DislocationMobility > getMobility(
    const PolycrystallineMaterialBase & material,
    const std::string & tag
) const
```


### function getMobilityBase

```cpp
std::shared_ptr< DislocationMobilityBase > getMobilityBase(
    const PolycrystallineMaterialBase & material,
    const std::string & tag
) const
```


-------------------------------

Updated on 2026-07-28 at 15:02:37 +0000