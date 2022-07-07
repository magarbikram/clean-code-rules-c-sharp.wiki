Duplication may be the root of all evil in software. Many principles and practices have been created for the purpose of controlling or eliminating it.

Could you spot duplication in code below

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
Look back at code above carefully and you will notice that there is an algorithm that gets repeated four times, once for each of the **SetUp**, **SuiteSetUp**, **TearDown**, and **SuiteTearDown** cases. It’s not easy to spot this duplication because the four instances are intermixed with other code and aren’t uniformly duplicated. 
* Still, the duplication is a problem because it bloats the code and will require four-fold modification should the algorithm ever have to change. 
* It is also a four-fold opportunity for an error of omission.