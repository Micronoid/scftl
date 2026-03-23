# scftl
**Simple Country Flag To Letter** — header-only C++11 library for converting between country flag emojis, ISO 3166-1 alpha-2 codes, and country names. 245 countries and territories included.

## Install
Just drop `scftl.hpp` into your project. No dependencies, no build step.

```cpp
#include "scftl.hpp"
using namespace scftl;
```

## Example

```cpp
#include <iostream>
#include "scftl.hpp"

int main() {
    using namespace scftl;

    std::string str = "Hi! Here's a flag -> 🇪🇪\n"
                      "And another one -> 🇪🇸\n"
                      "Probably you are from Netherlands?\n"
                      "Oh and I am from -> DE!";

    // 🇪🇪 → "EE"
    size_t pos = str.find("🇪🇪");
    if (pos != std::string::npos)
        str.replace(pos, 8, FtoL("🇪🇪"));

    // 🇪🇸 → "Spain"
    pos = str.find("🇪🇸");
    if (pos != std::string::npos)
        str.replace(pos, 8, FtoW("🇪🇸"));

    // "Netherlands" → 🇳🇱
    pos = str.find("Netherlands");
    if (pos != std::string::npos)
        str.replace(pos, 11, WtoF("Netherlands"));

    // "DE" → 🇩🇪
    pos = str.find("DE");
    if (pos != std::string::npos)
        str.replace(pos, 2, LtoF("DE"));

    std::cout << str << std::endl;
    return 0;
}
```

**Output:**
```
Hi! Here's a flag -> EE
And another one -> Spain
Probably you are from 🇳🇱?
Oh and I am from -> 🇩🇪!
```

> ⚠️ Flag emojis are **8 bytes** in UTF-8 (2 regional indicator symbols × 4 bytes each). Use `replace(pos, 8, ...)`, not `replace(pos, 2, ...)`.

## Functions

### Detection
| Function | Description |
|---|---|
| `isFlagIn(str)` | Returns `true` if the string contains a flag emoji |
| `isCountryIn(input)` | Returns `true` if the input is a known flag, code, or name (case-insensitive) |

### Conversion
| Function | Example |
|---|---|
| `FtoL(flag)` | 🇪🇪 → `"EE"` |
| `FtoW(flag)` | 🇳🇱 → `"Netherlands"` |
| `FtoW_l(flag)` | 🇳🇱 → `"netherlands"` |
| `LtoF(code)` | `"EE"` → 🇪🇪 |
| `LtoW(code)` | `"NL"` → `"Netherlands"` |
| `LtoW_l(code)` | `"NL"` → `"netherlands"` |
| `WtoF(name)` | `"Netherlands"` → 🇳🇱 |
| `WtoL(name)` | `"Netherlands"` → `"NL"` |

### Extraction
| Function | Description |
|---|---|
| `extractCode(str)` | Extracts the code from the first flag found in a string |
| `extractCodes(str)` | Extracts codes from all flags found in a string |

### Dataset
| Function | Description |
|---|---|
| `allCodes()` | Returns all known ISO codes: `["DE", "FR", ...]` |
| `allNames()` | Returns all country names: `["Germany", "France", ...]` |
| `allNames_l()` | Returns all country names lowercase: `["germany", "france", ...]` |

## Requirements
C++11 or later
