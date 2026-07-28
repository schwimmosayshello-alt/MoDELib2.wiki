---
title: Doxybook/DefaultTemplates.hpp

---

# Doxybook/DefaultTemplates.hpp



## Namespaces

| Name           |
| -------------- |
| **[Doxybook2](namespace_doxybook2)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[Doxybook2::DefaultTemplate](struct_doxybook2_1_1_default_template)**  |




## Source code

```cpp
#pragma once

#include <string>
#include <unordered_map>
#include <vector>

namespace Doxybook2 {
    struct DefaultTemplate {
        std::string src;
        std::vector<std::string> dependencies;
    };

    extern std::unordered_map<std::string, DefaultTemplate> defaultTemplates;
    extern void saveDefaultTemplates(const std::string& path);
} // namespace Doxybook2
```


-------------------------------

Updated on 2026-07-28 at 15:12:11 +0000
