---

![Diagram](images/structmodel_1_1_equal_iterator_range__inherit__graph.jpg)
title: model::EqualIteratorRange

---

# model::EqualIteratorRange



 [More...](#detailed-description)


`#include <EqualIteratorRange.h>`

Inherits from std::deque< std::pair< IterType, IterType > >

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[EqualIteratorRange](structmodel_1_1_equal_iterator_range#function-equaliteratorrange)**(const IterType & first, const IterType & last, const size_t & nRanges, const bool & checkRanges =false) |

## Detailed Description

```cpp
template <typename IterType >
struct model::EqualIteratorRange;
```

## Public Functions Documentation

### function EqualIteratorRange

```cpp
inline EqualIteratorRange(
    const IterType & first,
    const IterType & last,
    const size_t & nRanges,
    const bool & checkRanges =false
)
```


-------------------------------

Updated on 2026-08-12 at 15:55:21 +0000
