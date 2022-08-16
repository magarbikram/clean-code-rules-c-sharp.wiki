Comments are not like Schindler’s List. They are not “pure good.” Indeed, comments are, at best, a necessary evil. If our programming languages were expressive enough, or if we had the talent to subtly wield those languages to express our intent, we would not need
comments very much—perhaps not at all.

* So when you find yourself in a position where you need to write a comment, think it through and see whether there isn’t some way to turn the tables and express yourself in code.
* The older a comment is, and the farther away it is from the code it describes, the more likely it is to be just plain wrong.
* Code changes and evolves. Chunks of it move from here to there. Unfortunately the comments don’t always follow them—can’t always follow them.

## Comments Do Not Make Up for Bad Code
* One of the more common motivations for writing comments is bad code.
* Clear and expressive code with few comments is far superior to cluttered and complex code with lots of comments.

## Explain Yourself in Code
There are certainly times when code makes a poor vehicle for explanation. Which one is better

```csharp
// Check to see if the employee is eligible for full benefits
if ((employee.Flags & HOURLY_FLAG) && (employee.Age > 65))
{
   ...
}
```
Or this?
```csharp
if (employee.IsEligibleForFullBenefits())
{
   ...
}
```