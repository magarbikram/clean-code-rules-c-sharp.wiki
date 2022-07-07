* Function should be small
* One Level of Abstraction per Function should help to keep function smaller.

## Long Function
Not only is it long, but it’s got duplicated
code, lots of odd strings, and many strange and inobvious data types and APIs. See how
much sense you can make of it in the next three minutes.

[Source Code](https://github.com/magarbikram/clean-code-rules-c-sharp/blob/main/CleanCode/HtmlUtilityHelper.cs#L11) for below code snippet
```csharp
public static string RenderPageWithSetupsAndTeardowns(PageData pageData, bool includeSuiteSetup)
{
    WikiPage wikiPage = pageData.GetWikiPage();
    StringBuilder stringBuilder = new StringBuilder();
    if (pageData.HasAttribute("Test"))
    {
        if (includeSuiteSetup)
        {
            WikiPage suiteSetup = PageCrawler.GetInheritedPage(SuiteResponder.SuiteSetupName, wikiPage);
            if (suiteSetup != null)
            {
                WikiPagePath pagePath = suiteSetup.GetPageCrawler().GetFullPath(suiteSetup);
                string pagePathName = PathParser.Render(pagePath);
                stringBuilder.Append("!include -setup .")
                             .Append(pagePathName)
                             .AppendLine();
            }
        }
        WikiPage setup = PageCrawler.GetInheritedPage("Setup", wikiPage);
        if (setup != null)
        {
            WikiPagePath setupPath = wikiPage.GetPageCrawler().GetFullPath(setup);
            string setupPathName = PathParser.Render(setupPath);
            stringBuilder.Append("!include -setup .")
                         .Append(setupPathName)
                         .AppendLine();
        }
    }
    stringBuilder.Append(pageData.GetContent());
    if (pageData.HasAttribute("Test"))
    {
        WikiPage tearDown = PageCrawler.GetInheritedPage("TearDown", wikiPage);
        if (tearDown != null)
        {
            WikiPagePath tearDownPath = wikiPage.GetPageCrawler().GetFullPath(tearDown);
            string tearDownPathName = PathParser.Render(tearDownPath);
            stringBuilder.AppendLine()
                         .Append("!include -teardown .")
                         .Append(tearDownPathName)
                         .AppendLine();
        }
        if (includeSuiteSetup)
        {
            WikiPage suiteTearDown = PageCrawler.GetInheritedPage(SuiteResponder.SuiteTearDownName, wikiPage);
            if (suiteTearDown != null)
            {
                WikiPagePath pagePath = suiteTearDown.GetPageCrawler().GetFullPath(suiteTearDown);
                string pagePathName = PathParser.Render(pagePath);
                stringBuilder.Append("!include -teardown .")
                             .Append(pagePathName)
                             .AppendLine();
            }

        }
    }
    pageData.SetContent(stringBuilder.ToString());
    return pageData.GetHtml();
}
```

## Refactored to Smaller Function
With few simple method extractions, some renaming and little restructuring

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

## Refactored to Even Smaller Function
Above function should be shortened to below function. 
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

## Final Refactored Code  
[Full Source Code](https://github.com/magarbikram/clean-code-rules-c-sharp/blob/main/CleanCode/HtmlUtilityHelperRefactor3.cs#L13)
```csharp
public static string RenderPageWithSetupsAndTeardowns(PageData pageData, bool isSuite)
{
    return SetupTeardownIncluder.Render(pageData, isSuite);
}
```