---

![Diagram](images/structmodel_1_1_i_dreader_key_selector__coll__graph.jpg)
title: model::IDreaderKeySelector

---

# model::IDreaderKeySelector



 [More...](#detailed-description)


`#include <IDreader.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef long long int | **[SingleKeyType](structmodel_1_1_i_dreader_key_selector#typedef-singlekeytype)**  |
| typedef std::array< [SingleKeyType](structmodel_1_1_i_dreader_key_selector#typedef-singlekeytype), keySize > | **[KeyType](structmodel_1_1_i_dreader_key_selector#typedef-keytype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [SingleKeyType](structmodel_1_1_i_dreader_key_selector#typedef-singlekeytype) & | **[keyElement](structmodel_1_1_i_dreader_key_selector#function-keyelement)**([KeyType](structmodel_1_1_i_dreader_key_selector#typedef-keytype) & key, const size_t & k) |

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

Updated on 2026-07-29 at 15:56:19 +0000
