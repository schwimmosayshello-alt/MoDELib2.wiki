---
title: Doxybook/Exception.hpp

---

# Doxybook/Exception.hpp



## Namespaces

| Name           |
| -------------- |
| **[Doxybook2](namespace_doxybook2)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[Doxybook2::Exception](class_doxybook2_1_1_exception)**  |




## Source code

```cpp
#pragma once
#include <string>

namespace Doxybook2 {
    class Exception : public std::exception {
    public:
        Exception() = default;

        explicit Exception(std::string msg)
            : msg(std::move(msg)) {

        }

        const char* what() const throw() override {
            return msg.c_str();
        }

    private:
        std::string msg;
    };
}
```


-------------------------------

Updated on 2026-07-28 at 15:18:38 +0000
