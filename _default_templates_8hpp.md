---
title: Doxybook/DefaultTemplates.hpp

---

# Doxybook/DefaultTemplates.hpp



## Namespaces

| Name           |
| -------------- |
| **[Doxybook2](Namespaces/namespace_doxybook2.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[Doxybook2::DefaultTemplate](Classes/struct_doxybook2_1_1_default_template.md)**  |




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

Updated on 2026-07-21 at 18:38:12 +0000
