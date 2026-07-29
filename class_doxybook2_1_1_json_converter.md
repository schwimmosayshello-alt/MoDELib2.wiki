---

![Diagram](images/class_doxybook2_1_1_json_converter__coll__graph.jpg)
title: Doxybook2::JsonConverter

---

# Doxybook2::JsonConverter






`#include <JsonConverter.hpp>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[JsonConverter](class_doxybook2_1_1_json_converter#function-jsonconverter)**(const [Config](struct_doxybook2_1_1_config) & config, const [Doxygen](class_doxybook2_1_1_doxygen) & doxygen, const [TextPrinter](class_doxybook2_1_1_text_printer) & plainPrinter, const [TextPrinter](class_doxybook2_1_1_text_printer) & markdownPrinter) |
| nlohmann::json | **[convert](class_doxybook2_1_1_json_converter#function-convert)**(const [std::vector](infinite_displacement_8m#function-vector)< [std::string](triangle_8cpp#variable-string) > & vec) const |
| nlohmann::json | **[convert](class_doxybook2_1_1_json_converter#function-convert)**(const [Node::ClassReference](struct_doxybook2_1_1_node_1_1_class_reference) & klasse) const |
| nlohmann::json | **[convert](class_doxybook2_1_1_json_converter#function-convert)**(const [Node::ClassReferences](class_doxybook2_1_1_node#typedef-classreferences) & klasses) const |
| nlohmann::json | **[convert](class_doxybook2_1_1_json_converter#function-convert)**(const [Node::Location](struct_doxybook2_1_1_node_1_1_location) & location) const |
| nlohmann::json | **[convert](class_doxybook2_1_1_json_converter#function-convert)**(const [Node::Param](struct_doxybook2_1_1_node_1_1_param) & param) const |
| nlohmann::json | **[convert](class_doxybook2_1_1_json_converter#function-convert)**(const [Node::ParameterListItem](struct_doxybook2_1_1_node_1_1_parameter_list_item) & parameterItem) const |
| nlohmann::json | **[convert](class_doxybook2_1_1_json_converter#function-convert)**(const [Node::ParameterList](class_doxybook2_1_1_node#typedef-parameterlist) & parameterList) const |
| nlohmann::json | **[convert](class_doxybook2_1_1_json_converter#function-convert)**(const [Node](class_doxybook2_1_1_node) & node) const |
| nlohmann::json | **[convert](class_doxybook2_1_1_json_converter#function-convert)**(const [Node](class_doxybook2_1_1_node) & node, const [Node::Data](struct_doxybook2_1_1_node_1_1_data) & data) const |
| nlohmann::json | **[getAsJson](class_doxybook2_1_1_json_converter#function-getasjson)**(const [Node](class_doxybook2_1_1_node) & node) const |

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

Updated on 2026-07-29 at 15:38:56 +0000
