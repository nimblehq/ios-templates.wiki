# Goal 🏆
Quickly create a code snippet that usually used when coding

# Usage
After installing it through `bash install.sh`, then simply typing follows a `completion` in your editor

![](https://media.giphy.com/media/GNOLSTuA807trkSiZa/giphy.gif)

# Available Code Snippets
## Unit Test
### Common
#### Create `context` closure
Completion: `ucon`
```swift
context("when <#func#> is called") {
                
    beforeEach {
        <#action#>
    }
}
```
#### Create `it` closure
Completion: `uit`
```swift
it(<#T##description: String##String#>) {
    <#code#>
}
```

### Router
#### Create `it` closure which present a view controller
Completion: `itpresent`
```swift
it("presents <#module#> view") {
    expect(viewController.presentedViewController)
        .to(beAKindOf(<#viewController#>.self))
}
```
#### Create `it` closure which pushes a view controller
Completion: `itpush`
```swift
it("pushes to <#module#> view") {
    expect(navViewController.pushedViewController)
        .to(beAKindOf(<#view#>.self))
}
```

### Presenter
#### Create `it` closure which call an object
Completion: `itcall`
```swift
it("calls <#object#> to <#do#>") {
    <#action#>
}
```

### Interactor
#### Create `it` closure which triggers output
Completion: `itcall`
```swift
it("calls output to trigger <#func#>") {
    <#code#>
}
```

### Swiftlint
#### Create swiftlint disable statement
Completion: `slhdiable`
```swift
//  swiftlint:disable function_body_length closure_body_length
```