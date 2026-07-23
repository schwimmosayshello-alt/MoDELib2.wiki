---
title: Doxybook2::TextMarkdownPrinter

---

# Doxybook2::TextMarkdownPrinter






`#include <TextMarkdownPrinter.hpp>`

Inherits from [Doxybook2::TextPrinter](Classes/class_doxybook2_1_1_text_printer.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[TextMarkdownPrinter](Classes/class_doxybook2_1_1_text_markdown_printer.md#function-textmarkdownprinter)**(const [Config](Classes/struct_doxybook2_1_1_config.md) & config, [std::string](Files/triangle_8cpp.md#variable-string) inputDir, const [Doxygen](Classes/class_doxybook2_1_1_doxygen.md) & doxygen) |
| virtual [std::string](Files/triangle_8cpp.md#variable-string) | **[print](Classes/class_doxybook2_1_1_text_markdown_printer.md#function-print)**(const [XmlTextParser::Node](Classes/struct_doxybook2_1_1_xml_text_parser_1_1_node.md) & node, const [std::string](Files/triangle_8cpp.md#variable-string) & language) const override |

## Additional inherited members

**Public Functions inherited from [Doxybook2::TextPrinter](Classes/class_doxybook2_1_1_text_printer.md)**

|                | Name           |
| -------------- | -------------- |
| | **[TextPrinter](Classes/class_doxybook2_1_1_text_printer.md#function-textprinter)**(const [Config](Classes/struct_doxybook2_1_1_config.md) & config, const [Doxygen](Classes/class_doxybook2_1_1_doxygen.md) & doxygen) |
| virtual | **[~TextPrinter](Classes/class_doxybook2_1_1_text_printer.md#function-~textprinter)**() =default |

**Protected Attributes inherited from [Doxybook2::TextPrinter](Classes/class_doxybook2_1_1_text_printer.md)**

|                | Name           |
| -------------- | -------------- |
| const [Config](Classes/struct_doxybook2_1_1_config.md) & | **[config](Classes/class_doxybook2_1_1_text_printer.md#variable-config)**  |
| const [Doxygen](Classes/class_doxybook2_1_1_doxygen.md) & | **[doxygen](Classes/class_doxybook2_1_1_text_printer.md#variable-doxygen)**  |


## Public Functions Documentation

### function TextMarkdownPrinter

```cpp
inline explicit TextMarkdownPrinter(
    const Config & config,
    std::string inputDir,
    const Doxygen & doxygen
)
```


### function print

```cpp
virtual std::string print(
    const XmlTextParser::Node & node,
    const std::string & language
) const override
```


**Reimplements**: [Doxybook2::TextPrinter::print](Classes/class_doxybook2_1_1_text_printer.md#function-print)


-------------------------------

Updated on 2026-07-23 at 17:34:07 +0000