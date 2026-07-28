---
title: Doxybook/Renderer.hpp

---

# Doxybook/Renderer.hpp



## Namespaces

| Name           |
| -------------- |
| **[inja](namespaceinja)**  |
| **[Doxybook2](namespace_doxybook2)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[Doxybook2::Renderer](class_doxybook2_1_1_renderer)**  |




## Source code

```cpp
#pragma once
#include "Config.hpp"
#include "JsonConverter.hpp"
#include "Doxygen.hpp"
#include <memory>
#include <nlohmann/json.hpp>
#include <optional>
#include <string>
#include <unordered_map>

namespace inja {
    struct Template;
    class Environment;
} // namespace inja

namespace Doxybook2 {
    class Renderer {
    public:
        explicit Renderer(const Config& config, const Doxygen& doxygen, const JsonConverter& jsonConverter, const std::optional<std::string>& templatesPath = std::nullopt);
        ~Renderer();

        void render(const std::string& name, const std::string& path, const nlohmann::json& data) const;
        std::string render(const std::string& name, const nlohmann::json& data) const;

    private:
        const Config& config;
        const Doxygen& doxygen;
        const JsonConverter& jsonConverter;

        std::unique_ptr<inja::Environment> env;
        std::unordered_map<std::string, std::unique_ptr<inja::Template>> templates;
    };
} // namespace Doxybook2
```


-------------------------------

Updated on 2026-07-28 at 15:12:11 +0000
