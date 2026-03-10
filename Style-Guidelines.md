_Owner: Carlos Alvarado, Prachi Patel, Abigail-Luez Yahn and George Navarre | Last updated: 2026-02-09 | Status: Draft_

### NAMING CONVENTIONS

#### Classes
* Rules
  * Use Pascal Case
  * Script file name should match the class name, especially for classes inheriting from MonoBehavior
* Examples
  * `public class PlayerController : Monobehavior`
  * Script file name is then PlayerController.cs

#### Methods
* Rules
  * The method name will use Pascal case
  * The name begins with a verb
  * If the method returns a bool, then it should be in the form of a question
  * Parameters should be camel case
* Examples
  * `void AddPoint(int currentScore)`
  * `bool IsLastPellet(int numberPelletsRemaining)`
  * `bool HasStartedGame()`
  * `void MovePlayer()`

#### Variables and Fields
* Rules
  * The variable will use camel case
  * Use camel case for private fields and start with an underscore
  * Use Pascal case for public fields
  * Boolean variables should begin with a verb (is, can, has, etc.)
  * Names should be descriptive and meaningful to show the purpose
  * Fields should be initialized to default values
  * Constant should have all letters capitalized
  * Don’t use special characters
* Examples
  * `int currentScore = 0;`
  * `private int _score = 0;`
  * `public int MaxLives = 3;`
  * `private bool_isGhost = false;`
  * `private const int MAX_JUMP_HEIGHT = 5f;`
#### Files
* Rules
  * File names must match the class name
  * Uses Pascal case
  * Don’t use spaces or special characters
  * Organize scripts by purpose/type
  * Have only one class per file
* Examples
  * GameManager --> GameManager.cs
  * InventoryItems --> InventoryItems.cs

### FORMATTING

#### Braces
* Rule
  * Use the Allman style. This style puts the opening curly brace on a new line. If there is a single line statement, still use braces for readability.
* Example
```
void DisplayScore(int score)
{
    Debug.Log(“Current score: “ + score);
}
```
#### Indentation
* Rule
  * All indentations should be a length of 4
#### Spaces
* Rules
  * Use a single space after a comma
  * Don’t use a space after a parenthesis
  * Don’t have a space between a function and a parenthesis
  * Try not to use spaces inside brackets
  * For conditionals, use a single space before parentheses of flow-control statements and a space around comparison operators
* Examples
  * `Vector3 position = new Vector3(1f, 2f, 3f);`
  * `AddPoint();`
  * `int[ ] scores = new int[5];`
  * `if (_score > 0)`

### COMMENT AND DOCUMENTATION EXPECTATIONS
#### XML Standard
* Rules
  * Every line starts with ///
  * The block is wrapped in `<summary> ... </summary>`
  * This standard is used for classes, methods, and variables
#### Classes
* Rules
  * Must have an XML comment 
  * Describe the purpose of the class
#### Methods
* Rules
  * Must have an XML comment
  * Include parameters and return value if applicable
#### Code Blocks
* Rule
  * Use inline comments for code blocks
* Example
  * `// Reset score at the start of the level`
#### Sections
* Rule
  * Use comment headers to divide long scripts into sections
* Example
```
// ============================
// Player Movement
// ============================
```

### REFERENCES
1. "Naming and Code Style Tips for C# Scripting in Unity," Unity, 2026. [Online]. Available: https://unity.com/how-to/naming-and-code-style-tips-c-scripting-unity. [Accessed 9 February 2026].
2. "Formatting Best Practives for C# Scripting in Unity," Unity, 2026. [Online]. Available: https://unity.com/how-to/formatting-best-practices-c-scripting-unity. [Accessed 8 February 2026].

