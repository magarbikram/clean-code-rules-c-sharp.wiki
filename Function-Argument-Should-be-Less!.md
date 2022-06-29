> Less is better!

* The ideal number of arguments for a function is zero
* Next comes one, followed closely by two
* Three arguments should be avoided where possible
* More than three requires very special justification—and then shouldn’t be used anyway.

`IncludeSetupPage()` is easier to understand than `IncludeSetupPageInto(newPageContent)`
## Common Functions with One Argument
There are two very common reasons to pass a single argument into a function. 
* You may be asking a question about that argument, as in `boolean Exists(“MyFilePath”)`. 
* Or you may be operating on that argument, transforming it into something else and returning it. For example, `FileStream OpenRead(string path)` transforms a file name String into a FileStream return value.
* Try to avoid any functions that don’t follow these forms, for example, `void IncludeSetupPageInto(StringBuilder pageText)`. Using an output argument instead of a return value for a transformation is confusing
* If a function is going to transform its input argument, the transformation should appear as the return value, for example `StringBuilder IncludeSetupPageInto(StringBuilder pageText)` is better than above because, at least it still follows the form of a transformation

## Flag Arguments
* Flag arguments are ugly. Passing a boolean into a function is a truly terrible practice. 
* It immediately complicates the signature of the method, loudly proclaiming that this function does more than one thing.  
* It does one thing if the flag is true and another if the flag is false!  

The method call `Render(true)` is just plain confusing to a poor reader. Mousing over the call
and seeing `Render(boolean isSuite)` helps a little, but not that much. We should have split the function into two: `RenderForSuite()` and `RenderForSingleTest()`.

## Function with Two Arguments
A function with two arguments is harder to understand than a monadic function. For example, `WriteField(name)` is easier to understand than `WriteField(outputStream, name)`  
There are times, of course, where two arguments are appropriate. For example, `Point p = new Point(0,0);` is perfectly reasonable

## Function with Three Arguments
* Functions that take three arguments are significantly harder to understand. Try to avoid it if possible.
* On the other hand, here is a function with three arguments, that is not quite so insidious `Equal(decimal expected, decimal actual, int precision)`. Although this still requires a double-take, it’s one that’s worth taking. It’s always good to be reminded that equality of floating point values is a relative thing

## Argument Objects
When a function seems to need more than two or three arguments, it is likely that some of those arguments ought to be wrapped into a class of their own. Consider, for example, the difference between the two following declarations:  

`Circle MakeCircle(double x, double y, double radius);`  

`Circle MakeCircle(Point center, double radius);`