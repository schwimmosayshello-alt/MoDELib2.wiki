---
title: Doxybook/TextPlainPrinter.hpp

---

# Doxybook/TextPlainPrinter.hpp



## Namespaces

| Name           |
| -------------- |
| **[Doxybook2](namespace_doxybook2)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[Doxybook2::TextPlainPrinter](class_doxybook2_1_1_text_plain_printer)**  |




## Source code

```cpp
#pragma once
#include "TextPrinter.hpp"

namespace Doxybook2 {
    class TextPlainPrinter : public TextPrinter {
    public:
        explicit TextPlainPrinter(const Config& config, const Doxygen& doxygen)
            : TextPrinter(config, doxygen) {

        }

        std::string print(const XmlTextParser::Node& node, const std::string& language) const override;

    private:
        void print(std::stringstream& ss, const XmlTextParser::Node& node) const;
    };
}
```


-------------------------------

Updated on 2026-07-29 at 15:38:57 +0000
