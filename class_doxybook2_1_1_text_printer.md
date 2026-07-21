---
title: Doxybook2::TextPrinter

---

# Doxybook2::TextPrinter






`#include <TextPrinter.hpp>`

Inherited by [Doxybook2::TextMarkdownPrinter](Classes/class_doxybook2_1_1_text_markdown_printer.md), [Doxybook2::TextPlainPrinter](Classes/class_doxybook2_1_1_text_plain_printer.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[TextPrinter](Classes/class_doxybook2_1_1_text_printer.md#function-textprinter)**(const [Config](Classes/struct_doxybook2_1_1_config.md) & config, const [Doxygen](Classes/class_doxybook2_1_1_doxygen.md) & doxygen) |
| virtual | **[~TextPrinter](Classes/class_doxybook2_1_1_text_printer.md#function-~textprinter)**() =default |
| virtual [std::string](Files/triangle_8cpp.md#variable-string) | **[print](Classes/class_doxybook2_1_1_text_printer.md#function-print)**(const [XmlTextParser::Node](Classes/struct_doxybook2_1_1_xml_text_parser_1_1_node.md) & node, const [std::string](Files/triangle_8cpp.md#variable-string) & language ="cpp") const =0 |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| const [Config](Classes/struct_doxybook2_1_1_config.md) & | **[config](Classes/class_doxybook2_1_1_text_printer.md#variable-config)**  |
| const [Doxygen](Classes/class_doxybook2_1_1_doxygen.md) & | **[doxygen](Classes/class_doxybook2_1_1_text_printer.md#variable-doxygen)**  |

## Public Functions Documentation

### function TextPrinter

```cpp
inline explicit TextPrinter(
    const Config & config,
    const Doxygen & doxygen
)
```


### function ~TextPrinter

```cpp
virtual ~TextPrinter() =default
```


### function print

```cpp
virtual std::string print(
    const XmlTextParser::Node & node,
    const std::string & language ="cpp"
) const =0
```


**Reimplemented by**: [Doxybook2::TextMarkdownPrinter::print](Classes/class_doxybook2_1_1_text_markdown_printer.md#function-print), [Doxybook2::TextPlainPrinter::print](Classes/class_doxybook2_1_1_text_plain_printer.md#function-print)


## Protected Attributes Documentation

### variable config

```cpp
const Config & config;
```


### variable doxygen

```cpp
const Doxygen & doxygen;
```


-------------------------------

Updated on 2026-07-21 at 19:11:21 +0000