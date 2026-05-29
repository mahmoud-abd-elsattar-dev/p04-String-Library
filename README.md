# 🔤 String Library

A feature-rich C++ string utility class that extends standard string functionality with a wide range of static and instance methods for string manipulation.

---

## 📖 Overview

`clsString` is a reusable C++ class that wraps a string value and provides powerful utility methods for counting, transforming, searching, trimming, splitting, and more. Every method is available in both a **static form** (works on any string) and an **instance form** (works on the object's internal value).

---

## ✨ Features

- **Case Manipulation**: Upper/lower all letters, first letter of each word, or invert case
- **Word & Letter Counting**: Count words, capital letters, small letters, vowels, or a specific character
- **String Trimming**: Trim spaces from left, right, or both sides
- **Split & Join**: Split a string by a delimiter or join a vector/array of strings
- **Search & Replace**: Replace a specific word with case-sensitive or case-insensitive matching
- **Reverse Words**: Reverse the order of words in a string
- **Remove Punctuations**: Strip all punctuation characters from a string
- **Property Support**: Access the internal string value via a `Value` property (get/set)

---

## 🚀 How to Use

Include the header file in your project:

```cpp
#include "clsString.h"
```

### Instance Usage
```cpp
clsString S("hello world");

S.UpperAllString();
cout << S.Value; // "HELLO WORLD"

cout << S.CountWords(); // 2
cout << S.CountVowels(); // 3
```

### Static Usage
```cpp
cout << clsString::UpperAllString("hello"); // "HELLO"
cout << clsString::CountWords("one two three"); // 3

vector<string> words = clsString::Split("a,b,c", ",");
cout << clsString::JoinString(words, "-"); // "a-b-c"
```

---

## 🧠 Concepts Used

- **OOP** — Encapsulation of string data and behavior inside a class
- **Static Methods** — Utility functions callable without creating an instance
- **Properties** — Using `__declspec(property)` for clean get/set access
- **Vectors** — Used in `Split()`, `JoinString()`, and `ReverseWordsInString()`
- **Iterators** — Used in `ReverseWordsInString()` to traverse the vector in reverse
- **Character Functions** — `toupper()`, `tolower()`, `isupper()`, `islower()`, `ispunct()` from `<cctype>`
- **Enums** — `enWhatToCount` for flexible letter counting (All, Capital, Small)
- **Method Overloading** — Each method has both a static and an instance version
- **String Manipulation** — Substring, find, erase operations for parsing and transformation
- **Default Parameters** — Used in `CountSpecificLetter()` and `ReplaceWord()` for optional case matching

---

## 🔑 Key Methods

| Method | Description |
|---|---|
| `Length()` | Returns the length of the string |
| `CountWords()` | Counts the number of words in the string |
| `UpperAllString()` | Converts all characters to uppercase |
| `LowerAllString()` | Converts all characters to lowercase |
| `UpperFirstLetterOfEachWord()` | Capitalizes the first letter of each word |
| `LowerFirstLetterOfEachWord()` | Lowercases the first letter of each word |
| `InvertAllLettersCase()` | Inverts the case of every character |
| `CountLetters()` | Counts letters based on type (All, Capital, Small) |
| `CountCapitalLetters()` | Counts uppercase letters only |
| `CountSmallLetters()` | Counts lowercase letters only |
| `CountSpecificLetter()` | Counts occurrences of a specific character |
| `CountVowels()` | Counts vowel characters (a, e, i, o, u) |
| `IsVowel()` | Checks if a character is a vowel |
| `Split()` | Splits a string into a vector by a delimiter |
| `JoinString()` | Joins a vector or array of strings with a delimiter |
| `TrimLeft()` | Removes leading spaces |
| `TrimRight()` | Removes trailing spaces |
| `Trim()` | Removes both leading and trailing spaces |
| `ReverseWordsInString()` | Reverses the order of words in a string |
| `ReplaceWord()` | Replaces a word with optional case-insensitive matching |
| `RemovePunctuations()` | Removes all punctuation characters from the string |

---

## 📄 License

This project is open source and free to use for educational purposes.

---

## 👤 Author

👤 **Mahmoud Abd El-Sattar**  
📧 mahmoud.abdelsattar.dev@gmail.com  
💼 [linkedin.com/in/mahmoud-abd-el-sattar](https://www.linkedin.com/in/mahmoud-abd-el-sattar-1b227522a)
