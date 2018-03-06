# Introduction

A type is a set of values, along with operations that can be performed on those values. In example, primitives
type are: bool, char, int, float, double...

# STATIC Typed languages

A language is statically typed if the type of a variable is known at compile time. For some languages this means that you as the programmer must specify what type each variable is (e.g.: Java, C, C++); other languages offer some form of type inference, the capability of the type system to deduce the type of a variable (e.g.: OCaml, Haskell, Scala, Kotlin)

# DINAMICALLY Typed languages

A language is dynamically typed if the type is associated with run-time values, and not named variables/fields/etc. This means that you as a programmer can write a little quicker because you do not have to specify types every time (unless using a statically-typed language with type inference). Example: Perl, Ruby, Python

# Conclusion

* Static checking: the bug is found automatically before the program even runs.
* Dynamic checking: the bug is found automatically when the code is executed.
* No checking: the language doesn't help you find the error at all. You have to watch for it yourself, or end up with wrong answers.

# References

* [Primitive types](http://en.cppreference.com/w/cpp/language/types)
* [Stackoverflow](https://stackoverflow.com/questions/1517582/what-is-the-difference-between-statically-typed-and-dynamically-typed-languages)
