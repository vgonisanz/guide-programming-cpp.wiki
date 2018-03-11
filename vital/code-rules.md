# Code rules

Most companies and large projects have coding style standards (for example, Google Java Style). These can get pretty detailed, even to the point of specifying whitespace (how deep to indent) and where curly braces and parentheses should go. These kinds of questions often lead to holy wars since they end up being a matter of taste and style.

If you work with a team, even if you work alone. Use a code style pretty well documented.

# Existing code styles

For cpp you can find a lot of one, code styles for companies or projects.

## Code Standards and Code styles for C and CPP

Standard can define as a set of technical definitions and guidelines – or simply a “how to” instructions for designers and manufacturers. It gives all the necessary requirements for the product, service, and operation. In this case, for develop source code. But, why Code standard is required?

* Provides a set of rules that specify the minimum acceptable level of safety & Quality for develop source code.
* Provide a way to ease the development and maintenance of the code.

I always try to learn how pro people organize its projects. Some of the following code styles are contradictory, but it is interesting to know how they work. You can find a summary valid for me in the next section. Coding style and formatting are pretty arbitrary, but a project is much easier to follow if everyone uses the same style. Individuals may not agree with every aspect of the formatting rules, and some of the rules may take some getting used to, but it is important that all project contributors follow the style rules so that they can all read and understand everyone's code easily.

You can find some interesing code styles here:

