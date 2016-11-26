# Naming

We will use the prefix `CV` for our code. We also prefix Swift types.

# General

* If you touch a certain file/method/…, leave it nicer as you found it
* Keep your code free of warnings
* Keep your public interface as small as possible
* TODOs in the code should be used sparingly, prefer to create a Github Issue
* If you still create a TODO in code, use the following syntax: `// TODO: `
* Use `//` comments over C-Style `/* */` comments
* 2 empty lines between different sections in a file (e.g. extensions)
* 1 empty line between methods
* Don't expose mutable data structures in your interface (e.g. `NSMutableArray`)
* Prefer early exits with `if` or `guard` over indentation-of-doom
* Use assertions to test your pre- and postconditions

## Code Organization

* Methods should be grouped by inheritance
* the first group however should always be called `Lifecycle` and should contain all initializers (regardless of inheritance) and `dealloc`.
* The last group should be called `Private` and should contain stuff only used internally
* Name these groups with `// MARK: - Name` sections

# Swift

Swift is our language of choice for new code.

* We require the use of `self` in Swift
* Protocols are your friend, use them
* Classes are final by default, only change it if necessary
* No Semicolons or Parenthesis when not needed, e.g. `if`
* Structure classes with extensions and `// MARK: - Section`
* Functional priniciples can help write clean and readable code, make yourself familiar with `map`, `flatMap`, `reduce`, `filter`
* Install [Swift-Lint](https://github.com/realm/SwiftLint)
