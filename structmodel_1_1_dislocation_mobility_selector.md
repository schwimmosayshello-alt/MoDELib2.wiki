---

![Diagram](images/structmodel_1_1_dislocation_mobility_selector__coll__graph.jpg)
title: model::DislocationMobilitySelector

---

# model::DislocationMobilitySelector






`#include <DislocationMobilitySelector.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| std::shared_ptr< [DislocationMobility](structmodel_1_1_dislocation_mobility) > | **[getMobility](structmodel_1_1_dislocation_mobility_selector#function-getmobility)**(const [PolycrystallineMaterialBase](structmodel_1_1_polycrystalline_material_base) & material, const [std::string](triangle_8cpp#variable-string) & tag) const |
| std::shared_ptr< [DislocationMobilityBase](structmodel_1_1_dislocation_mobility_base) > | **[getMobilityBase](structmodel_1_1_dislocation_mobility_selector#function-getmobilitybase)**(const [PolycrystallineMaterialBase](structmodel_1_1_polycrystalline_material_base) & material, const [std::string](triangle_8cpp#variable-string) & tag) const |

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

Updated on 2026-07-29 at 15:53:54 +0000