* [GNU Coding Standards](https://www.gnu.org/prep/standards/standards.html)
* [Google code style](http://google.github.io/styleguide/cppguide.html)
* [JPL C code style](https://redmine.orb/redmine/attachments/download/4238/JPL_Coding_Standard_C.pdf)
* [NASA C code style](https://redmine.orb/redmine/attachments/download/4239/nasa-c-style.pdf)
* [Another example for CPP coding from Todd's Home Page](https://users.ece.cmu.edu/~eno/coding/CppCodingStandard.html). This is a complete coding standard for c++. I'm not 100% agree with this one but is pretty interesting the way the author did it.

## My code rules for CPP

Based on other explained in code style section like Google code style, etc...

1. General
    + Use English for code names and documentation.
    + Follow this guide if possible.
    + Organized, use modules and separate in files.
    + Easy to read and understand.
    + Maintainable.
    + Efficient, use functions and structures, avoid copy & paste, reduce defines.
    + The structure for source file shall be: header includes, data sections and function sections.
    + Create proper compilable projects using CMake.
    + Each module shall contain ```src``` folder and ```include``` folder and a CMakeLists.txt.
    + All non-trivial function and class shall be clearly documented.
    + User shall be able to use your code following the principle of least effort.
1. Header files:
    + All header shall have: ```#pragma once``` to prevent multiple inclusion. ```#ifndef VALUE_H``` is not allowed.
    + Initialize variables when declaring if is possible.
1. Scoping:
    + Prefer placing non-member functions in a namespace.
    + Place code in namespaces, with few exceptions. This prevent name conflicts.
    + Prefer placing function's variables in the narrowest scope possible.
1. Classes
    + Do not define implicit conversions.
    + Avoid virtual constructor.
    + Virtual destructor is mandatory with inheritance.
    + A class's public API should make explicit whether the class is copyable, move-only, or neither copyable nor movable.
    + Use a struct only for passive objects that carry data; everything else is a class.
    + Composition is often more appropriate than inheritance. When using inheritance, make it public.
1. Functions
    + Prefer small and focused functions.
    + Define ```inline``` functions only if have 10 lines or fewer.
    + All parameters passed by reference mush be labelled ```const```.
    + Use overloaded functions only if a reader looking at a call site can get a good ide of what is happening.
    + Use default arguments only on non-virtual functions when the default is guaranteed to always have the same value.
    + Use trailing return type syntax with types declared only if is more readable for been complex type.
1. Features
    + Use smart pointers.
    + Use friend classes of function if needed.
    + Use exceptions only if needed using try for the minimum lines possible. Prefer use them by reference.
    + Use error code instead exceptions.
    + Avoid use Run-time type information (RTTI) if it is possible.
    + Use C++-style casts like ```static_cast<float>(double_value)```, or brace initialization for conversion of arithmetic types like ```int64 y = int64{1} << 42```. Do not use cast formats like ```int y = (int)x``` or ```int y = int(x)``` (but the latter is okay when invoking a constructor of a class type).
    + Use prefix form ```++i``` of the increment and decrement operators with iterators and other template objects. No needed for scalars.
    + Use ```const``` whenever it makes sense. With C++11, ```const```expr is a better choice for some uses of ```const```.
    + Use ```typedefs``` that specify exact-width integer types defined on ```<stdint.h>``` like ```uint32_t``` if possible.
    + Avoid defining macros, especially in headers; prefer inline functions, enums, and ```const``` variables. Name macros with a project-specific prefix. Do not use macros to define pieces of a C++ API.
    + Use 0 for integers, 0.0 for reals, ```nullptr``` for pointers, and '\0' for chars.
    + Prefer ```sizeof(varname)``` to ```sizeof(type)```.
    + Use auto to avoid type names that are noisy, obvious, or unimportant - cases where the type doesn't aid in clarity for the reader. Continue to use manifest type declarations when it helps readability.
    + You may use braced initializer lists.
    + Use lambda expressions where appropriate. Prefer explicit captures when the lambda will escape the current scope.
    + Avoid complicated template programming.
1. Naming:
    + Avoid abbreviation unless is a widespread convention
    + Filenames all lower-case and can include underscores ```_```.
    + Namespaces are all lower-case.
    + Type names, Class names, Enumerators shall be upper camel-case: start with capital letter and have a capital letter for each new word.
    + Function names shall be lower camel-case: start with lower-case letter and have a capital letter for each new word.
    + ```const``` and macros shall have all capitals.
    + Variables shall be lower camel-case: start with lower-case letter and have a capital letter for each new word.
    + Use meaningful names (Good name [rules](/basics/rules))
    + Global variable and type names: prefix 'g_' + lower-case + '\_' between words. ```Example: int g_total;```
    + Local variable name: lower-case + '\_' between words. ```Example: int resource_total;```
    + Function names: lower case + '\_' between words. Static if in source only. ```Example: int parameters_checker(void);```
    + Write explicit void inside parameter list if there are not parameters. ```Example: int do_stuff(void);```
    + File names: lower-case + '\_' between words. ```Example: main.cpp;```
    + Define, enumerators, and constants: upper-case. ```Example: #define BAR_0_ADDRESS 0x000020```
1. Comments, logs and tracing
    + Use different streams to print log according the kind of info via ```std::cin```, ```std::cout```, ```std::cerr```, and ```std::clog```. Avoid using ```printf```.
    + Use preferably ```/* HERE YOUR COMMENT */``` and only if needed ```//``` as long as you are consistent.
    + When writing your comments, write for your audience: the next contributor who will need to understand your code. Be generous, the next one may be you!
    + Use 4 space indent after code in the same line.
    + Avoid obvious comments.
    + Pay attention to punctuation, spelling, and grammar; it is easier to read well-written comments than badly written ones.
    + Self-describing code doesn't need a comment.
    + Comments style shall follow [doxygen syntax](http://www.stack.nl/~dimitri/doxygen/manual/docblocks.html) to generate proper documentation automatically.
1. Formatting
    + Use ASCII or UTF-8 format if require.
    + Break long lines and strings.
    + Place braces and space.
    + Use white spaces to clarify code with tabs only.
    + Use blank lines as paragraphs.
    + Use spacing between variables, parenthesis, and comments.
    + Use 4-spaces indentation. You should set your editor to emit spaces when you hit the tab key.
    + All brackets in a new line. **MANDATORY**
    + Use if, while... without brackets if only one line of code inside.
    + Prefer no spaces inside parentheses and space outside.
    + No spaces around period or arrow. Pointer operators do not have trailing spaces.
    + The contents of namespaces are not indented. Comment with namespace name at the end of each one.
    * Assignment and binary operators have spaces around them. Parenthesis only space against operator, not variables.
    + No body whiles and others must explicitly add a comment and a *;* in a separate line. Example:
    ```
    while(read(UART0_FR) & FR_BUSY)
    {
        ; /* do nothing */
    }
        ```
1. Other
    + Avoid use of ```typedefs``` if is not necessary. ```struct node *x;``` is better and easier to understand than ```node_t x;```.

## Code specification standard / Standardization

Don't confuse code standard and code specification. Code specification provide specific/additional requirements for compile and link cpp source code.

| Year | 	C++ Standard 	| Informal name |
|:--|:----|:--|
| 1998 | 	ISO/IEC 14882:1998[20] | 	C++98 |
| 2003 | 	ISO/IEC 14882:2003[21] | 	C++03 |
| 2011 | 	ISO/IEC 14882:2011[22] | C++11, C++0x |
| 2014 | 	ISO/IEC 14882:2014[23] | 	C++14, C++1y |
| 2017 | 	ISO/IEC 14882:2017[8]  | C++17, C++1z |
| 2020 | 	to be determined 	| C++20 |

The standard is not intended to teach how to use C++. Usually, the compiles do this work for you, but you need to know what you can do and what you cannot do. You can get more info [here](https://isocpp.org/std/the-standard).

## Rules

* *CERT*: SEI CERT C Coding Standard. [Info](https://www.securecoding.cert.org/confluence/display/c/SEI+CERT+C+Coding+Standard), CWE is a formal list or dictionary of common software weaknesses that can occur in software's architecture, design, code or implementation that can lead to exploitable security vulnerabilities.
* *CVE*: Common Vulnerabilities and Exposures. [Info](https://cve.mitre.org/about/faqs.html#g1)
* *CWE*: Common weakness enumeration. [Info](https://cwe.mitre.org/data/)
* *MISRA*: The Motor Industry Software Reliability Association. [Info](http://www.misra-c.com/Activities/MISRAC/tabid/160/Default.aspx)

## Standards

* *OMG*: Object Management Group. [Info](https://en.wikipedia.org/wiki/Object_Management_Group). Design standards.

# Bibliography

* [Code standard vs code specification](https://hardhatengineer.com/what-is-the-difference-between-code-standard-and-specification/)
