# Rules to develop good software

To create good software, is needed:

* Safe from bugs: Correctness (correct behaviour right now) and defensiveness (correct behaviour in the future).
* Easy to understand: Has to communicate to future programmers who need to understand it and make changes in it (fixing bugs or adding new features). That future programmer might be you, months or years from now. You'll be surprised how much you forget if you don't write it down, and how much it helps your own future self to have a good design.
* Ready for change: Software always changes. Some designs make it easy to make changes; others require throwing away and rewriting a lot of code.

# Style standards

When you work with source code, it is important to remember general tips to make better code:

* Don't Repeat Yourself (DRY): Duplicated code is a risk to safety. Use always function to isolate coherent actions thought code. Avoid copy paste groups of lines, etc.
* Comments where needed: Use comments only where something explicit is needed to be clarified.
* Fail fast: A fail-fast system is one which immediately reports at its interface any condition that is likely to indicate a failure. Fail-fast systems are usually designed to stop normal operation rather than attempt to continue a possibly flawed process.
* Avoid magic numbers: It is an unique value with unexplained meaning or multiple occurrences which could (preferably) be replaced with named constants. Better declare const with a proper name. A number shall be avoid without declaration with name.
* One purpose for each variable: Don't recycle variables for different "concepts". Group variables in a struct if is needed.
* Use good names: This is the more complicated thing when you make code.
* No global variables: Avoid using them. Better use local, in the right line. Don't declare inside a loop if can be done out for performance reasons.
* Return results, don't print them: Avoid unneeded prints, returning essential info. Let the user manage execution easily and print if he wants and when he wants. Some vital prints are always desirable.
* Use whitespace for readability: Make the work easier and be homogeneous my friend.

## Don't Repeat Yourself

* **TODO**: Example with code, copy 15 lines manually, copy 3 fors, use functions.

## Comments where needed

* **TODO**: Code example, or here???
```
/**
 * \brief   Add function
 *          This function take 2 values to return the sum as result.
 *
 * \param a the first add argument.
 * \param b the second add argument.
 */
int add(int a, int b)
{

}
```

```
int n = 10;     /* Initialize counter <-- BAD COMMENT */
while (n > 0)   /* Check only positive numbers <-- BAD COMMENT */
{
    std::cout << "N is: " << n << std::endl;
    n--;        /* Decrement until zero <-- BAD COMMENT */
}
```

## Complete example

You can find a complete example in vital/coding folder. Take a look to bad_code, and how improve it in cpp11 in good_code.

* BAD CODE  in vitals/coding/bad_code.cpp
* GOOD CODE in vitals/coding/good_code.cpp

```
int dayOfYear()
{

}
int main()
{
    std::cout << "The good result is: " << dayOfYear(1, 1, 1985) << std::endl;
    std::cout << "The bad result is: " << dayOfYear(0, 53, 3) << std::endl;
    return 0;
}
```

# Good names in code

The reasons for choose good names are:

* A good name instantly tell what is going on in your code, without comments.
* Naming can be improved quickly.

## How choose a good name

* Don’t do anything illegal: Compiler and std lib have a set of rules that you follow.
    * Any name with two consecutive underscores in it (```__```)
    * Any name starting with one underscore immediately followed by a capital letter (```_isOk```, ```isOk_too```, ```_IsNotOk```).
    * A name starting with one underscore and in global namespace.
* Don’t waste information: Giving good names is really retaining as much of this information as you can.
    * Limit the use of abbreviations.
    * Don't try to optimize for the minimum number of characters.
    * If a function’s name is too long because the function is doing too many things. Use atomic functions.
    * Function names get artificially bloated when they include superfluous information that is already expressed by their parameter types.
    * Another reason for an name to contain undesirable information is when it contains a negation.
* Pick names consistent with abstraction levels.
    * A good name expresses what code is doing, not how it is doing it.
    * All info that can be deducted from class and parameters shall be avoided (unless you use [Hungarian notation](https://en.wikipedia.org/wiki/Hungarian_notation))

## Examples:

| Bad | Good | Reason |
|:----|:----|:----|
| void saveEmployee(Employee const& employee); | void save(Employee const& employee); | Employee info is in the parameter |
| if (isNotValid(id)) | if (!isValid(id)) | A programmer shall know the meaning of the ! and is shorter |
| std::vector< pair<EmployeeId, double> > computeSalariesPairVector(); | std::vector< pair<EmployeeId, double> > computeEmployeeSalaries(); | The vector compute salaries, never mind the way, you can take the info looking to the object. |

# Bibliography

* [Choose good names in code](https://www.fluentcpp.com/2017/01/30/how-to-choose-good-names/)
