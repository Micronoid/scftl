# scftl
Simple Country Flag To Letter

## Example:
```cpp
#include <iostream>
#include "scftl.hpp"

int main() {
    using namespace scftl;

    std::string str = "Hi! Here's a flag -> 🇪🇪\n"
                      "And another one -> 🇪🇸\n"
                      "Probably you are from Netherlands?\n"
                      "Oh and I am from -> DE!";

    // Replace flag with code: 🇪🇪 → "EE"
    size_t pos = str.find("🇪🇪");
    if (pos != std::string::npos)
        str.replace(pos, 8, FtoL("🇪🇪"));

    // Replace flag with country name: 🇪🇸 → "Spain"
    pos = str.find("🇪🇸");
    if (pos != std::string::npos)
        str.replace(pos, 8, FtoW("🇪🇸"));

    // Replace country name with flag: "Netherlands" → 🇳🇱
    pos = str.find("Netherlands");
    if (pos != std::string::npos)
        str.replace(pos, 11, WtoF("Netherlands"));

    // Replace code with flag: "DE" → 🇩🇪
    pos = str.find("DE");
    if (pos != std::string::npos)
        str.replace(pos, 2, LtoF("DE"));

    std::cout << str << std::endl;
    return 0;
}
```
## Result:
```
Hi! Here's a flag -> EE
And another one -> Spain
Probably you are from 🇳🇱?
Oh and I am from -> 🇩🇪!
```

> ⚠️ Flag emojis are **8 bytes** in UTF-8 (2 regional indicator symbols × 4 bytes each). Use `replace(pos, 8, ...)` — not `replace(pos, 2, ...)`.

## Replace all flags in a string at once:
```cpp
std::string str = "I visited 🇩🇪 and 🇳🇱 last summer, also 🇯🇵!";

replaceFlagsToCode(str);    // "I visited DE and NL last summer, also JP!"
replaceFlagsToName(str);    // "I visited Germany and Netherlands last summer, also Japan!"
replaceFlagsToName_l(str);  // "I visited germany and netherlands last summer, also japan!"
```

## Functions:
`isFlagIn` - check if str contains a flag emoji

`FtoL` - Flag to Letters 🇪🇪 → `"EE"`
`LtoF` - Letters to Flag `"EE"` → 🇪🇪

`FtoW` - Flag to Word 🇳🇱 → `"Netherlands"`
`FtoW_l` - Flag to Word lowercase 🇳🇱 → `"netherlands"`

`WtoF` - Word to Flag `"Netherlands"` → 🇳🇱
`WtoL` - Word to Letters `"Netherlands"` → `"NL"`

`LtoW` - Letters to Word `"NL"` → `"Netherlands"`
`LtoW_l` - Letters to Word lowercase `"NL"` → `"netherlands"`

`extractCode` - extract code from first flag in str
`extractCodes` - extract codes from all flags in str

`replaceCodeToWord` - replace all codes in str with words
`replaceCodeToFlag` - replace all codes in str with flags
`replaceFlagsToCode` - replace all flags in str with codes
`replaceFlagsToName` - replace all flags in str with country names
`replaceFlagsToName_l` - replace all flags in str with country names lowercase

`allCodes` - returns all codes: `["DE", "FR", ...]`
`allNames` - returns all country names: `["Germany", "France", ...]`
`allNames_l` - returns all country names lowercase: `["germany", "france", ...]`
`allFlags` - returns all flag emojis: `["🇩🇪", "🇫🇷", ...]`

`isCountryIn` - check if input is a known country — accepts flag, code, or name (any case)

## Requirements:
C++11 or later
