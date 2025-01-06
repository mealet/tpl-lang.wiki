[Rust]: https://www.rust-lang.org/
[LLVM]: https://llvm.org/
[inkwell]: https://github.com/TheDan64/inkwell
[colored]: https://crates.io/crates/colored

# Info
**Toy Programming Language** - is a simple compiling language, based on LLVM. </br>
Project created to learn and show other people how to create compilers in Rust 🦀

Code separated to 4 modules:
1. `tpl-lexer` - lexical analyzer, which turns code into _tokens_.
2. `tpl-parser` - tool for parsing tokens and creating _AST_.
3. `tpl-ir` - codegen module with simple task: translate _AST_ to _LLVM Module_.
4. `tplc` - main part of all project, which contains such things like: cli tool, config parser, llvm module compiler, object linker and etc.

**Project Tools:**
- Main Programming Language: **[Rust]**
- Backend: **[LLVM]**
- Backend Wrapper: **[inkwell]**
- Terminal Styles: **[colored]**
- Object File Linkers: **[gcc](https://gcc.gnu.org/), [clang](https://clang.llvm.org/)**

# Datatypes
| Type | Size (bits) | Description | C analogue | Range |
|:-----|:------------|:------------|:----------|:-------|
| int8 | 8 | 8 bits signed integer type | char | **0** to **255** |
| int16 | 16 | 16 bits signed integer type | short | **-32 768** to **32 767** |
| int32 | 32 | 32 bits signed integer type | int | **-2 147 483 648** to **2 147 483 647** |
| int64 | 64 | 64 bits signed integer type | long | **-9 223 372 036 854 775 808** to **9 223 372 036 854 775 807** |
| bool | 1 | Boolean type (true - 1, false - 0) | bool | **0** to **1** |
| str | 8 | String type | char* | - |
| void | 1 | Void type (for functions) | void | - |
| array | - | Array of any type | int var[], char var[], bool var[]... | - |
| fn | - | Function/Closures type | - | - |
| auto | - | Automatically defines the type | - | - |
| pointer | - | Points to special memory address | - | - |

### Example
```c
int8 a = 5;
int16 b = 123;
int32 c = 101;
int64 d = 10123;
str name = "Jason";
bool is_true = true;
void variable;

int8[3] a = [1, 2, 3];
int16[3] b = [15, 26, 444];
auto c = ["hello", "world!"];
bool booleans = [true, false, true];

fn<int32> lambda;

int32* ptr = &a;
*ptr = 15

int32* another_ptr;
*another_ptr = 100;
```

# Binary Operations

| Sign | Name | Limitations |
|:-----|:-----|:------------|
| + | Add | Integer Size Limits |
| - | Minus | Integer Size Limits |
| * | Multiply | Integer Size Limits |
| / | Divide | Integer Size Limits, Cannot Divide By Zero |

**Supported Types For Binary Operations:** `int8/int16/int32/int64`

### Example
```c
int32 a = 10;
int32 b = 2;

print(a + b); // 12
print(a - b); // 8
print(a * b); // 20
print(a / b); // 5
```
```c
// or binary assignment
int32 a = 10;

a += 1;
a -= 1;
a *= 2;
a /= 5;
```

# Boolean Operations

| Sign | Name |
|:-----|:-----|
| > | Bigger |
| < | Less |
| == | Equals |
| != | Not Equals |
| && | And |
| \|\| | Or |

**Supported Types For Boolean Operations:** `int8/int16/int32/int64`, `bool`, `str`

### Example
```c
5 < 10
100 < 200
50 == 50
1 != 2
1 == 1 && 5 < 10
15 > 20 || 2 == 2

// or test strings

"abc" == "abc"
"abc" != "some"
"a" < "lalala"
```

# Constructions
> **If/Else**
> - Syntax: **if** _CONDITION_ **{** _code_ **}** **else** **{** _code_ **};**
> - Description: Compiles the condition and runs the code that matches result
> - Example:
> ```c
> if 5 < 10 {
>   print("smaller");
> } else {
>   print("what? ._.");
> };
> ```

> **While**
> - Syntax: **while** _CONDITION_ **{** _code_ **};**
> - Description: Compiles the condition and starts the loop while condition is true
> - Example:
> ```c
> int32 counter = 0;
> while counter < 10 {
>   print(counter);
>   counter += 1;
> };
> ```

> **For**
> - Syntax: **for (**_INITIALIZER_**;** _CONDITION_**;** _ITERATOR_**) {** _code_ **}**
> - Description: Initializes code from _initializer` and executing code with _iterator_ untill _condition_ is true
> - Example:
> ```c
> for (int8 i; i < 5; i++) {
>   print(i);
> }
> ```

# Built-in Functions
| Function | Type | Arguments | Description | Used C Functions |
|:---------|:-----|:----------|:------------|:-----------------|
| print | int32 | _integers/strings/booleans/arrays/void_ | Prints provided arguments to stdout | printf |
| input | int32 | _string_ (OPTIONAL) | Prints provided string (if not provided leaves empty) and takes input from user | scanf |
| concat | str | _string_, _string_ | Returns two connected strings | strcat |
| type | str | _any_ | Returns type of provided argument | |
| len | int16 | _array_ | Returns length of an array | |
| to_str | str | _any_ | Returns stringified value of argument | sprintf |
| to_int8 | int8 | _any integer_ | Converts any integer to int8 by truncating | |
| to_int16 | int16 | _any integer/string_ | Converts any integer to int16 by truncating or extending bits | |
| to_int32 | int32 | _any intege/string_ | Converts any integer to int32 by truncating or extending bits | |
| to_int64 | int64 | _any integer/string_ | Converts any integer to int64 by truncating or extending bits | |

# Defining Functions
## Default Functions
Syntax: **define** **_type_** _NAME_ **(** _arguments_ **)** **{** _code_ **}** <br/>
Example:
```c
define int32 foo(int32 a, int32 b) {
  return a + b;
};

int32 value = 10;

print(foo(value, 10)); // 20
// or
print(value.foo(10)); // 20
```

## Lambda Functions
Syntax: **_type_** **(** _arguments_ **)** **{** _code_ **}** <br/>
Example:
```c
fn<int32> lambda = int32 (int32 a, int32 b) {
  return a + b;
};

// or

auto lambda = int32 (int32 a, int32 b) {
  return a + b;
};

print(lambda(1, 2));
// and
print(1.lambda(2));
```

# Pointers
Syntax: **_type_\*** _VARNAME_ = **&**_VARIABLE_;

### Example:
```c
int32 a = 15;
int32* b = &a;

*b = 100;
print(a); // 100
print(*b); // 100

// or you can just

int32* c;
*c = 100;
```

# Arrays
Syntax: **type[**LENGTH**]** _varname_ = **[**value1, value2, ...**]**
Similar syntax: **auto** _varname_ = **[**value1, value2, ...**]**

### Example:
```c
int32[3] a = [1, 2, 3];
// similar as
auto a = [1, 2, 3];

print(a); // [1, 2, 3]
print(a[0]); // 1

a[0] = 15;

print(a); // [15, 2, 3]
print(a[0]); // 15
```

# Imports
Syntax: **import** **"**path**"** <br/>
Note: Compiler will parse code of module and compile it right in place where import was did

### Example:
```c
// some.tpl
define int32 foo(int32 a) {
  return a * 2;
};

// main.tpl
import "some.tpl";

print(foo(5)); // 10
```