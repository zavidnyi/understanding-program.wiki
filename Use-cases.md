# Easier understanding of commits
Say you have a large change you are working on or are reviewing. Our system will provide a way to see structural changes instead of a list of modified files. I see this being implemented directly in a commit change window as an additional dropdown menu:

![commit history](https://user-images.githubusercontent.com/45592678/232504170-62eb9815-c293-4c31-8d05-8832b4244e14.png)

# IDE scripting & simple language extensions
Since I want users to be able to add their own refactoring and code modification options there will be an option to create your own scripts that would run in your current ide context. Additionally, I see potential in allowing users to define their own language constructs, for example, let's say I have multiple code fragments like that test my `KnapsackSolver` on inputs from various files:
```kotlin
    @Test
    fun `test <file_name>`() {
        val problem = knapsackProblemFromFile(getTestFile("<file_name>.txt"))
        assertEquals(<expect>, KnapsackSolver(problem).solve())
    }
```
Here, I would like to define my custom construct, which would be displayed in IDE as:
```kotlin
test knapsack solver for <file_name> and expect answer <expect>
```
This would not add any additional compilation overhead but will make code readability so much better.
