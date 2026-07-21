---
title: Doxybook2::Renderer

---

# Doxybook2::Renderer






`#include <Renderer.hpp>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Renderer](Classes/class_doxybook2_1_1_renderer.md#function-renderer)**(const [Config](Classes/struct_doxybook2_1_1_config.md) & config, const [Doxygen](Classes/class_doxybook2_1_1_doxygen.md) & doxygen, const [JsonConverter](Classes/class_doxybook2_1_1_json_converter.md) & jsonConverter, const std::optional< [std::string](Files/triangle_8cpp.md#variable-string) > & templatesPath =std::nullopt) |
| | **[~Renderer](Classes/class_doxybook2_1_1_renderer.md#function-~renderer)**() |
| void | **[render](Classes/class_doxybook2_1_1_renderer.md#function-render)**(const [std::string](Files/triangle_8cpp.md#variable-string) & name, const [std::string](Files/triangle_8cpp.md#variable-string) & path, const nlohmann::json & data) const |
| [std::string](Files/triangle_8cpp.md#variable-string) | **[render](Classes/class_doxybook2_1_1_renderer.md#function-render)**(const [std::string](Files/triangle_8cpp.md#variable-string) & name, const nlohmann::json & data) const |

## Public Functions Documentation

### function Renderer

```cpp
explicit Renderer(
    const Config & config,
    const Doxygen & doxygen,
    const JsonConverter & jsonConverter,
    const std::optional< std::string > & templatesPath =std::nullopt
)
```


### function ~Renderer

```cpp
~Renderer()
```


### function render

```cpp
void render(
    const std::string & name,
    const std::string & path,
    const nlohmann::json & data
) const
```


### function render

```cpp
std::string render(
    const std::string & name,
    const nlohmann::json & data
) const
```


-------------------------------

Updated on 2026-07-21 at 18:38:11 +0000