---

![Diagram](images/class_doxybook2_1_1_text_markdown_printer__inherit__graph.jpg)
title: Doxybook2::TextMarkdownPrinter

---

# Doxybook2::TextMarkdownPrinter






`#include <TextMarkdownPrinter.hpp>`

Inherits from [Doxybook2::TextPrinter](class_doxybook2_1_1_text_printer)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[TextMarkdownPrinter](class_doxybook2_1_1_text_markdown_printer#function-textmarkdownprinter)**(const [Config](struct_doxybook2_1_1_config) & config, [std::string](triangle_8cpp#variable-string) inputDir, const [Doxygen](class_doxybook2_1_1_doxygen) & doxygen) |
| virtual [std::string](triangle_8cpp#variable-string) | **[print](class_doxybook2_1_1_text_markdown_printer#function-print)**(const [XmlTextParser::Node](struct_doxybook2_1_1_xml_text_parser_1_1_node) & node, const [std::string](triangle_8cpp#variable-string) & language) const override |

## Additional inherited members

**Public Functions inherited from [Doxybook2::TextPrinter](class_doxybook2_1_1_text_printer)**

|                | Name           |
| -------------- | -------------- |
| | **[TextPrinter](class_doxybook2_1_1_text_printer#function-textprinter)**(const [Config](struct_doxybook2_1_1_config) & config, const [Doxygen](class_doxybook2_1_1_doxygen) & doxygen) |
| virtual | **[~TextPrinter](class_doxybook2_1_1_text_printer#function-~textprinter)**() =default |

**Protected Attributes inherited from [Doxybook2::TextPrinter](class_doxybook2_1_1_text_printer)**

|                | Name           |
| -------------- | -------------- |
| const [Config](struct_doxybook2_1_1_config) & | **[config](class_doxybook2_1_1_text_printer#variable-config)**  |
| const [Doxygen](class_doxybook2_1_1_doxygen) & | **[doxygen](class_doxybook2_1_1_text_printer#variable-doxygen)**  |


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


**Reimplements**: [Doxybook2::TextPrinter::print](class_doxybook2_1_1_text_printer#function-print)


-------------------------------

Updated on 2026-07-29 at 15:48:49 +0000
