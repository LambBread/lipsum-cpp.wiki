Welcome to the lipsum-cpp wiki!

## Functions

```cpp
std::string lipsum::GenerateWord();
```

Generates a random word.

```cpp
std::string lipsum::GenerateSentence(int minWord = 4, int maxWord = 12);
```

Generates a random sentence with between `minWord` and `maxWord` words.

```cpp
std::string lipsum::GenerateParagraph(int minSent = 5, int maxSent = 8, int minWord = 4, int maxWord = 12);
```

Generates a random paragraph with between `minSent` and `maxSent` sentences, each with between `minWord` and `maxWord` words.

```cpp
std::string lipsum::GenerateParagraphList(int paraCount = 5, int minSent = 5, int maxSent = 8, int minWord = 4, int maxWord = 12);
```

Generates a random section of text with `paraCount` paragraphs, each with between `minSent` and `maxSent` sentences, which have between `minWord` and `maxWord` words.

### C Wrapper Equivalents
```cpp
const char* lpsm_GenerateWord();
const char* lpsm_GenerateSentence(int minWord, int maxWord);
const char* lpsm_GenerateParagraph(int minSent, int maxSent, int minWord, int maxWord);
const char* lpsm_GenerateParagraphList(int paraCount, int minSent, int maxSent, int minWord, int maxWord);
```

