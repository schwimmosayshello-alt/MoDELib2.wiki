---
title: Doxybook/Exception.hpp

---

# Doxybook/Exception.hpp



## Namespaces

| Name           |
| -------------- |
| **[Doxybook2](Namespaces/namespace_doxybook2.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[Doxybook2::Exception](Classes/class_doxybook2_1_1_exception.md)**  |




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

Updated on 2026-07-28 at 14:36:37 +0000
