---
title: Doxybook2

---

# Doxybook2



## Namespaces

| Name           |
| -------------- |
| **[Doxybook2::Path](namespace_doxybook2_1_1_path)**  |
| **[Doxybook2::Utils](namespace_doxybook2_1_1_utils)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[Doxybook2::Config](struct_doxybook2_1_1_config)**  |
| struct | **[Doxybook2::DefaultTemplate](struct_doxybook2_1_1_default_template)**  |
| class | **[Doxybook2::Doxygen](class_doxybook2_1_1_doxygen)**  |
| class | **[Doxybook2::Exception](class_doxybook2_1_1_exception)**  |
| class | **[Doxybook2::Generator](class_doxybook2_1_1_generator)**  |
| class | **[Doxybook2::JsonConverter](class_doxybook2_1_1_json_converter)**  |
| class | **[Doxybook2::Node](class_doxybook2_1_1_node)**  |
| class | **[Doxybook2::Renderer](class_doxybook2_1_1_renderer)**  |
| class | **[Doxybook2::TextMarkdownPrinter](class_doxybook2_1_1_text_markdown_printer)**  |
| class | **[Doxybook2::TextPlainPrinter](class_doxybook2_1_1_text_plain_printer)**  |
| class | **[Doxybook2::TextPrinter](class_doxybook2_1_1_text_printer)**  |
| class | **[Doxybook2::Xml](class_doxybook2_1_1_xml)**  |
| class | **[Doxybook2::XmlTextParser](class_doxybook2_1_1_xml_text_parser)**  |

## Types

