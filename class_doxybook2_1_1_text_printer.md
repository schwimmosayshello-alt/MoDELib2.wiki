---

![Diagram](images/class_doxybook2_1_1_text_printer__inherit__graph.jpg)
title: Doxybook2::TextPrinter

---

# Doxybook2::TextPrinter






`#include <TextPrinter.hpp>`

Inherited by [Doxybook2::TextMarkdownPrinter](class_doxybook2_1_1_text_markdown_printer), [Doxybook2::TextPlainPrinter](class_doxybook2_1_1_text_plain_printer)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[TextPrinter](class_doxybook2_1_1_text_printer#function-textprinter)**(const [Config](struct_doxybook2_1_1_config) & config, const [Doxygen](class_doxybook2_1_1_doxygen) & doxygen) |
| virtual | **[~TextPrinter](class_doxybook2_1_1_text_printer#function-~textprinter)**() =default |
| virtual [std::string](triangle_8cpp#variable-string) | **[print](class_doxybook2_1_1_text_printer#function-print)**(const [XmlTextParser::Node](struct_doxybook2_1_1_xml_text_parser_1_1_node) & node, const [std::string](triangle_8cpp#variable-string) & language ="cpp") const =0 |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| const [Config](struct_doxybook2_1_1_config) & | **[config](class_doxybook2_1_1_text_printer#variable-config)**  |
| const [Doxygen](class_doxybook2_1_1_doxygen) & | **[doxygen](class_doxybook2_1_1_text_printer#variable-doxygen)**  |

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


**Reimplemented by**: [Doxybook2::TextMarkdownPrinter::print](class_doxybook2_1_1_text_markdown_printer#function-print), [Doxybook2::TextPlainPrinter::print](class_doxybook2_1_1_text_plain_printer#function-print)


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

Updated on 2026-07-29 at 15:47:13 +0000
