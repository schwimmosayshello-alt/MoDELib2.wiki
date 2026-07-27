---
title: Doxybook/TextMarkdownPrinter.hpp

---

# Doxybook/TextMarkdownPrinter.hpp



## Namespaces

| Name           |
| -------------- |
| **[Doxybook2](Namespaces/namespace_doxybook2.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[Doxybook2::TextMarkdownPrinter](Classes/class_doxybook2_1_1_text_markdown_printer.md)**  |




## Source code

```cpp
#pragma once
#include "TextPrinter.hpp"
#include <sstream>
namespace Doxybook2 {
    class TextMarkdownPrinter : public TextPrinter {
      public:
        explicit TextMarkdownPrinter(const Config& config, std::string inputDir, const Doxygen& doxygen)
            : TextPrinter(config, doxygen), inputDir(std::move(inputDir)) {
        }

        std::string print(const XmlTextParser::Node& node, const std::string& language) const override;

      private:
        struct ListData {
            int counter{0};
            bool ordered{false};
        };

        struct PrintData {
            std::stringstream ss;
            int indent{0};
            std::list<ListData> lists;
            bool quote{false};
            bool eol{false};
            bool tableHeader{false};
            bool inComputerOutput{false};
            bool validLink{false};
        };

        void print(PrintData& data,
            const XmlTextParser::Node* parent,
            const XmlTextParser::Node* node,
            const XmlTextParser::Node* previous,
            const XmlTextParser::Node* next,
            const std::string& language) const;

        void programlisting(PrintData& data, const XmlTextParser::Node& node) const;

        std::string inputDir;
    };
} // namespace Doxybook2
```


-------------------------------

Updated on 2026-07-27 at 18:56:12 +0000
