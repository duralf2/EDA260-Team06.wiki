## Good tests
 - All tests in `ReadFileTest.java`.
 - All tests in `ContestantTest.java`.
 - All tests in `TimeTest.java`.

## Bad tests
 - `ResultTest.testResult` causes a `NullPointerException` at `sort.sortTime`, `null` as a second parameter isn't supported by the method.
 - `ReadFileTest.nonExistingFile` has both `FileNotFoundException` and `IOException` in its `throws`.
 - `AcceptanceTestStory*.java`. Are the different versions even required? There is significant code duplication in all three files, most notably the `readFileAsString` method in 9 and 16. If all three acceptancetests are required, they should at least be merged into one file and have their code duplication reduced.

## Missing tests
 - A lot of classes in `src.register.model` are missing tests completely. Only 3/9 classes have tests (`Contestant`, `DataStructure`, `Time`). However, the classes that do have test have near complete coverage (>95%).
 - `TimeRegistrationHandler.java` in `src.register.logic` has no tests at all.
 - The entire `src.register.gui` module has 0% code coverage, although this might be as intended.

## Tips and tricks for writing better tests
 - Take advantage of code coverage analysis. If one discovers that Eclipse doesn't do this to to a satisfactory standard one may try a \<biased\>superior\</biased\> IDE with integrated support such as [IntelliJ IDEA](https://www.jetbrains.com/idea/download/) (the Ultimate Edition is free for students).
 - Make sure you don't write code that has already been written, take advantage of available helper methods in the codebase or other tests, refactor if necessary. Code duplication analysis is a good tool to detect if you have written something that already exists.
 - Before making a commit, always make sure that you have covered all the possible edge cases.
 - Have you written tests that trigger all the exceptions possible to trigger?
 - Tests should be easy to understand, a test that is hard to understand is both more error prone and harder to correct if wrong or incomplete.

## Summary
In general, the tests written are good. What is lacking is significant code duplication in some tests along with non-existent code coverage in certain classes.