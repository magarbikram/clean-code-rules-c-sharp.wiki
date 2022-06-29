1. [Small!](https://github.com/magarbikram/clean-code-rules-c-sharp/wiki/Function-should-be-Small!)
2. [Do One Thing!](https://github.com/magarbikram/clean-code-rules-c-sharp/wiki/Function-Should-Do-One-Thing!)
3. [One Level of Abstractions per Function](https://github.com/magarbikram/clean-code-rules-c-sharp/wiki/One-Level-of-Abstraction-per-Function)
4. [Few Switch Statements](https://github.com/magarbikram/clean-code-rules-c-sharp/wiki/Switch-Statements)
5. [Use Descriptive Name](https://github.com/magarbikram/clean-code-rules-c-sharp/wiki/Use-Descriptive-Function-Name)
5. [Function Arguments should be Less](https://github.com/magarbikram/clean-code-rules-c-sharp/wiki/Function-Argument-Should-be-Less!)
6. [Have No Side Effects](https://github.com/magarbikram/clean-code-rules-c-sharp/wiki/Have-No-Side-Effects)
7. [Prefer Exceptions to Returning Error Codes](https://github.com/magarbikram/clean-code-rules-c-sharp/wiki/Prefer-Exceptions-to-Returning-Error-Codes)
8. [DRY (Don't Repeat Yourself)](https://github.com/magarbikram/clean-code-rules-c-sharp/wiki/Don%E2%80%99t-Repeat-Yourself)

## How Do You Write Functions Like This?
Writing software is like any other kind of writing. When you write a paper or an article, you get your thoughts down first, then you massage it until it reads well. The first draft might be clumsy and disorganized, so you wordsmith it and restructure it and refine it until it reads the way you want it to read.

  When I write functions, they come out long and complicated. They have lots of indenting and nested loops. They have long argument lists. The names are arbitrary, and there is duplicated code. But I also have a suite of unit tests that cover every one of those
clumsy lines of code.  

  So then I massage and refine that code, splitting out functions, changing names, eliminating
duplication. I shrink the methods and reorder them. Sometimes I break out whole classes, all the while keeping the tests passing.  

In the end, I wind up with functions that follow the rules I’ve laid down in this chapter. I don’t write them that way to start. I don’t think anyone could.