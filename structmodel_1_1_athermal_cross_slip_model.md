---
title: model::AthermalCrossSlipModel

---

# model::AthermalCrossSlipModel



 [More...](#detailed-description)


`#include <CrossSlipModels.h>`

Inherits from [model::BaseCrossSlipModel< DislocationNetworkType >](Classes/structmodel_1_1_base_cross_slip_model.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< [DislocationNetworkType](Files/py_mo_d_e_lib_8cxx.md#typedef-dislocationnetworktype) > | **[TraitsType](Classes/structmodel_1_1_athermal_cross_slip_model.md#typedef-traitstype)**  |
| typedef TraitsType::NetworkLinkType | **[NetworkLinkType](Classes/structmodel_1_1_athermal_cross_slip_model.md#typedef-networklinktype)**  |
| typedef TraitsType::NetworkNodeType | **[NetworkNodeType](Classes/structmodel_1_1_athermal_cross_slip_model.md#typedef-networknodetype)**  |
| typedef std::tuple< std::shared_ptr< [NetworkNodeType](Classes/structmodel_1_1_base_cross_slip_model.md#typedef-networknodetype) >, std::shared_ptr< [NetworkNodeType](Classes/structmodel_1_1_base_cross_slip_model.md#typedef-networknodetype) >, size_t, size_t > | **[CrossSlipTupleType](Classes/structmodel_1_1_athermal_cross_slip_model.md#typedef-crosssliptupletype)**  |
| typedef std::deque< [CrossSlipTupleType](Classes/structmodel_1_1_base_cross_slip_model.md#typedef-crosssliptupletype) > | **[CrossSlipContainerType](Classes/structmodel_1_1_athermal_cross_slip_model.md#typedef-crossslipcontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[AthermalCrossSlipModel](Classes/structmodel_1_1_athermal_cross_slip_model.md#function-athermalcrossslipmodel)**(const [DDtraitsIO](Classes/structmodel_1_1_d_dtraits_i_o.md) & traitsIO) |
| virtual void | **[addToCrossSlip](Classes/structmodel_1_1_athermal_cross_slip_model.md#function-addtocrossslip)**(const [NetworkLinkType](Classes/structmodel_1_1_base_cross_slip_model.md#typedef-networklinktype) & link, [CrossSlipContainerType](Classes/structmodel_1_1_base_cross_slip_model.md#typedef-crossslipcontainertype) & crossSlipDeq) override |
| virtual std::pair< bool, std::pair< int, int > > | **[isCrossSlipLink](Classes/structmodel_1_1_athermal_cross_slip_model.md#function-iscrosssliplink)**(const [NetworkLinkType](Classes/structmodel_1_1_base_cross_slip_model.md#typedef-networklinktype) & link) override |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dim](Classes/structmodel_1_1_athermal_cross_slip_model.md#variable-dim)**  |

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
struct model::AthermalCrossSlipModel;
```

## Public Types Documentation

### typedef TraitsType

```cpp
typedef TypeTraits<DislocationNetworkType> model::AthermalCrossSlipModel< DislocationNetworkType >::TraitsType;
```


### typedef NetworkLinkType

```cpp
typedef TraitsType::NetworkLinkType model::AthermalCrossSlipModel< DislocationNetworkType >::NetworkLinkType;
```


### typedef NetworkNodeType

```cpp
typedef TraitsType::NetworkNodeType model::AthermalCrossSlipModel< DislocationNetworkType >::NetworkNodeType;
```


### typedef CrossSlipTupleType

```cpp
typedef std::tuple<std::shared_ptr<NetworkNodeType>,std::shared_ptr<NetworkNodeType>,size_t,size_t> model::AthermalCrossSlipModel< DislocationNetworkType >::CrossSlipTupleType;
```


### typedef CrossSlipContainerType

```cpp
typedef std::deque<CrossSlipTupleType> model::AthermalCrossSlipModel< DislocationNetworkType >::CrossSlipContainerType;
```


## Public Functions Documentation

### function AthermalCrossSlipModel

```cpp
AthermalCrossSlipModel(
    const DDtraitsIO & traitsIO
)
```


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


-------------------------------

Updated on 2026-07-28 at 15:02:37 +0000