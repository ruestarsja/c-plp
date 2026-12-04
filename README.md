# A Tutorial of the C Programming Language

The C programming language is among the oldest programming languages still popular today, having been created in 1972 by Dennis Ritchie, largely for use in programming the Unix kernel. [1] While it once saw more diverse uses, it is still widely popular in low-level software, including operating systems, hardware drivers, and embedded systems. [1]

This tutorial will take you through the basics of the C language. It assumes familiarity with basic programming concepts, including variables, functions, if/else statements, loops, and the idea of data types. It is not meant to teach C as a first programming language.

## Table of Contents

[0 Getting Started](#0-getting-started)

&nbsp;&nbsp; [0.1 Installing a Compiler](#01-installing-a-compiler)

&nbsp;&nbsp; [0.2 Installing an Editor](#02-installing-an-editor)

&nbsp;&nbsp; [0.3 Testing with Hello World](#03-testing-with-hello-world)

[1 Basics](#1-basics)

&nbsp;&nbsp; [1.1 Writing Comments](#11-writing-comments)

&nbsp;&nbsp; [1.2 Data Types and Typing](#12-data-types-and-typing)

&nbsp;&nbsp;&nbsp;&nbsp; [1.2.1 Naming Conventions](#121-naming-conventions)

&nbsp;&nbsp;&nbsp;&nbsp; [1.2.2 Integer Types](#122-integer-types)

&nbsp;&nbsp;&nbsp;&nbsp; [1.2.3 Character and String Types](#123-character-and-string-types)

&nbsp;&nbsp;&nbsp;&nbsp; [1.2.4 Floating Point Types](#124-floating-point-types)

&nbsp;&nbsp;&nbsp;&nbsp; [1.2.5 Boolean Type](#125-boolean-type)

&nbsp;&nbsp;&nbsp;&nbsp; [1.2.6 Arrays](#126-arrays)

&nbsp;&nbsp;&nbsp;&nbsp; [1.2.7 Pointers](#127-pointers)

&nbsp;&nbsp;&nbsp;&nbsp; [1.2.8 Custom Type Names](#128-custom-type-names)

[SOURCES](#sources)

## 0 Getting Started

**A note:** This section currently only provides instructions for Linux systems or for Windows systems via WSL. In the future I hope to expand this to include instructions for macOS as well as a native Windows setup; in the meantime, internet search is your friend. For macOS, as far as I can tell, you likely have a `gcc` command already installed (which is likely actually the Clang compiler, not GCC). For Windows, Visual Studio (not Visual Studio Code) should theoretically have a C toolkit, but I was not able to figure this out in the little time I put towards it.

### 0.1 Installing a Compiler

C is a *compiled* language. To run it, you will need to install an appropriate compiler. If you're on Linux, this should be incredibly easy. Your distro probably comes shipped with GCC (the GNU Compiler Collective); if it doesn't, it should be available in your package manager under the name `gcc` or similar. For Windows users, unless you want to figure out Visual Studio, I recommend installing the Windows Subsystem for Linux (WSL) and using/installing GCC through that. Here are the detailed steps:

1. Open PowerShell and run the command `wsl --install`. Follow any prompts. [2]

2. Start the subsystem by running `wsl`. 

3. Check whether GCC is installed by running `gcc --version`. If it prints out version information, you're all set! If it doesn't, run `sudo apt install gcc` to install it.

### 0.2 Installing an Editor

If C isn't your first programming language, you likely already have an editor or IDE that you like to use. Because we're using a command line compiler, it doesn't really matter what editor you use for writing your code -- use whatever you prefer. In case you're curious, I have a strong preference towards VSCodium (an open source fork of VSCode, minus all the Microsoft bloat).

### 0.3 Testing with Hello World

To test that your environment is set up correctly, we will try to run a simple Hello World program. Put the following code in a file titled "HelloWorld.c":

```c
#include <stdio.h>

int main(void)
{
    printf("hello, world\n");
}
```
*From [1]*

Ensure the file is saved, then in the terminal (in WSL if on Windows), navigate to the folder containing HelloWorld.c. Execute the command `gcc HelloWorld.c -o HelloWorld` -- we'll go over how it works later. If you check the folder, you should now see two files -- the original HelloWorld.c, plus one simply called "HelloWorld". Run the command `./HelloWorld` and you should see the string "hello, world" print to the terminal screen. Success!

## 1 Basics

### 1.1 Writing Comments

Before we start writing code, let's look at how to write comments. That way, we can put lots of comments in the code we write to help explain all of its parts.

C has both single- and multi-line comments with the following syntax [3]:

```c
// This is a single-line comment

/* This is
a multi-line
comment */
```

### 1.2 Data Types and Typing

Let's dive into basic data types so you can start making some variables! It's worth noting that there might be some types you're be used to having built-in that aren't offered by default in C -- most notably, C does not come with an implementation of a dictionary- or hashmap-style data structure. [13]

#### 1.2.1 Naming Conventions

There's not a ton of consensus on naming conventions in C, but it seems like `snake_case` is a common choice for local variables. [4] This is what I'll be using throughout the tutorial for local variables and functions, along with `PascalCase` for certain other language structures such as enums, structs, and custom type names.

#### 1.2.2 Integer Types

There are a lot of integer variants. The most basic one uses the `int` keyword [5]:

```c
int my_integer = -123456;
```

The exact range of values an `int` can contain varies depending on several factors [6], but will probably be sufficient for many cases. The size can be modified with the `short`, `long`, or `long long` prefixes [6]:

```c
short int my_small_integer = -123;
long int my_big_integer = -1234567890;
long long int my_huge_integer = -123456789012345;
```

The `unsigned` prefix can be used to store only nonnegative numbers. It results in the maximum being approximately double the signed equivalent, due to having an extra bit for storing the value (otherwise used to indicate the sign) [6]:

```c
unsigned int my_unsigned_integer = 123456;
unsigned short int my_unsigned_small_integer = 123;
unsigned long int my_unsigned_big_integer = 1234567890;
unsigned long long int my_unsigned_huge_integer = 123456789012345;
```

For any `int` type with a prefix, the `int` keyword may be omitted:

```c
short my_small_integer = -123
long my_big_integer = -1234567890;
long long my_huge_integer = -123456789012345;
unsigned my_unsigned_integer = 123456;
unsigned short my_unsigned_small_integer = 123;
unsigned long my_unsigned_big_integer = 1234567890;
unsigned long long my_unsigned_huge_integer = 123456789012345;
```

#### 1.2.3 Character and String Types

C doesn't have an explicit string type; instead, strings are stored as character arrays. Note that single quotes (`''`) are used for character literals, while double quotes (`""`) are used for string literals. [7,8]

```c
char my_character = '!';
char my_string[] = "This is my string!";
```

Arrays are covered more in [1.2.6](#126-arrays).

#### 1.2.4 Floating-Point Types

There are a couple of different float types, but the only difference is how precise they can be. `float` is the basic one, while `double` has double the precision (and is often used as the default for systems with plenty of memory space). [5] `long double` is inconsistently either the same as `double` or more precise, depending on the system. [6]

```c
float my_float = 3.141592;
double my_double = 3.141592653589793e-28;
long double my_long_double = 3.1415926535897932384626e54;
```

#### 1.2.5 Boolean Type

Every bool value in C is really just a 0 or 1 under the hood, implemented using macros. In order for them to work, you need to include the stdbool.h library [9]:

```c
#include <stdbool.h>

bool my_bool = true;
```

#### 1.2.6 Arrays

You can make an array of any data type. This is denoted using square brackets, `[]`, after the *name* of the variable. The size of the array must be specified in its declaration, either explicity or implicitly. [10] If the size is explicitly defined, and an initial value is provided which is less than the specified size, the remaining "missing" values will be initialized to 0. [11]

```c
// implicit sizing via instantiation
int my_array[] = {1, 2, 3, 4, 5};
// explicit sizing without instantiation
int my_array_2[5];
// explicit sizing with instantiation (the "missing" values are set to 0)
int my_array_3[10] = {1, 2, 3, 4, 5};

// this doesn't work because it doesn't know the size
int my_array_4[]; // ERROR!
```

Character arrays can also be initialized with `"string literals"` as shown in [1.2.3](#123-character-and-string-types), where the inferred size is one more than the number of characters in the string literal. (The extra index is used to store a null terminator character, often denoted as `'\0'`, which indicates the end of the string.) [8]

```c
// size inferred as the length of the string + 1
char my_string[] = "This is my string!";
// size explicitly set
char my_string_2[50] = "This string can't be more than 49 chars!";
```

#### 1.2.7 Pointers

You can make a pointer to any data type. This is denoted using the data type's keyword followed by an asterisk, `*`. The pointer stores the memory address of the data. Any variable's memory address may be accessed using the `&` prefix operator. [12]

```c
int* my_pointer = &my_integer;
float* my_pointer_2 = &my_float;
bool* my_pointer_3 = &my_bool;
```

#### 1.2.8 Custom Type Names

Types can be given aliases using the `typedef` keyword. This can be particularly useful for complicated types that might otherwise be confusing. One thing to note is that, with arrays, the square brackets still come after the name -- in this case, the new alias name. [14]

```c
// can be thought of as:
// ByteArray = char[]
typedef char ByteArray[];
// ByteArrayPointer = char*
typedef char* ByteArrayPointer;

// char byte_array[] = ...
ByteArray byte_array = {0x1f, 0x22, 0x31, 0x44, 0xe3, 0xff};
// char* current = ...
ByteArrayPointer current = &(byte_array[2]);
```

## SOURCES

[1] https://en.wikipedia.org/wiki/C_(programming_language)

[2] https://learn.microsoft.com/en-us/windows/wsl/install

[3] https://www.w3schools.com/c/c_comments.php

[4] https://www.w3schools.com/c/c_variables_names.php

[5] https://www.w3schools.com/c/c_data_types_numbers.php

[6] https://www.w3schools.com/c/c_data_types_extended.php

[7] https://www.w3schools.com/c/c_data_types_characters.php

[8] https://www.w3schools.com/c/c_strings.php

[9] https://www.w3schools.com/c/c_booleans.php

[10] https://www.w3schools.com/c/c_arrays.php

[11] https://stackoverflow.com/a/10828333

[12] https://www.w3schools.com/c/c_pointers.php

[13] https://stackoverflow.com/questions/6118539/why-are-there-no-hashtables-in-the-c-standard-library

[14] https://www.geeksforgeeks.org/c/typedef-in-c/
