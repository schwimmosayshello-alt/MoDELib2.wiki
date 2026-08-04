---

![Diagram](images/structmodel_1_1_base_cross_slip_model__inherit__graph.jpg)
title: model::BaseCrossSlipModel

---

# model::BaseCrossSlipModel



 [More...](#detailed-description)


`#include <CrossSlipModels.h>`

Inherited by [model::AthermalCrossSlipModel< DislocationNetworkType >](structmodel_1_1_athermal_cross_slip_model), [model::EscaigCrossSlipModelHEX< DislocationNetworkType >](structmodel_1_1_escaig_cross_slip_model_h_e_x)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [TypeTraits](structmodel_1_1_type_traits)< [DislocationNetworkType](py_mo_d_e_lib_8cxx#typedef-dislocationnetworktype) > | **[TraitsType](structmodel_1_1_base_cross_slip_model#typedef-traitstype)**  |
| typedef TraitsType::NetworkLinkType | **[NetworkLinkType](structmodel_1_1_base_cross_slip_model#typedef-networklinktype)**  |
| typedef TraitsType::NetworkNodeType | **[NetworkNodeType](structmodel_1_1_base_cross_slip_model#typedef-networknodetype)**  |
| typedef std::tuple< std::shared_ptr< [NetworkNodeType](structmodel_1_1_base_cross_slip_model#typedef-networknodetype) >, std::shared_ptr< [NetworkNodeType](structmodel_1_1_base_cross_slip_model#typedef-networknodetype) >, size_t, size_t > | **[CrossSlipTupleType](structmodel_1_1_base_cross_slip_model#typedef-crosssliptupletype)**  |
| typedef std::deque< [CrossSlipTupleType](structmodel_1_1_base_cross_slip_model#typedef-crosssliptupletype) > | **[CrossSlipContainerType](structmodel_1_1_base_cross_slip_model#typedef-crossslipcontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[BaseCrossSlipModel](structmodel_1_1_base_cross_slip_model#function-basecrossslipmodel)**(const [DDtraitsIO](structmodel_1_1_d_dtraits_i_o) & traitsIO) |
| virtual | **[~BaseCrossSlipModel](structmodel_1_1_base_cross_slip_model#function-~basecrossslipmodel)**() =default |
| virtual void | **[addToCrossSlip](structmodel_1_1_base_cross_slip_model#function-addtocrossslip)**(const [NetworkLinkType](structmodel_1_1_base_cross_slip_model#typedef-networklinktype) & link, [CrossSlipContainerType](structmodel_1_1_base_cross_slip_model#typedef-crossslipcontainertype) & crossSlipDeq) =0 |
| virtual std::pair< bool, std::pair< int, int > > | **[isCrossSlipLink](structmodel_1_1_base_cross_slip_model#function-iscrosssliplink)**(const [NetworkLinkType](structmodel_1_1_base_cross_slip_model#typedef-networklinktype) & link) =0 |
| std::pair< bool, int > | **[isBaseCrossSlipLink](structmodel_1_1_base_cross_slip_model#function-isbasecrosssliplink)**(const [NetworkLinkType](structmodel_1_1_base_cross_slip_model#typedef-networklinktype) & link) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dim](structmodel_1_1_base_cross_slip_model#variable-dim)**  |
| const double | **[crossSlipDeg](structmodel_1_1_base_cross_slip_model#variable-crossslipdeg)**  |
| const double | **[sinCrossSlip](structmodel_1_1_base_cross_slip_model#variable-sincrossslip)**  |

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


**Reimplemented by**: [model::AthermalCrossSlipModel::addToCrossSlip](structmodel_1_1_athermal_cross_slip_model#function-addtocrossslip), [model::EscaigCrossSlipModelHEX::addToCrossSlip](structmodel_1_1_escaig_cross_slip_model_h_e_x#function-addtocrossslip)


### function isCrossSlipLink

```cpp
virtual std::pair< bool, std::pair< int, int > > isCrossSlipLink(
    const NetworkLinkType & link
) =0
```


**Reimplemented by**: [model::AthermalCrossSlipModel::isCrossSlipLink](structmodel_1_1_athermal_cross_slip_model#function-iscrosssliplink), [model::EscaigCrossSlipModelHEX::isCrossSlipLink](structmodel_1_1_escaig_cross_slip_model_h_e_x#function-iscrosssliplink)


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

Updated on 2026-08-04 at 19:58:17 +0000
