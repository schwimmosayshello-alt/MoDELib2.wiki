---

![Diagram](images/structmodel_1_1_escaig_cross_slip_model_h_e_x__inherit__graph.jpg)
title: model::EscaigCrossSlipModelHEX

---

# model::EscaigCrossSlipModelHEX



 [More...](#detailed-description)


`#include <CrossSlipModels.h>`

Inherits from [model::BaseCrossSlipModel< DislocationNetworkType >](structmodel_1_1_base_cross_slip_model)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [TypeTraits](structmodel_1_1_type_traits)< [DislocationNetworkType](py_mo_d_e_lib_8cxx#typedef-dislocationnetworktype) > | **[TraitsType](structmodel_1_1_escaig_cross_slip_model_h_e_x#typedef-traitstype)**  |
| typedef TraitsType::NetworkLinkType | **[NetworkLinkType](structmodel_1_1_escaig_cross_slip_model_h_e_x#typedef-networklinktype)**  |
| typedef TraitsType::NetworkNodeType | **[NetworkNodeType](structmodel_1_1_escaig_cross_slip_model_h_e_x#typedef-networknodetype)**  |
| typedef std::tuple< std::shared_ptr< [NetworkNodeType](structmodel_1_1_base_cross_slip_model#typedef-networknodetype) >, std::shared_ptr< [NetworkNodeType](structmodel_1_1_base_cross_slip_model#typedef-networknodetype) >, size_t, size_t > | **[CrossSlipTupleType](structmodel_1_1_escaig_cross_slip_model_h_e_x#typedef-crosssliptupletype)**  |
| typedef std::deque< [CrossSlipTupleType](structmodel_1_1_base_cross_slip_model#typedef-crosssliptupletype) > | **[CrossSlipContainerType](structmodel_1_1_escaig_cross_slip_model_h_e_x#typedef-crossslipcontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[EscaigCrossSlipModelHEX](structmodel_1_1_escaig_cross_slip_model_h_e_x#function-escaigcrossslipmodelhex)**(const [PolycrystallineMaterialBase](structmodel_1_1_polycrystalline_material_base) & material, const [DDtraitsIO](structmodel_1_1_d_dtraits_i_o) & traitsIO) |
| double | **[crossSlipRateKernel](structmodel_1_1_escaig_cross_slip_model_h_e_x#function-crossslipratekernel)**(const int & k, const [NetworkLinkType](structmodel_1_1_base_cross_slip_model#typedef-networklinktype) & link, const [SlipSystem](structmodel_1_1_slip_system) & css, const double & w, const double & L, const double & dE, const double & Veg, const double & Vsc, const double & Vec) const |
| virtual void | **[addToCrossSlip](structmodel_1_1_escaig_cross_slip_model_h_e_x#function-addtocrossslip)**(const [NetworkLinkType](structmodel_1_1_base_cross_slip_model#typedef-networklinktype) & link, [CrossSlipContainerType](structmodel_1_1_base_cross_slip_model#typedef-crossslipcontainertype) & crossSlipDeq) override |
| virtual std::pair< bool, std::pair< int, int > > | **[isCrossSlipLink](structmodel_1_1_escaig_cross_slip_model_h_e_x#function-iscrosssliplink)**(const [NetworkLinkType](structmodel_1_1_base_cross_slip_model#typedef-networklinktype) & link) override |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dim](structmodel_1_1_escaig_cross_slip_model_h_e_x#variable-dim)**  |
| std::random_device | **[rd](structmodel_1_1_escaig_cross_slip_model_h_e_x#variable-rd)**  |
| std::mt19937 | **[gen](structmodel_1_1_escaig_cross_slip_model_h_e_x#variable-gen)**  |
| std::uniform_real_distribution | **[dist](structmodel_1_1_escaig_cross_slip_model_h_e_x#variable-dist)**  |
| const bool | **[enableBasalSlipSystems](structmodel_1_1_escaig_cross_slip_model_h_e_x#variable-enablebasalslipsystems)**  |
| const bool | **[enablePrismaticSlipSystems](structmodel_1_1_escaig_cross_slip_model_h_e_x#variable-enableprismaticslipsystems)**  |
| const bool | **[enablePyramidalSlipSystems](structmodel_1_1_escaig_cross_slip_model_h_e_x#variable-enablepyramidalslipsystems)**  |
| const double | **[csw](structmodel_1_1_escaig_cross_slip_model_h_e_x#variable-csw)**  |
| const double | **[csLb](structmodel_1_1_escaig_cross_slip_model_h_e_x#variable-cslb)**  |
| const double | **[csLp](structmodel_1_1_escaig_cross_slip_model_h_e_x#variable-cslp)**  |
| const double | **[csb2pE](structmodel_1_1_escaig_cross_slip_model_h_e_x#variable-csb2pe)**  |
| const double | **[csb2pVeg](structmodel_1_1_escaig_cross_slip_model_h_e_x#variable-csb2pveg)**  |
| const double | **[csb2pVsc](structmodel_1_1_escaig_cross_slip_model_h_e_x#variable-csb2pvsc)**  |
| const double | **[csb2pVec](structmodel_1_1_escaig_cross_slip_model_h_e_x#variable-csb2pvec)**  |
| const double | **[csp2bE](structmodel_1_1_escaig_cross_slip_model_h_e_x#variable-csp2be)**  |
| const double | **[csp2bVeg](structmodel_1_1_escaig_cross_slip_model_h_e_x#variable-csp2bveg)**  |
| const double | **[csp2bVsc](structmodel_1_1_escaig_cross_slip_model_h_e_x#variable-csp2bvsc)**  |
| const double | **[csp2bVec](structmodel_1_1_escaig_cross_slip_model_h_e_x#variable-csp2bvec)**  |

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

Updated on 2026-08-12 at 16:27:00 +0000
