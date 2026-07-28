---
title: model::IDreaderKeySelector

---

# model::IDreaderKeySelector



 [More...](#detailed-description)


`#include <IDreader.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef long long int | **[SingleKeyType](Classes/structmodel_1_1_i_dreader_key_selector.md#typedef-singlekeytype)**  |
| typedef std::array< [SingleKeyType](Classes/structmodel_1_1_i_dreader_key_selector.md#typedef-singlekeytype), keySize > | **[KeyType](Classes/structmodel_1_1_i_dreader_key_selector.md#typedef-keytype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [SingleKeyType](Classes/structmodel_1_1_i_dreader_key_selector.md#typedef-singlekeytype) & | **[keyElement](Classes/structmodel_1_1_i_dreader_key_selector.md#function-keyelement)**([KeyType](Classes/structmodel_1_1_i_dreader_key_selector.md#typedef-keytype) & key, const size_t & k) |

## Detailed Description

```cpp
template <int keySize>
struct model::IDreaderKeySelector;
```

## Public Types Documentation

### typedef SingleKeyType

```cpp
typedef long long int model::IDreaderKeySelector< keySize >::SingleKeyType;
```


### typedef KeyType

```cpp
typedef std::array<SingleKeyType, keySize> model::IDreaderKeySelector< keySize >::KeyType;
```


## Public Functions Documentation

### function keyElement

```cpp
static inline SingleKeyType & keyElement(
    KeyType & key,
    const size_t & k
)
```


-------------------------------

Updated on 2026-07-28 at 15:02:37 +0000