---
title: Doxybook2::JsonConverter

---

# Doxybook2::JsonConverter






`#include <JsonConverter.hpp>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[JsonConverter](Classes/class_doxybook2_1_1_json_converter.md#function-jsonconverter)**(const [Config](Classes/struct_doxybook2_1_1_config.md) & config, const [Doxygen](Classes/class_doxybook2_1_1_doxygen.md) & doxygen, const [TextPrinter](Classes/class_doxybook2_1_1_text_printer.md) & plainPrinter, const [TextPrinter](Classes/class_doxybook2_1_1_text_printer.md) & markdownPrinter) |
| nlohmann::json | **[convert](Classes/class_doxybook2_1_1_json_converter.md#function-convert)**(const [std::vector](Files/infinite_displacement_8m.md#function-vector)< [std::string](Files/triangle_8cpp.md#variable-string) > & vec) const |
| nlohmann::json | **[convert](Classes/class_doxybook2_1_1_json_converter.md#function-convert)**(const [Node::ClassReference](Classes/struct_doxybook2_1_1_node_1_1_class_reference.md) & klasse) const |
| nlohmann::json | **[convert](Classes/class_doxybook2_1_1_json_converter.md#function-convert)**(const [Node::ClassReferences](Classes/class_doxybook2_1_1_node.md#typedef-classreferences) & klasses) const |
| nlohmann::json | **[convert](Classes/class_doxybook2_1_1_json_converter.md#function-convert)**(const [Node::Location](Classes/struct_doxybook2_1_1_node_1_1_location.md) & location) const |
| nlohmann::json | **[convert](Classes/class_doxybook2_1_1_json_converter.md#function-convert)**(const [Node::Param](Classes/struct_doxybook2_1_1_node_1_1_param.md) & param) const |
| nlohmann::json | **[convert](Classes/class_doxybook2_1_1_json_converter.md#function-convert)**(const [Node::ParameterListItem](Classes/struct_doxybook2_1_1_node_1_1_parameter_list_item.md) & parameterItem) const |
| nlohmann::json | **[convert](Classes/class_doxybook2_1_1_json_converter.md#function-convert)**(const [Node::ParameterList](Classes/class_doxybook2_1_1_node.md#typedef-parameterlist) & parameterList) const |
| nlohmann::json | **[convert](Classes/class_doxybook2_1_1_json_converter.md#function-convert)**(const [Node](Classes/class_doxybook2_1_1_node.md) & node) const |
| nlohmann::json | **[convert](Classes/class_doxybook2_1_1_json_converter.md#function-convert)**(const [Node](Classes/class_doxybook2_1_1_node.md) & node, const [Node::Data](Classes/struct_doxybook2_1_1_node_1_1_data.md) & data) const |
| nlohmann::json | **[getAsJson](Classes/class_doxybook2_1_1_json_converter.md#function-getasjson)**(const [Node](Classes/class_doxybook2_1_1_node.md) & node) const |

## Public Functions Documentation

### function JsonConverter

```cpp
explicit JsonConverter(
    const Config & config,
    const Doxygen & doxygen,
    const TextPrinter & plainPrinter,
    const TextPrinter & markdownPrinter
)
```


### function convert

```cpp
nlohmann::json convert(
    const std::vector< std::string > & vec
) const
```


### function convert

```cpp
nlohmann::json convert(
    const Node::ClassReference & klasse
) const
```


### function convert

```cpp
nlohmann::json convert(
    const Node::ClassReferences & klasses
) const
```


### function convert

```cpp
nlohmann::json convert(
    const Node::Location & location
) const
```


### function convert

```cpp
nlohmann::json convert(
    const Node::Param & param
) const
```


### function convert

```cpp
nlohmann::json convert(
    const Node::ParameterListItem & parameterItem
) const
```


### function convert

```cpp
nlohmann::json convert(
    const Node::ParameterList & parameterList
) const
```


### function convert

```cpp
nlohmann::json convert(
    const Node & node
) const
```


### function convert

```cpp
nlohmann::json convert(
    const Node & node,
    const Node::Data & data
) const
```


### function getAsJson

```cpp
nlohmann::json getAsJson(
    const Node & node
) const
```


-------------------------------

Updated on 2026-07-19 at 19:11:58 +0000