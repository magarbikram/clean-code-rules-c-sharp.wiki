In order to make sure our functions are doing “one thing,” we need to make sure that the statements within our function are all at the same level of abstraction.

Function below break this rule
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

* There are concepts in there that are at a very high level of abstraction, such as `getHtml();`
* others that are at an intermediate level of abstraction, such as: `String pagePathName = PathParser.render(pagePath);`
* and still others that are remarkably low level, such as: `Append("!include -teardown .")`

Mixing levels of abstraction within a function is always confusing. Readers may not be able to tell whether a particular expression is an essential concept or a detail.