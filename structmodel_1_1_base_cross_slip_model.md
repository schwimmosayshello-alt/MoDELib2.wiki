---
title: model::BaseCrossSlipModel

---

# model::BaseCrossSlipModel



 [More...](#detailed-description)


`#include <CrossSlipModels.h>`

Inherited by [model::AthermalCrossSlipModel< DislocationNetworkType >](Classes/structmodel_1_1_athermal_cross_slip_model.md), [model::EscaigCrossSlipModelHEX< DislocationNetworkType >](Classes/structmodel_1_1_escaig_cross_slip_model_h_e_x.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< [DislocationNetworkType](Files/py_mo_d_e_lib_8cxx.md#typedef-dislocationnetworktype) > | **[TraitsType](Classes/structmodel_1_1_base_cross_slip_model.md#typedef-traitstype)**  |
| typedef TraitsType::NetworkLinkType | **[NetworkLinkType](Classes/structmodel_1_1_base_cross_slip_model.md#typedef-networklinktype)**  |
| typedef TraitsType::NetworkNodeType | **[NetworkNodeType](Classes/structmodel_1_1_base_cross_slip_model.md#typedef-networknodetype)**  |
| typedef std::tuple< std::shared_ptr< [NetworkNodeType](Classes/structmodel_1_1_base_cross_slip_model.md#typedef-networknodetype) >, std::shared_ptr< [NetworkNodeType](Classes/structmodel_1_1_base_cross_slip_model.md#typedef-networknodetype) >, size_t, size_t > | **[CrossSlipTupleType](Classes/structmodel_1_1_base_cross_slip_model.md#typedef-crosssliptupletype)**  |
| typedef std::deque< [CrossSlipTupleType](Classes/structmodel_1_1_base_cross_slip_model.md#typedef-crosssliptupletype) > | **[CrossSlipContainerType](Classes/structmodel_1_1_base_cross_slip_model.md#typedef-crossslipcontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[BaseCrossSlipModel](Classes/structmodel_1_1_base_cross_slip_model.md#function-basecrossslipmodel)**(const [DDtraitsIO](Classes/structmodel_1_1_d_dtraits_i_o.md) & traitsIO) |
| virtual | **[~BaseCrossSlipModel](Classes/structmodel_1_1_base_cross_slip_model.md#function-~basecrossslipmodel)**() =default |
| virtual void | **[addToCrossSlip](Classes/structmodel_1_1_base_cross_slip_model.md#function-addtocrossslip)**(const [NetworkLinkType](Classes/structmodel_1_1_base_cross_slip_model.md#typedef-networklinktype) & link, [CrossSlipContainerType](Classes/structmodel_1_1_base_cross_slip_model.md#typedef-crossslipcontainertype) & crossSlipDeq) =0 |
| virtual std::pair< bool, std::pair< int, int > > | **[isCrossSlipLink](Classes/structmodel_1_1_base_cross_slip_model.md#function-iscrosssliplink)**(const [NetworkLinkType](Classes/structmodel_1_1_base_cross_slip_model.md#typedef-networklinktype) & link) =0 |
| std::pair< bool, int > | **[isBaseCrossSlipLink](Classes/structmodel_1_1_base_cross_slip_model.md#function-isbasecrosssliplink)**(const [NetworkLinkType](Classes/structmodel_1_1_base_cross_slip_model.md#typedef-networklinktype) & link) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dim](Classes/structmodel_1_1_base_cross_slip_model.md#variable-dim)**  |
| const double | **[crossSlipDeg](Classes/structmodel_1_1_base_cross_slip_model.md#variable-crossslipdeg)**  |
| const double | **[sinCrossSlip](Classes/structmodel_1_1_base_cross_slip_model.md#variable-sincrossslip)**  |

## Detailed Description

```cpp
template <typename DislocationNetworkType >
struct model::BaseCrossSlipModel;
```

## Public Types Documentation

### typedef TraitsType

```cpp
typedef TypeTraits<DislocationNetworkType> model::BaseCrossSlipModel< DislocationNetworkType >::TraitsType;
```


### typedef NetworkLinkType

```cpp
typedef TraitsType::NetworkLinkType model::BaseCrossSlipModel< DislocationNetworkType >::NetworkLinkType;
```


### typedef NetworkNodeType

```cpp
typedef TraitsType::NetworkNodeType model::BaseCrossSlipModel< DislocationNetworkType >::NetworkNodeType;
```


### typedef CrossSlipTupleType

```cpp
typedef std::tuple<std::shared_ptr<NetworkNodeType>,std::shared_ptr<NetworkNodeType>,size_t,size_t> model::BaseCrossSlipModel< DislocationNetworkType >::CrossSlipTupleType;
```


### typedef CrossSlipContainerType

```cpp
typedef std::deque<CrossSlipTupleType> model::BaseCrossSlipModel< DislocationNetworkType >::CrossSlipContainerType;
```


## Public Functions Documentation

### function BaseCrossSlipModel

```cpp
BaseCrossSlipModel(
    const DDtraitsIO & traitsIO
)
```


### function ~BaseCrossSlipModel

```cpp
virtual ~BaseCrossSlipModel() =default
```


### function addToCrossSlip

```cpp
virtual void addToCrossSlip(
    const NetworkLinkType & link,
    CrossSlipContainerType & crossSlipDeq
) =0
```


**Reimplemented by**: [model::AthermalCrossSlipModel::addToCrossSlip](Classes/structmodel_1_1_athermal_cross_slip_model.md#function-addtocrossslip), [model::EscaigCrossSlipModelHEX::addToCrossSlip](Classes/structmodel_1_1_escaig_cross_slip_model_h_e_x.md#function-addtocrossslip)


### function isCrossSlipLink

```cpp
virtual std::pair< bool, std::pair< int, int > > isCrossSlipLink(
    const NetworkLinkType & link
) =0
```


**Reimplemented by**: [model::AthermalCrossSlipModel::isCrossSlipLink](Classes/structmodel_1_1_athermal_cross_slip_model.md#function-iscrosssliplink), [model::EscaigCrossSlipModelHEX::isCrossSlipLink](Classes/structmodel_1_1_escaig_cross_slip_model_h_e_x.md#function-iscrosssliplink)


### function isBaseCrossSlipLink

```cpp
std::pair< bool, int > isBaseCrossSlipLink(
    const NetworkLinkType & link
) const
```


## Public Attributes Documentation

### variable dim

```cpp
static constexpr int dim =TraitsType::dim;
```


### variable crossSlipDeg

```cpp
const double crossSlipDeg;
```


### variable sinCrossSlip

```cpp
const double sinCrossSlip;
```


-------------------------------

Updated on 2026-07-23 at 17:38:50 +0000