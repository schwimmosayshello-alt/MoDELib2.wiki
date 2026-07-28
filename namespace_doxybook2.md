---
title: Doxybook2

---

# Doxybook2



## Namespaces

| Name           |
| -------------- |
| **[Doxybook2::Path](Namespaces/namespace_doxybook2_1_1_path.md)**  |
| **[Doxybook2::Utils](Namespaces/namespace_doxybook2_1_1_utils.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[Doxybook2::Config](Classes/struct_doxybook2_1_1_config.md)**  |
| struct | **[Doxybook2::DefaultTemplate](Classes/struct_doxybook2_1_1_default_template.md)**  |
| class | **[Doxybook2::Doxygen](Classes/class_doxybook2_1_1_doxygen.md)**  |
| class | **[Doxybook2::Exception](Classes/class_doxybook2_1_1_exception.md)**  |
| class | **[Doxybook2::Generator](Classes/class_doxybook2_1_1_generator.md)**  |
| class | **[Doxybook2::JsonConverter](Classes/class_doxybook2_1_1_json_converter.md)**  |
| class | **[Doxybook2::Node](Classes/class_doxybook2_1_1_node.md)**  |
| class | **[Doxybook2::Renderer](Classes/class_doxybook2_1_1_renderer.md)**  |
| class | **[Doxybook2::TextMarkdownPrinter](Classes/class_doxybook2_1_1_text_markdown_printer.md)**  |
| class | **[Doxybook2::TextPlainPrinter](Classes/class_doxybook2_1_1_text_plain_printer.md)**  |
| class | **[Doxybook2::TextPrinter](Classes/class_doxybook2_1_1_text_printer.md)**  |
| class | **[Doxybook2::Xml](Classes/class_doxybook2_1_1_xml.md)**  |
| class | **[Doxybook2::XmlTextParser](Classes/class_doxybook2_1_1_xml_text_parser.md)**  |

## Types

|                | Name           |
| -------------- | -------------- |
| enum class| **[Kind](Namespaces/namespace_doxybook2.md#enum-kind)** { INDEX, DEFINE, CLASS, NAMESPACE, STRUCT, INTERFACE, FUNCTION, VARIABLE, TYPEDEF, USING, FRIEND, ENUM, ENUMVALUE, UNION, DIR, FILE, MODULE, PAGE, EXAMPLE, SIGNAL, SLOT, PROPERTY, EVENT, JAVAENUM, JAVAENUMCONSTANT} |
| enum class| **[Visibility](Namespaces/namespace_doxybook2.md#enum-visibility)** { PUBLIC, PROTECTED, PRIVATE, PACKAGE} |
| enum class| **[Virtual](Namespaces/namespace_doxybook2.md#enum-virtual)** { NON_VIRTUAL, VIRTUAL, PURE_VIRTUAL} |
| enum class| **[Type](Namespaces/namespace_doxybook2.md#enum-type)** { NONE, DEFINES, FUNCTIONS, NAMESPACES, CLASSES, ATTRIBUTES, TYPES, DIRS, FILES, MODULES, FRIENDS, PAGES, EXAMPLES, SIGNALS, SLOTS, EVENTS, PROPERTIES, JAVAENUMCONSTANTS} |
| enum class| **[FolderCategory](Namespaces/namespace_doxybook2.md#enum-foldercategory)** { CLASSES, NAMESPACES, MODULES, PAGES, FILES, EXAMPLES} |
| typedef std::shared_ptr< [Node](Classes/class_doxybook2_1_1_node.md) > | **[NodePtr](Namespaces/namespace_doxybook2.md#typedef-nodeptr)**  |
| typedef std::unordered_map< [std::string](Files/triangle_8cpp.md#variable-string), [NodePtr](Namespaces/namespace_doxybook2.md#typedef-nodeptr) > | **[NodeCacheMap](Namespaces/namespace_doxybook2.md#typedef-nodecachemap)**  |

## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[loadConfig](Namespaces/namespace_doxybook2.md#function-loadconfig)**([Config](Classes/struct_doxybook2_1_1_config.md) & config, const [std::string](Files/triangle_8cpp.md#variable-string) & path) |
| void | **[loadConfigData](Namespaces/namespace_doxybook2.md#function-loadconfigdata)**([Config](Classes/struct_doxybook2_1_1_config.md) & config, const [std::string](Files/triangle_8cpp.md#variable-string) & src) |
| void | **[saveConfig](Namespaces/namespace_doxybook2.md#function-saveconfig)**([Config](Classes/struct_doxybook2_1_1_config.md) & config, const [std::string](Files/triangle_8cpp.md#variable-string) & path) |
| void | **[saveDefaultTemplates](Namespaces/namespace_doxybook2.md#function-savedefaulttemplates)**(const [std::string](Files/triangle_8cpp.md#variable-string) & path) |
| [Kind](Namespaces/namespace_doxybook2.md#enum-kind) | **[toEnumKind](Namespaces/namespace_doxybook2.md#function-toenumkind)**(const [std::string](Files/triangle_8cpp.md#variable-string) & str) |
| [Type](Namespaces/namespace_doxybook2.md#enum-type) | **[toEnumType](Namespaces/namespace_doxybook2.md#function-toenumtype)**(const [std::string](Files/triangle_8cpp.md#variable-string) & str) |
| [Visibility](Namespaces/namespace_doxybook2.md#enum-visibility) | **[toEnumVisibility](Namespaces/namespace_doxybook2.md#function-toenumvisibility)**(const [std::string](Files/triangle_8cpp.md#variable-string) & str) |
| [Virtual](Namespaces/namespace_doxybook2.md#enum-virtual) | **[toEnumVirtual](Namespaces/namespace_doxybook2.md#function-toenumvirtual)**(const [std::string](Files/triangle_8cpp.md#variable-string) & str) |
| [FolderCategory](Namespaces/namespace_doxybook2.md#enum-foldercategory) | **[toEnumFolderCategory](Namespaces/namespace_doxybook2.md#function-toenumfoldercategory)**(const [std::string](Files/triangle_8cpp.md#variable-string) & str) |
| [std::string](Files/triangle_8cpp.md#variable-string) | **[toStr](Namespaces/namespace_doxybook2.md#function-tostr)**([Kind](Namespaces/namespace_doxybook2.md#enum-kind) value) |
| [std::string](Files/triangle_8cpp.md#variable-string) | **[toStr](Namespaces/namespace_doxybook2.md#function-tostr)**([Type](Namespaces/namespace_doxybook2.md#enum-type) value) |
| [std::string](Files/triangle_8cpp.md#variable-string) | **[toStr](Namespaces/namespace_doxybook2.md#function-tostr)**([Visibility](Namespaces/namespace_doxybook2.md#enum-visibility) value) |
| [std::string](Files/triangle_8cpp.md#variable-string) | **[toStr](Namespaces/namespace_doxybook2.md#function-tostr)**([Virtual](Namespaces/namespace_doxybook2.md#enum-virtual) value) |
| [std::string](Files/triangle_8cpp.md#variable-string) | **[toStr](Namespaces/namespace_doxybook2.md#function-tostr)**([FolderCategory](Namespaces/namespace_doxybook2.md#enum-foldercategory) value) |
| [Type](Namespaces/namespace_doxybook2.md#enum-type) | **[kindToType](Namespaces/namespace_doxybook2.md#function-kindtotype)**([Kind](Namespaces/namespace_doxybook2.md#enum-kind) kind) |
| bool | **[isKindLanguage](Namespaces/namespace_doxybook2.md#function-iskindlanguage)**([Kind](Namespaces/namespace_doxybook2.md#enum-kind) kind) |
| bool | **[isKindStructured](Namespaces/namespace_doxybook2.md#function-iskindstructured)**([Kind](Namespaces/namespace_doxybook2.md#enum-kind) kind) |
| bool | **[isKindFile](Namespaces/namespace_doxybook2.md#function-iskindfile)**([Kind](Namespaces/namespace_doxybook2.md#enum-kind) kind) |
| [std::string](Files/triangle_8cpp.md#variable-string) | **[typeFolderCategoryToFolderName](Namespaces/namespace_doxybook2.md#function-typefoldercategorytofoldername)**(const [Config](Classes/struct_doxybook2_1_1_config.md) & config, [FolderCategory](Namespaces/namespace_doxybook2.md#enum-foldercategory) type) |
| [std::string](Files/triangle_8cpp.md#variable-string) | **[typeToFolderName](Namespaces/namespace_doxybook2.md#function-typetofoldername)**(const [Config](Classes/struct_doxybook2_1_1_config.md) & config, [Type](Namespaces/namespace_doxybook2.md#enum-type) type) |
| [std::string](Files/triangle_8cpp.md#variable-string) | **[typeToIndexName](Namespaces/namespace_doxybook2.md#function-typetoindexname)**(const [Config](Classes/struct_doxybook2_1_1_config.md) & config, [FolderCategory](Namespaces/namespace_doxybook2.md#enum-foldercategory) type) |
| [std::string](Files/triangle_8cpp.md#variable-string) | **[typeToIndexTemplate](Namespaces/namespace_doxybook2.md#function-typetoindextemplate)**(const [Config](Classes/struct_doxybook2_1_1_config.md) & config, [FolderCategory](Namespaces/namespace_doxybook2.md#enum-foldercategory) type) |
| [std::string](Files/triangle_8cpp.md#variable-string) | **[typeToIndexTitle](Namespaces/namespace_doxybook2.md#function-typetoindextitle)**(const [Config](Classes/struct_doxybook2_1_1_config.md) & config, [FolderCategory](Namespaces/namespace_doxybook2.md#enum-foldercategory) type) |
| void | **[to_json](Namespaces/namespace_doxybook2.md#function-to-json)**(nlohmann::json & j, const [Visibility](Namespaces/namespace_doxybook2.md#enum-visibility) & p) |
| void | **[from_json](Namespaces/namespace_doxybook2.md#function-from-json)**(const nlohmann::json & j, [Visibility](Namespaces/namespace_doxybook2.md#enum-visibility) & p) |
| void | **[to_json](Namespaces/namespace_doxybook2.md#function-to-json)**(nlohmann::json & j, const [FolderCategory](Namespaces/namespace_doxybook2.md#enum-foldercategory) & p) |
| void | **[from_json](Namespaces/namespace_doxybook2.md#function-from-json)**(const nlohmann::json & j, [FolderCategory](Namespaces/namespace_doxybook2.md#enum-foldercategory) & p) |

## Attributes

|                | Name           |
| -------------- | -------------- |
| std::unordered_map< [std::string](Files/triangle_8cpp.md#variable-string), [DefaultTemplate](Classes/struct_doxybook2_1_1_default_template.md) > | **[defaultTemplates](Namespaces/namespace_doxybook2.md#variable-defaulttemplates)**  |

## Types Documentation

### enum Kind

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| INDEX | |   |
| DEFINE | |   |
| CLASS | |   |
| NAMESPACE | |   |
| STRUCT | |   |
| INTERFACE | |   |
| FUNCTION | |   |
| VARIABLE | |   |
| TYPEDEF | |   |
| USING | |   |
| FRIEND | |   |
| ENUM | |   |
| ENUMVALUE | |   |
| UNION | |   |
| DIR | |   |
| FILE | |   |
| MODULE | |   |
| PAGE | |   |
| EXAMPLE | |   |
| SIGNAL | |   |
| SLOT | |   |
| PROPERTY | |   |
| EVENT | |   |
| JAVAENUM | |   |
| JAVAENUMCONSTANT | |   |




### enum Visibility

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| PUBLIC | |   |
| PROTECTED | |   |
| PRIVATE | |   |
| PACKAGE | |   |




### enum Virtual

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| NON_VIRTUAL | |   |
| VIRTUAL | |   |
| PURE_VIRTUAL | |   |




### enum Type

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| NONE | |   |
| DEFINES | |   |
| FUNCTIONS | |   |
| NAMESPACES | |   |
| CLASSES | |   |
| ATTRIBUTES | |   |
| TYPES | |   |
| DIRS | |   |
| FILES | |   |
| MODULES | |   |
| FRIENDS | |   |
| PAGES | |   |
| EXAMPLES | |   |
| SIGNALS | |   |
| SLOTS | |   |
| EVENTS | |   |
| PROPERTIES | |   |
| JAVAENUMCONSTANTS | |   |




### enum FolderCategory

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| CLASSES | |   |
| NAMESPACES | |   |
| MODULES | |   |
| PAGES | |   |
| FILES | |   |
| EXAMPLES | |   |




### typedef NodePtr

```cpp
typedef std::shared_ptr<Node> Doxybook2::NodePtr;
```


### typedef NodeCacheMap

```cpp
typedef std::unordered_map<std::string, NodePtr> Doxybook2::NodeCacheMap;
```



## Functions Documentation

### function loadConfig

```cpp
void loadConfig(
    Config & config,
    const std::string & path
)
```


### function loadConfigData

```cpp
void loadConfigData(
    Config & config,
    const std::string & src
)
```


### function saveConfig

```cpp
void saveConfig(
    Config & config,
    const std::string & path
)
```


### function saveDefaultTemplates

```cpp
void saveDefaultTemplates(
    const std::string & path
)
```


### function toEnumKind

```cpp
Kind toEnumKind(
    const std::string & str
)
```


### function toEnumType

```cpp
Type toEnumType(
    const std::string & str
)
```


### function toEnumVisibility

```cpp
Visibility toEnumVisibility(
    const std::string & str
)
```


### function toEnumVirtual

```cpp
Virtual toEnumVirtual(
    const std::string & str
)
```


### function toEnumFolderCategory

```cpp
FolderCategory toEnumFolderCategory(
    const std::string & str
)
```


### function toStr

```cpp
std::string toStr(
    Kind value
)
```


### function toStr

```cpp
std::string toStr(
    Type value
)
```


### function toStr

```cpp
std::string toStr(
    Visibility value
)
```


### function toStr

```cpp
std::string toStr(
    Virtual value
)
```


### function toStr

```cpp
std::string toStr(
    FolderCategory value
)
```


### function kindToType

```cpp
Type kindToType(
    Kind kind
)
```


### function isKindLanguage

```cpp
bool isKindLanguage(
    Kind kind
)
```


### function isKindStructured

```cpp
bool isKindStructured(
    Kind kind
)
```


### function isKindFile

```cpp
bool isKindFile(
    Kind kind
)
```


### function typeFolderCategoryToFolderName

```cpp
std::string typeFolderCategoryToFolderName(
    const Config & config,
    FolderCategory type
)
```


### function typeToFolderName

```cpp
std::string typeToFolderName(
    const Config & config,
    Type type
)
```


### function typeToIndexName

```cpp
std::string typeToIndexName(
    const Config & config,
    FolderCategory type
)
```


### function typeToIndexTemplate

```cpp
std::string typeToIndexTemplate(
    const Config & config,
    FolderCategory type
)
```


### function typeToIndexTitle

```cpp
std::string typeToIndexTitle(
    const Config & config,
    FolderCategory type
)
```


### function to_json

```cpp
inline void to_json(
    nlohmann::json & j,
    const Visibility & p
)
```


### function from_json

```cpp
inline void from_json(
    const nlohmann::json & j,
    Visibility & p
)
```


### function to_json

```cpp
inline void to_json(
    nlohmann::json & j,
    const FolderCategory & p
)
```


### function from_json

```cpp
inline void from_json(
    const nlohmann::json & j,
    FolderCategory & p
)
```



## Attributes Documentation

### variable defaultTemplates

```cpp
std::unordered_map< std::string, DefaultTemplate > defaultTemplates;
```





-------------------------------

Updated on 2026-07-28 at 14:46:04 +0000