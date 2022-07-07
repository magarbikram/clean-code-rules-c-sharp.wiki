Names are everywhere in software. We name our variables, our functions, our arguments, classes, and packages. We name our source files and the directories that contain them. Because we do so much of it, we’d better do it well.  

## Use Intention-Revealing Names
Choosing good names takes time but saves more than it takes. So take care with your names and change them when you find better ones. Everyone who reads your code (including you) will be happier if you do.

The name of a variable, function, or class, should answer all the big questions. It should tell you why it exists, what it does, and how it is used. If a name requires a comment, then the name does not reveal its intent.  
`int d; // elapsed time in days` vs `int elapsedTimeInDays;`

Choosing names that reveal intent can make it much easier to understand and change code. What is the purpose of this code?  
[Source Code](https://github.com/magarbikram/clean-code-rules-c-sharp/blob/main/CleanCode/MineSweeper.cs)
```csharp
public IList<int[]> GetThem()
{
    IList<int[]> list1 = new List<int[]>();
    foreach (int[] x in theList)
    {
        if (x[0] == 4)
        {
            list1.Add(x);
        }
    }
    return list1;
}
```

Even though this code is simple, but still hard to understand.
1. What kinds of things are in _theList_?
2. What is the significance of the _zeroth subscript_ of an item in _theList_?
3. What is the significance of the value _4_?
4. How would I use the list being returned?

The answers to these questions are not present in the code sample, but they could have been. Say that we’re working in a mine sweeper game. We find that the board is a list of cells called _theList_. Let’s rename that to `gameBoard`.  
  
Each cell on the board is represented by a simple array. We further find that the _zeroth subscript_ is the location of a _status_ value and that a status value of _4_ means “flagged.” Just by giving these concepts names we can improve the code considerably:  
[Source Code](https://github.com/magarbikram/clean-code-rules-c-sharp/blob/main/CleanCode/MineSweeperRefactor1.cs)
```csharp
public IList<int[]> GetFlaggedCells()
{
    IList<int[]> flaggedCells = new List<int[]>();
    foreach (int[] cell in gameBoard)
    {
        if (cell[StatusValue] == CellStatus.Flagged)
        {
            flaggedCells.Add(cell);
        }
    }
    return flaggedCells;
}
```
or even better with Cell class  [Source Code](https://github.com/magarbikram/clean-code-rules-c-sharp/blob/main/CleanCode/MineSweeperRefactor2.cs)
```csharp
public IList<Cell> GetFlaggedCells()
{
    IList<Cell> flaggedCells = new List<Cell>();
    foreach (Cell cell in gameBoard)
    {
        if (cell.IsFlagged())
        {
            flaggedCells.Add(cell);
        }
    }
    return flaggedCells;
}
```