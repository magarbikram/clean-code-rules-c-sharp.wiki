"Function should do one thing. They should do it well. They should only do it"

***

The only problem is that, it is hard to know what "one thing" is.

Does a function below do one thing?  
[Source Code](https://github.com/magarbikram/clean-code-rules-c-sharp/blob/main/CleanCode/HtmlUtilityHelperRefactor2.cs#L11) for below code snippet
```csharp
public static string RenderPageWithSetupsAndTeardowns(PageData pageData, bool isSuite)
{
    bool isTestPage = pageData.HasAttribute("Test");
    
    if (isTestPage)
    {
        IncludeSetupAndTearDownPages(pageData, isSuite);
    }

    return pageData.GetHtml();
}

```
It’s easy to make the case that it’s doing three things:
1. Determining whether the page is a test page.
2. If so, including setups and teardowns.
3. Rendering the page in HTML.

So which is it? Is the function doing one thing or three things?
* Notice that the three steps of the function are one level of abstraction below the stated name of the function
* We can describe the function by describing it as a brief TO4 paragraph:  
"TO RenderPageWithSetupsAndTeardowns, we check to see whether the page is a test page
and if so, we include the setups and teardowns. In either case we render the page in
HTML."

If a function does only those steps that are one level below the stated name of the
function, then the function is doing one thing.

Code below is in two level of abstraction, as we were able to shrink it down to above code

[Source Code](https://github.com/magarbikram/clean-code-rules-c-sharp/blob/main/CleanCode/HtmlUtilityHelperRefactor1.cs#L11) for below code snippet
```csharp
public static string RenderPageWithSetupsAndTeardowns(PageData pageData, bool isSuite)
{
    bool isTestPage = pageData.HasAttribute("Test");
    
    if (isTestPage)
    {
        WikiPage testPage = pageData.GetWikiPage();
        StringBuilder newPageContent = new StringBuilder();
        IncludeSetupPages(testPage, newPageContent, isSuite);
        newPageContent.Append(pageData.GetContent());
        IncludeTearDownPages(isSuite, testPage, newPageContent);
        pageData.SetContent(newPageContent.ToString());
    }

    return pageData.GetHtml();
}

```

So, another way to know that a function is doing more than “one thing” is if you can
extract another function from it with a name that is not merely a restatement of its implementation