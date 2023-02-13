## Swift

- Learn Swift in Y Minutes https://learnxinyminutes.com/docs/swift/

Unique language features:

- var is mutable, let is immutable.
  - If you let-bind a value type, all of its properties are immutable
- Switch statement (like Rust's match) https://docs.swift.org/swift-book/LanguageGuide/ControlFlow.html#ID127
- Structures and classes https://docs.swift.org/swift-book/LanguageGuide/ClassesAndStructures.html
- Structs are value types.
    - They can have methods and other fancy things that classes have in other languages.
    - Prefer structs whenever possible.
    - They do NOT support inheritance.
    - Methods may not mutate struct instance unless marked [mutating](https://www.swiftbysundell.com/articles/mutating-and-nonmutating-swift-contexts/)
- Classes are reference types.
    - Memory is managed via reference counting.
    - They DO support inheritance (but we try to avoid it)
- [Protocols](https://docs.swift.org/swift-book/LanguageGuide/Protocols.html) are similar to traits in Rust, or interfaces in Java.
- [Generics](https://docs.swift.org/swift-book/LanguageGuide/Generics.html)
- [Functions and methods](https://docs.swift.org/swift-book/LanguageGuide/Functions.html) have explicit labels
- [Closures](https://docs.swift.org/swift-book/LanguageGuide/Closures.html), written `{ arg in ... }` (think Ruby blocks). Closures and also static functions and methods may be passed as arguments to functions.
- Swift tends to have a lot of Syntax sugar, such as [trailing closure syntax](https://www.hackingwithswift.com/sixty/6/5/trailing-closure-syntax). Don't let it spook you!

## SwiftUI

- **Start here** (40min): this excellent tutorial walks you through all of the essentials of SwiftUI https://developer.apple.com/tutorials/swiftui/creating-and-combining-views

## More Resources

- Point-Free Co creates excellent walkthroughs and videos https://www.pointfree.co/
- https://www.swiftbysundell.com/