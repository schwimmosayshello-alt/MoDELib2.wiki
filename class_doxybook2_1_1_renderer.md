---

![Diagram](images/class_doxybook2_1_1_renderer__coll__graph.jpg)
title: Doxybook2::Renderer

---

# Doxybook2::Renderer






`#include <Renderer.hpp>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Renderer](class_doxybook2_1_1_renderer#function-renderer)**(const [Config](struct_doxybook2_1_1_config) & config, const [Doxygen](class_doxybook2_1_1_doxygen) & doxygen, const [JsonConverter](class_doxybook2_1_1_json_converter) & jsonConverter, const std::optional< [std::string](triangle_8cpp#variable-string) > & templatesPath =std::nullopt) |
| | **[~Renderer](class_doxybook2_1_1_renderer#function-~renderer)**() |
| void | **[render](class_doxybook2_1_1_renderer#function-render)**(const [std::string](triangle_8cpp#variable-string) & name, const [std::string](triangle_8cpp#variable-string) & path, const nlohmann::json & data) const |
| [std::string](triangle_8cpp#variable-string) | **[render](class_doxybook2_1_1_renderer#function-render)**(const [std::string](triangle_8cpp#variable-string) & name, const nlohmann::json & data) const |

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

Updated on 2026-07-29 at 15:47:13 +0000
