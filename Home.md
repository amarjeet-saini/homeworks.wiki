```
Author: amarjeet-saini
Branch: homework2
Commit: 82110acbee68412e02996583d85aef31406da877
```
# Test results
| Homework Name | Task Name | Test Name | Result |
|---|---|---|:---:|
| Example homework | Example task | Ls output test | ✅ |
|  | Copy of the example (fill me) | Ls output test | ✅ |
| Homework 1 | Print hello world | Build binary | ✅ |
|  |  | Output is correct | ✅ |
| Homework 2 | Fortune teller | Build binary | ❌ |

# Encountered errors

<details><summary><b>Homework 2 | Fortune teller | Build binary</b></summary>


**`Status code`** 1

**`stderr`**
```css
fortune_teller.cpp: In function ‘int main()’:
fortune_teller.cpp:13:14: error: ‘unordered_map’ in namespace ‘std’ does not name a template type
   13 |   const std::unordered_map<string, string> nouns{pair{"spring", "STL guru"},
      |              ^~~~~~~~~~~~~
fortune_teller.cpp:4:1: note: ‘std::unordered_map’ is defined in header ‘<unordered_map>’; did you forget to ‘#include <unordered_map>’?
    3 | #include <array>
  +++ |+#include <unordered_map>
    4 | 
fortune_teller.cpp:31:69: error: ‘nouns’ was not declared in this scope
   31 |   cout << name << ", the " << adjectives[name.size() % 2] << " " << nouns.at(season) << " that " << end[name.size() % 3] << endl;
      |                                                                     ^~~~~

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
