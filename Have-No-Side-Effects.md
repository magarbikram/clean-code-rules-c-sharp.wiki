Side effects are lies. Your function promises to do one thing, but it also does other hidden things.

Consider, for example, the seemingly innocuous function
```csharp
public class UserValidator
{
    private readonly ICryptographer _cryptographer;

    public UserValidator(ICryptographer cryptographer)
    {
        _cryptographer = cryptographer;
    }
    public bool CheckPassword(string userName, string password)
    {
        User user = UserGateway.FindByName(userName);
        if (user != User.NULL)
        {
            string codedPhrase = user.GetPhraseEncodedByPassword();
            string phrase = _cryptographer.Decrypt(codedPhrase, password);
            if ("Valid Password".Equals(phrase))
            {
                Session.Initialize();
                return true;
            }
        }
        return false;
    }
}
```
The side effect is the call to `Session.Initialize();`, of course. The `CheckPassword` function, by its name, says that it checks the password. The name does not imply that it initializes the session.  

If you must have a `Session.Initialize();`, you should make it clear in the name of the function. In this case we might rename the
function `CheckPasswordAndInitializeSession`, though that certainly violates “Do one thing.”