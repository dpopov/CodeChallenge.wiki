## Workflow

You can find a guide on how our setup works in [[Git, GitHub & Commit Messages]]

## Project Structure

We use Xcode for development, but you are free to use the tool of your choice, as long as you make sure everything still works in Xcode. Once the project is setup you should always use the Workspace **CodeChallenge.xcworkspace**, as it will include the integrated 3rd party code from CocoaPods.

## Coding Guidelines

* All new code (that creates a new file) should be written in Swift
* Please install [Swift-Lint](https://github.com/realm/SwiftLint), as we use it to maintain code sanity
* We realize that we have broken this rule in the past, but as we are aiming for a better maintainable and easier to read code base, make yourself familiar with [SRP](http://clean-swift.com/single-responsibility-principle-for-class/), [MVC](https://www.raywenderlich.com/132662/mvc-in-ios-a-modern-approach) (not the *Massive View Controller* pattern) as well as [MVVM](https://www.objc.io/issues/13-architecture/mvvm/)
* [Clean-Swift](http://clean-swift.com/) is in general a good resource to check out
* Write Tests to verify your code changes. Test the interface, not the implementation!
* If the tests are broken, fix them
* Keep your classes and methods as short as possible
* Prefer _Composition_ over _Inheritance_
* For a more detailed look at how the code should look like, take a look at our [[Coding Guidelines]]
