# Code rules

Most companies and large projects have coding style standards (for example, Google Java Style). These can get pretty detailed, even to the point of specifying whitespace (how deep to indent) and where curly braces and parentheses should go. These kinds of questions often lead to holy wars since they end up being a matter of taste and style.

If you work with a team, even if you work alone. Use a code style pretty well documented.

# Existing code styles

For cpp you can find a lot of one, code styles for companies or projects.

## My code rules for CPP

Based on other explained above.

1. General
    + Use English for code names and documentation.
    + Follow this guide if possible.
1. Good Style, a project must be:
    + Organized, use modules and separate in files.
    + Easy to read and understand.
    + Maintainable.
    + Efficient, use functions and structures, avoid copy & paste, reduce defines.
    + Avoid use of typedefs if is not necessary. ```struct node *x;``` is better and easier to understand than ```node_t x;```.
1. Encapsulation related elements
    + Use program files, header files, data sections and function sections.
    + Declare static variables into sources for encapsulate into single compilation unit.
    + Global that must be shared with other modules (try to avoid them) will be declared as *extern* in header files and declared inside its source file.
    + Global inside a module will be declared as *static* only inside source file to encapsulate into single compilation unit.
    + Private functions will be declared inside source files as *static* and must have a prototype in the beginning of the same source file.
1. Files and scope:
    + All header shall have: ```#pragma once``` to prevent multiple inclusion. ```#ifndef VALUE_H``` is not allowed.
    + Define ```inline``` functions only if have 10 lines or fewer.
    + Place code in namespaces, with few exceptions. This prevent name conflicts.
    + Prefer placing non-member functions in a namespace.
    + Prefer placing function's variables in the narrowest scope possible.
    + Initialize variables when declaring if is possible.
1. Classes
    + Avoid virtual constructor.
    + Do not define implicit conversions.
    + A class's public API should make explicit whether the class is copyable, move-only, or neither copyable nor movable.
    + Virtual destructor is mandatory with inheritance.
    + Use a struct only for passive objects that carry data; everything else is a class.
1. Functions
    + asd
1. Naming:
    + Use meaningful names (Good name [rules](/basics/rules))
    + Global variable and type names: prefix 'g_' + lowercase + '\_' between words. ```Example: int g_total;```
    + Local variable name: lowercase + '\_' between words. ```Example: int resource_total;```
    + Function names: lower case + '\_' between words. Static if in source only. ```Example: int parameters_checker(void);```
    + Write explicit void inside parameter list if there are not parameters. ```Example: int do_stuff(void);```
    + File names: lowercase + '\_' between words. ```Example: main.cpp;```
    + Define, enumerators, and constants: uppercase. ```Example: #define BAR_0_ADDRESS 0x000020```
1. Comments, logs and tracing
    + Use preferably ```/* HERE YOUR COMMENT */``` and only if needed ```//```.
    + Comments style must follow [doxygen syntax](http://www.stack.nl/~dimitri/doxygen/manual/docblocks.html) to generate proper documentation automatically.
1. Formatting
    + Use white spaces to clarify code with tabs only.
    + Use blank lines as paragraphs.
    + Use spacing between variables, parenthesis, and comments.
    + Use 4-spaces indentation.
    + All brackets in a new line. **MANDATORY**
    + Use if, while... without brackets if required.
    + No body whiles and others must explicitly add a comment and a *;* in a separate line. Example:
    ```
    while(read(UART0_FR) & FR_BUSY)
    {
        ; /* do nothing */
    }
        ```

## Code Standards and Code styles for C and CPP

Standard can define as a set of technical definitions and guidelines – or simply a “how to” instructions for designers and manufacturers. It gives all the necessary requirements for the product, service, and operation. In this case, for develop source code. But, why Code standard is required?

* Provides a set of rules that specify the minimum acceptable level of safety & Quality for develop source code.
* Provide a way to ease the development and maintenance of the code.

* [GNU Coding Standards](https://www.gnu.org/prep/standards/standards.html)
* [Google code style](http://google.github.io/styleguide/cppguide.html)
* [JPL C code style](https://redmine.orb/redmine/attachments/download/4238/JPL_Coding_Standard_C.pdf)
* [NASA C code style](https://redmine.orb/redmine/attachments/download/4239/nasa-c-style.pdf)
* [Another example for CPP coding from Todd's Home Page](https://users.ece.cmu.edu/~eno/coding/CppCodingStandard.html). This is a complete coding standard for c++. I'm not 100% agree with this one but is pretty interesting the way the author did it.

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
