---
title: model::EscaigCrossSlipModelHEX

---

# model::EscaigCrossSlipModelHEX



 [More...](#detailed-description)


`#include <CrossSlipModels.h>`

Inherits from [model::BaseCrossSlipModel< DislocationNetworkType >](Classes/structmodel_1_1_base_cross_slip_model.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< [DislocationNetworkType](Files/py_mo_d_e_lib_8cxx.md#typedef-dislocationnetworktype) > | **[TraitsType](Classes/structmodel_1_1_escaig_cross_slip_model_h_e_x.md#typedef-traitstype)**  |
| typedef TraitsType::NetworkLinkType | **[NetworkLinkType](Classes/structmodel_1_1_escaig_cross_slip_model_h_e_x.md#typedef-networklinktype)**  |
| typedef TraitsType::NetworkNodeType | **[NetworkNodeType](Classes/structmodel_1_1_escaig_cross_slip_model_h_e_x.md#typedef-networknodetype)**  |
| typedef std::tuple< std::shared_ptr< [NetworkNodeType](Classes/structmodel_1_1_base_cross_slip_model.md#typedef-networknodetype) >, std::shared_ptr< [NetworkNodeType](Classes/structmodel_1_1_base_cross_slip_model.md#typedef-networknodetype) >, size_t, size_t > | **[CrossSlipTupleType](Classes/structmodel_1_1_escaig_cross_slip_model_h_e_x.md#typedef-crosssliptupletype)**  |
| typedef std::deque< [CrossSlipTupleType](Classes/structmodel_1_1_base_cross_slip_model.md#typedef-crosssliptupletype) > | **[CrossSlipContainerType](Classes/structmodel_1_1_escaig_cross_slip_model_h_e_x.md#typedef-crossslipcontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[EscaigCrossSlipModelHEX](Classes/structmodel_1_1_escaig_cross_slip_model_h_e_x.md#function-escaigcrossslipmodelhex)**(const [PolycrystallineMaterialBase](Classes/structmodel_1_1_polycrystalline_material_base.md) & material, const [DDtraitsIO](Classes/structmodel_1_1_d_dtraits_i_o.md) & traitsIO) |
| double | **[crossSlipRateKernel](Classes/structmodel_1_1_escaig_cross_slip_model_h_e_x.md#function-crossslipratekernel)**(const int & k, const [NetworkLinkType](Classes/structmodel_1_1_base_cross_slip_model.md#typedef-networklinktype) & link, const [SlipSystem](Classes/structmodel_1_1_slip_system.md) & css, const double & w, const double & L, const double & dE, const double & Veg, const double & Vsc, const double & Vec) const |
| virtual void | **[addToCrossSlip](Classes/structmodel_1_1_escaig_cross_slip_model_h_e_x.md#function-addtocrossslip)**(const [NetworkLinkType](Classes/structmodel_1_1_base_cross_slip_model.md#typedef-networklinktype) & link, [CrossSlipContainerType](Classes/structmodel_1_1_base_cross_slip_model.md#typedef-crossslipcontainertype) & crossSlipDeq) override |
| virtual std::pair< bool, std::pair< int, int > > | **[isCrossSlipLink](Classes/structmodel_1_1_escaig_cross_slip_model_h_e_x.md#function-iscrosssliplink)**(const [NetworkLinkType](Classes/structmodel_1_1_base_cross_slip_model.md#typedef-networklinktype) & link) override |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dim](Classes/structmodel_1_1_escaig_cross_slip_model_h_e_x.md#variable-dim)**  |
| std::random_device | **[rd](Classes/structmodel_1_1_escaig_cross_slip_model_h_e_x.md#variable-rd)**  |
| std::mt19937 | **[gen](Classes/structmodel_1_1_escaig_cross_slip_model_h_e_x.md#variable-gen)**  |
| std::uniform_real_distribution | **[dist](Classes/structmodel_1_1_escaig_cross_slip_model_h_e_x.md#variable-dist)**  |
| const bool | **[enableBasalSlipSystems](Classes/structmodel_1_1_escaig_cross_slip_model_h_e_x.md#variable-enablebasalslipsystems)**  |
| const bool | **[enablePrismaticSlipSystems](Classes/structmodel_1_1_escaig_cross_slip_model_h_e_x.md#variable-enableprismaticslipsystems)**  |
| const bool | **[enablePyramidalSlipSystems](Classes/structmodel_1_1_escaig_cross_slip_model_h_e_x.md#variable-enablepyramidalslipsystems)**  |
| const double | **[csw](Classes/structmodel_1_1_escaig_cross_slip_model_h_e_x.md#variable-csw)**  |
| const double | **[csLb](Classes/structmodel_1_1_escaig_cross_slip_model_h_e_x.md#variable-cslb)**  |
| const double | **[csLp](Classes/structmodel_1_1_escaig_cross_slip_model_h_e_x.md#variable-cslp)**  |
| const double | **[csb2pE](Classes/structmodel_1_1_escaig_cross_slip_model_h_e_x.md#variable-csb2pe)**  |
| const double | **[csb2pVeg](Classes/structmodel_1_1_escaig_cross_slip_model_h_e_x.md#variable-csb2pveg)**  |
| const double | **[csb2pVsc](Classes/structmodel_1_1_escaig_cross_slip_model_h_e_x.md#variable-csb2pvsc)**  |
| const double | **[csb2pVec](Classes/structmodel_1_1_escaig_cross_slip_model_h_e_x.md#variable-csb2pvec)**  |
| const double | **[csp2bE](Classes/structmodel_1_1_escaig_cross_slip_model_h_e_x.md#variable-csp2be)**  |
| const double | **[csp2bVeg](Classes/structmodel_1_1_escaig_cross_slip_model_h_e_x.md#variable-csp2bveg)**  |
| const double | **[csp2bVsc](Classes/structmodel_1_1_escaig_cross_slip_model_h_e_x.md#variable-csp2bvsc)**  |
| const double | **[csp2bVec](Classes/structmodel_1_1_escaig_cross_slip_model_h_e_x.md#variable-csp2bvec)**  |

## Additional inherited members

**Public Functions inherited from [model::BaseCrossSlipModel< DislocationNetworkType >](Classes/structmodel_1_1_base_cross_slip_model.md)**

|                | Name           |
| -------------- | -------------- |
| | **[BaseCrossSlipModel](Classes/structmodel_1_1_base_cross_slip_model.md#function-basecrossslipmodel)**(const [DDtraitsIO](Classes/structmodel_1_1_d_dtraits_i_o.md) & traitsIO) |
| virtual | **[~BaseCrossSlipModel](Classes/structmodel_1_1_base_cross_slip_model.md#function-~basecrossslipmodel)**() =default |
| std::pair< bool, int > | **[isBaseCrossSlipLink](Classes/structmodel_1_1_base_cross_slip_model.md#function-isbasecrosssliplink)**(const [NetworkLinkType](Classes/structmodel_1_1_base_cross_slip_model.md#typedef-networklinktype) & link) const |

**Public Attributes inherited from [model::BaseCrossSlipModel< DislocationNetworkType >](Classes/structmodel_1_1_base_cross_slip_model.md)**

|                | Name           |
| -------------- | -------------- |
| const double | **[crossSlipDeg](Classes/structmodel_1_1_base_cross_slip_model.md#variable-crossslipdeg)**  |
| const double | **[sinCrossSlip](Classes/structmodel_1_1_base_cross_slip_model.md#variable-sincrossslip)**  |


## Detailed Description

```cpp
template <typename DislocationNetworkType >
struct model::EscaigCrossSlipModelHEX;
```

## Public Types Documentation

### typedef TraitsType

```cpp
typedef TypeTraits<DislocationNetworkType> model::EscaigCrossSlipModelHEX< DislocationNetworkType >::TraitsType;
```


### typedef NetworkLinkType

```cpp
typedef TraitsType::NetworkLinkType model::EscaigCrossSlipModelHEX< DislocationNetworkType >::NetworkLinkType;
```


### typedef NetworkNodeType

```cpp
typedef TraitsType::NetworkNodeType model::EscaigCrossSlipModelHEX< DislocationNetworkType >::NetworkNodeType;
```


### typedef CrossSlipTupleType

```cpp
typedef std::tuple<std::shared_ptr<NetworkNodeType>,std::shared_ptr<NetworkNodeType>,size_t,size_t> model::EscaigCrossSlipModelHEX< DislocationNetworkType >::CrossSlipTupleType;
```


### typedef CrossSlipContainerType

```cpp
typedef std::deque<CrossSlipTupleType> model::EscaigCrossSlipModelHEX< DislocationNetworkType >::CrossSlipContainerType;
```


## Public Functions Documentation

### function EscaigCrossSlipModelHEX

```cpp
EscaigCrossSlipModelHEX(
    const PolycrystallineMaterialBase & material,
    const DDtraitsIO & traitsIO
)
```


### function crossSlipRateKernel

```cpp
double crossSlipRateKernel(
    const int & k,
    const NetworkLinkType & link,
    const SlipSystem & css,
    const double & w,
    const double & L,
    const double & dE,
    const double & Veg,
    const double & Vsc,
    const double & Vec
) const
```


kthe current quadrature point


### function addToCrossSlip

```cpp
virtual void addToCrossSlip(
    const NetworkLinkType & link,
    CrossSlipContainerType & crossSlipDeq
) override
```


**Reimplements**: [model::BaseCrossSlipModel::addToCrossSlip](Classes/structmodel_1_1_base_cross_slip_model.md#function-addtocrossslip)


### function isCrossSlipLink

```cpp
virtual std::pair< bool, std::pair< int, int > > isCrossSlipLink(
    const NetworkLinkType & link
) override
```


**Reimplements**: [model::BaseCrossSlipModel::isCrossSlipLink](Classes/structmodel_1_1_base_cross_slip_model.md#function-iscrosssliplink)


## Public Attributes Documentation

### variable dim

```cpp
static constexpr int dim =TraitsType::dim;
```


### variable rd

```cpp
std::random_device rd;
```


### variable gen

```cpp
std::mt19937 gen;
```


### variable dist

```cpp
std::uniform_real_distribution dist;
```


### variable enableBasalSlipSystems

```cpp
const bool enableBasalSlipSystems;
```


### variable enablePrismaticSlipSystems

```cpp
const bool enablePrismaticSlipSystems;
```


### variable enablePyramidalSlipSystems

```cpp
const bool enablePyramidalSlipSystems;
```


### variable csw

```cpp
const double csw;
```


### variable csLb

```cpp
const double csLb;
```


### variable csLp

```cpp
const double csLp;
```


### variable csb2pE

```cpp
const double csb2pE;
```


### variable csb2pVeg

```cpp
const double csb2pVeg;
```


### variable csb2pVsc

```cpp
const double csb2pVsc;
```


### variable csb2pVec

```cpp
const double csb2pVec;
```


### variable csp2bE

```cpp
const double csp2bE;
```


### variable csp2bVeg

```cpp
const double csp2bVeg;
```


### variable csp2bVsc

```cpp
const double csp2bVsc;
```


### variable csp2bVec

```cpp
const double csp2bVec;
```


-------------------------------

Updated on 2026-07-27 at 18:56:10 +0000