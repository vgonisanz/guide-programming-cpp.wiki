# Size of a variable

A computer have memory < infinite. For this reason, you cannot use all the possible values existing in math. It is important to know
this in other to create programs that works like you expect.

# Concepts

* Signed/Unsigned: Define the type of a type representation. Implies use only values greater than zero or not.
* Overflow: overflow occurs when an arithmetic operation attempts to create a numeric value that is outside of the range that can be represented with a given number of bits either larger than the maximum or lower than the minimum representable value.
* Hexadecimal: Hexadecimal describes a base-16 number system. This is the base to work at low level with computers. Always with prefix ```0x```.

Remember that:

* 1 bit = 2^1 --> [0,1]
* 1 hexadecimal = 2^4 --> [0x0,0xF]. Note 0xF = 1111 in binary.
* 1 Byte = 2^8 --> [0x00, 0xFF]
* 1 Word = 2^16 --> [0x0000, 0xFFFF]
* 1 Double word = 2^32 --> [0x00000000, 0xFFFFFFFF]
* 2 Double words = 2^64 --> etc.

# Types

| type | size | range |
| :--- | :--- | :----- |
| bool | 1 byte | [0,1] |
| char | 1 byte | [-127, 127] |
| unsigned char | 1 byte | [0, 255] |
| wchar_t | 4 bytes | [-2147483648, 2147483647] |
| char16_t | 2 bytes | [-32768, 32767] |
| char32_t | 4 bytes | [-2147483648, 2147483647] |
| short | 2 bytes | [-32768, 32767] |
| int | 4 bytes | [-2147483648, 2147483647] |
| unsigned int | 4 bytes | [0 to 4294967295] |
| long | 8 bytes | [+/- 1.7e +/- 308] (~15 digits) |
| long long | 8 bytes | [+/- 1.7e +/- 308] (~15 digits) |
| float | 4 bytes | [+/- 3.4e +/- 38] (~7 digits) |
| double | 8 bytes | [+/- 1.7e +/- 308] (~15 digits) |
| long double | 16 bytes | [+/- 1.7e +/- 308] (~15 digits) |

# Special attributes

* ```packet```: Data structure alignment is the way data is arranged and accessed in computer memory. It consists of two separate but related issues: data alignment and data structure padding. Using this parameter in some compilers allows to fit memory using only the bits required for each value. Note: If an struct only have 1 bit, the size will be 1 byte (The minimum)

```
/* Working with gcc */
struct minimal
{
    int onlyone : 1;
}__attribute__ ((packed));
```

# References

* [Tutorialspoint](https://www.tutorialspoint.com/cplusplus/cpp_data_types.htm)
* [Learn CPP](http://www.learncpp.com/cpp-tutorial/23-variable-sizes-and-the-sizeof-operator/)
