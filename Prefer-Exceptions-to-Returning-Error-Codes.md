Returning error codes from command functions is a subtle violation of command query separation. It promotes commands being used as expressions in the predicates of if statements.
```csharp
if (DeletePage(page) == E_OK)
```
It lead to deeply nested structures. When you return an error code, you create the problem that the caller must deal with the error immediately.
```csharp
if (DeletePage(page) == E_OK)
{
    if (registry.DeleteReference(page.name) == E_OK)
    {
        if (configKeys.DeleteKey(page.name.makeKey()) == E_OK)
        {
            logger.LogInfo("page deleted");
        }
        else
        {
            logger.LogError("configKey not deleted");
        }
    }
    else
    {
        logger.LogError("deleteReference from registry failed");
    }
}
else
{
    logger.LogError("delete failed");
    return E_ERROR;
}
```  
On the other hand, if you use exceptions instead of returned error codes, then the error processing code can be separated from the happy path code and can be simplified:
```csharp
try
{
    DeletePage(page);
    registry.DeleteReference(page.name);
    configKeys.DeleteKey(page.name.makeKey());
}
catch (Exception e)
{
    logger.LogError(e.Message);
}
```

## Extract Try/Catch Blocks
Try/catch blocks are ugly in their own right. They confuse the structure of the code and mix error processing with normal processing. So it is better to extract the bodies of the try and catch blocks out into functions of their own.
```csharp
public class PageHelper
{
    ...
    
    public void Delete(Page page)
    {
        try
        {
            DeletePageAndAllReferences(page);
        }
        catch (Exception e)
        {
            logError(e);
        }
    }

    private void DeletePageAndAllReferences(Page page)
    {
        DeletePage(page);
        registry.DeleteReference(page.name);
        configKeys.DeleteKey(page.name.makeKey());
    }

    private void LogError(Exception e)
    {
        logger.LogError(e.Message);
    }
}
```
### Error Handling Is One Thing
Functions should do one thing. Error handing is one thing. Thus, a function that handles errors should do nothing else. This implies (as in the example above) that if the keyword try exists in a function, it should be the very first word in the function and that there should be nothing after the catch/finally blocks.