|                | Name           |
| -------------- | -------------- |
| enum class| **[Kind](namespace_doxybook2#enum-kind)** { INDEX, DEFINE, CLASS, NAMESPACE, STRUCT, INTERFACE, FUNCTION, VARIABLE, TYPEDEF, USING, FRIEND, ENUM, ENUMVALUE, UNION, DIR, FILE, MODULE, PAGE, EXAMPLE, SIGNAL, SLOT, PROPERTY, EVENT, JAVAENUM, JAVAENUMCONSTANT} |
| enum class| **[Visibility](namespace_doxybook2#enum-visibility)** { PUBLIC, PROTECTED, PRIVATE, PACKAGE} |
| enum class| **[Virtual](namespace_doxybook2#enum-virtual)** { NON_VIRTUAL, VIRTUAL, PURE_VIRTUAL} |
| enum class| **[Type](namespace_doxybook2#enum-type)** { NONE, DEFINES, FUNCTIONS, NAMESPACES, CLASSES, ATTRIBUTES, TYPES, DIRS, FILES, MODULES, FRIENDS, PAGES, EXAMPLES, SIGNALS, SLOTS, EVENTS, PROPERTIES, JAVAENUMCONSTANTS} |
| enum class| **[FolderCategory](namespace_doxybook2#enum-foldercategory)** { CLASSES, NAMESPACES, MODULES, PAGES, FILES, EXAMPLES} |
| typedef std::shared_ptr< [Node](class_doxybook2_1_1_node) > | **[NodePtr](namespace_doxybook2#typedef-nodeptr)**  |
| typedef std::unordered_map< [std::string](triangle_8cpp#variable-string), [NodePtr](namespace_doxybook2#typedef-nodeptr) > | **[NodeCacheMap](namespace_doxybook2#typedef-nodecachemap)**  |

## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[loadConfig](namespace_doxybook2#function-loadconfig)**([Config](struct_doxybook2_1_1_config) & config, const [std::string](triangle_8cpp#variable-string) & path) |
| void | **[loadConfigData](namespace_doxybook2#function-loadconfigdata)**([Config](struct_doxybook2_1_1_config) & config, const [std::string](triangle_8cpp#variable-string) & src) |
| void | **[saveConfig](namespace_doxybook2#function-saveconfig)**([Config](struct_doxybook2_1_1_config) & config, const [std::string](triangle_8cpp#variable-string) & path) |
| void | **[saveDefaultTemplates](namespace_doxybook2#function-savedefaulttemplates)**(const [std::string](triangle_8cpp#variable-string) & path) |
| [Kind](namespace_doxybook2#enum-kind) | **[toEnumKind](namespace_doxybook2#function-toenumkind)**(const [std::string](triangle_8cpp#variable-string) & str) |
| [Type](namespace_doxybook2#enum-type) | **[toEnumType](namespace_doxybook2#function-toenumtype)**(const [std::string](triangle_8cpp#variable-string) & str) |
| [Visibility](namespace_doxybook2#enum-visibility) | **[toEnumVisibility](namespace_doxybook2#function-toenumvisibility)**(const [std::string](triangle_8cpp#variable-string) & str) |
| [Virtual](namespace_doxybook2#enum-virtual) | **[toEnumVirtual](namespace_doxybook2#function-toenumvirtual)**(const [std::string](triangle_8cpp#variable-string) & str) |
| [FolderCategory](namespace_doxybook2#enum-foldercategory) | **[toEnumFolderCategory](namespace_doxybook2#function-toenumfoldercategory)**(const [std::string](triangle_8cpp#variable-string) & str) |
| [std::string](triangle_8cpp#variable-string) | **[toStr](namespace_doxybook2#function-tostr)**([Kind](namespace_doxybook2#enum-kind) value) |
| [std::string](triangle_8cpp#variable-string) | **[toStr](namespace_doxybook2#function-tostr)**([Type](namespace_doxybook2#enum-type) value) |
| [std::string](triangle_8cpp#variable-string) | **[toStr](namespace_doxybook2#function-tostr)**([Visibility](namespace_doxybook2#enum-visibility) value) |
| [std::string](triangle_8cpp#variable-string) | **[toStr](namespace_doxybook2#function-tostr)**([Virtual](namespace_doxybook2#enum-virtual) value) |
| [std::string](triangle_8cpp#variable-string) | **[toStr](namespace_doxybook2#function-tostr)**([FolderCategory](namespace_doxybook2#enum-foldercategory) value) |
| [Type](namespace_doxybook2#enum-type) | **[kindToType](namespace_doxybook2#function-kindtotype)**([Kind](namespace_doxybook2#enum-kind) kind) |
| bool | **[isKindLanguage](namespace_doxybook2#function-iskindlanguage)**([Kind](namespace_doxybook2#enum-kind) kind) |
| bool | **[isKindStructured](namespace_doxybook2#function-iskindstructured)**([Kind](namespace_doxybook2#enum-kind) kind) |
| bool | **[isKindFile](namespace_doxybook2#function-iskindfile)**([Kind](namespace_doxybook2#enum-kind) kind) |
| [std::string](triangle_8cpp#variable-string) | **[typeFolderCategoryToFolderName](namespace_doxybook2#function-typefoldercategorytofoldername)**(const [Config](struct_doxybook2_1_1_config) & config, [FolderCategory](namespace_doxybook2#enum-foldercategory) type) |
| [std::string](triangle_8cpp#variable-string) | **[typeToFolderName](namespace_doxybook2#function-typetofoldername)**(const [Config](struct_doxybook2_1_1_config) & config, [Type](namespace_doxybook2#enum-type) type) |
| [std::string](triangle_8cpp#variable-string) | **[typeToIndexName](namespace_doxybook2#function-typetoindexname)**(const [Config](struct_doxybook2_1_1_config) & config, [FolderCategory](namespace_doxybook2#enum-foldercategory) type) |
| [std::string](triangle_8cpp#variable-string) | **[typeToIndexTemplate](namespace_doxybook2#function-typetoindextemplate)**(const [Config](struct_doxybook2_1_1_config) & config, [FolderCategory](namespace_doxybook2#enum-foldercategory) type) |
| [std::string](triangle_8cpp#variable-string) | **[typeToIndexTitle](namespace_doxybook2#function-typetoindextitle)**(const [Config](struct_doxybook2_1_1_config) & config, [FolderCategory](namespace_doxybook2#enum-foldercategory) type) |
| void | **[to_json](namespace_doxybook2#function-to-json)**(nlohmann::json & j, const [Visibility](namespace_doxybook2#enum-visibility) & p) |
| void | **[from_json](namespace_doxybook2#function-from-json)**(const nlohmann::json & j, [Visibility](namespace_doxybook2#enum-visibility) & p) |
| void | **[to_json](namespace_doxybook2#function-to-json)**(nlohmann::json & j, const [FolderCategory](namespace_doxybook2#enum-foldercategory) & p) |
| void | **[from_json](namespace_doxybook2#function-from-json)**(const nlohmann::json & j, [FolderCategory](namespace_doxybook2#enum-foldercategory) & p) |

## Attributes

|                | Name           |
| -------------- | -------------- |
| std::unordered_map< [std::string](triangle_8cpp#variable-string), [DefaultTemplate](struct_doxybook2_1_1_default_template) > | **[defaultTemplates](namespace_doxybook2#variable-defaulttemplates)**  |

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

Updated on 2026-07-28 at 15:18:37 +0000