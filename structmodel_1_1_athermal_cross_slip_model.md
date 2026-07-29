---

![Diagram](images/structmodel_1_1_athermal_cross_slip_model__inherit__graph.jpg)
title: model::AthermalCrossSlipModel

---

# model::AthermalCrossSlipModel



 [More...](#detailed-description)


`#include <CrossSlipModels.h>`

Inherits from [model::BaseCrossSlipModel< DislocationNetworkType >](structmodel_1_1_base_cross_slip_model)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [TypeTraits](structmodel_1_1_type_traits)< [DislocationNetworkType](py_mo_d_e_lib_8cxx#typedef-dislocationnetworktype) > | **[TraitsType](structmodel_1_1_athermal_cross_slip_model#typedef-traitstype)**  |
| typedef TraitsType::NetworkLinkType | **[NetworkLinkType](structmodel_1_1_athermal_cross_slip_model#typedef-networklinktype)**  |
| typedef TraitsType::NetworkNodeType | **[NetworkNodeType](structmodel_1_1_athermal_cross_slip_model#typedef-networknodetype)**  |
| typedef std::tuple< std::shared_ptr< [NetworkNodeType](structmodel_1_1_base_cross_slip_model#typedef-networknodetype) >, std::shared_ptr< [NetworkNodeType](structmodel_1_1_base_cross_slip_model#typedef-networknodetype) >, size_t, size_t > | **[CrossSlipTupleType](structmodel_1_1_athermal_cross_slip_model#typedef-crosssliptupletype)**  |
| typedef std::deque< [CrossSlipTupleType](structmodel_1_1_base_cross_slip_model#typedef-crosssliptupletype) > | **[CrossSlipContainerType](structmodel_1_1_athermal_cross_slip_model#typedef-crossslipcontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[AthermalCrossSlipModel](structmodel_1_1_athermal_cross_slip_model#function-athermalcrossslipmodel)**(const [DDtraitsIO](structmodel_1_1_d_dtraits_i_o) & traitsIO) |
| virtual void | **[addToCrossSlip](structmodel_1_1_athermal_cross_slip_model#function-addtocrossslip)**(const [NetworkLinkType](structmodel_1_1_base_cross_slip_model#typedef-networklinktype) & link, [CrossSlipContainerType](structmodel_1_1_base_cross_slip_model#typedef-crossslipcontainertype) & crossSlipDeq) override |
| virtual std::pair< bool, std::pair< int, int > > | **[isCrossSlipLink](structmodel_1_1_athermal_cross_slip_model#function-iscrosssliplink)**(const [NetworkLinkType](structmodel_1_1_base_cross_slip_model#typedef-networklinktype) & link) override |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dim](structmodel_1_1_athermal_cross_slip_model#variable-dim)**  |

## Additional inherited members

**Public Functions inherited from [model::BaseCrossSlipModel< DislocationNetworkType >](structmodel_1_1_base_cross_slip_model)**

|                | Name           |
| -------------- | -------------- |
| | **[BaseCrossSlipModel](structmodel_1_1_base_cross_slip_model#function-basecrossslipmodel)**(const [DDtraitsIO](structmodel_1_1_d_dtraits_i_o) & traitsIO) |
| virtual | **[~BaseCrossSlipModel](structmodel_1_1_base_cross_slip_model#function-~basecrossslipmodel)**() =default |
| std::pair< bool, int > | **[isBaseCrossSlipLink](structmodel_1_1_base_cross_slip_model#function-isbasecrosssliplink)**(const [NetworkLinkType](structmodel_1_1_base_cross_slip_model#typedef-networklinktype) & link) const |

**Public Attributes inherited from [model::BaseCrossSlipModel< DislocationNetworkType >](structmodel_1_1_base_cross_slip_model)**

|                | Name           |
| -------------- | -------------- |
| const double | **[crossSlipDeg](structmodel_1_1_base_cross_slip_model#variable-crossslipdeg)**  |
| const double | **[sinCrossSlip](structmodel_1_1_base_cross_slip_model#variable-sincrossslip)**  |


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


**Reimplements**: [model::BaseCrossSlipModel::addToCrossSlip](structmodel_1_1_base_cross_slip_model#function-addtocrossslip)


### function isCrossSlipLink

```cpp
virtual std::pair< bool, std::pair< int, int > > isCrossSlipLink(
    const NetworkLinkType & link
) override
```


**Reimplements**: [model::BaseCrossSlipModel::isCrossSlipLink](structmodel_1_1_base_cross_slip_model#function-iscrosssliplink)


## Public Attributes Documentation

### variable dim

```cpp
static constexpr int dim =TraitsType::dim;
```


-------------------------------

Updated on 2026-07-29 at 15:48:48 +0000
