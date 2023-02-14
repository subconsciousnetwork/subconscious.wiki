## Swift

- **Start here**: Learn Swift in Y Minutes https://learnxinyminutes.com/docs/swift/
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
- Views https://developer.apple.com/documentation/swiftui/view
- Layout is done mostly through `HStack`, `VStack` and `Spacer()`. You can think of SwiftUI's layout model as similar to Flexbox on the web. https://developer.apple.com/documentation/swiftui/building-layouts-with-stack-views
- View State
    - `@State` is a source of truth for simple state, such as a string https://developer.apple.com/documentation/swiftui/state
    - `@Binding` is a getter/setter for a source of truth that lives somewhere else. Many SwiftUI APIs use bindings, so you'll want to get familiar with them. https://developer.apple.com/documentation/swiftui/binding
    - `@StateObject` / `@ObservableObject` is a source of truth for more complex states (models). ObservableStore, our Our Redux-like library is an ObservableObject https://developer.apple.com/documentation/swiftui/managing-model-data-in-your-app
- View lifetime
    - This video talks through view lifecyles https://developer.apple.com/videos/play/wwdc2021/10022/
    - Views are very cheap. You can think of them as a virtual DOM. They are recreated and thrown away all the time.
        - I think there _is_ some kind of persistent DOM-like thing behind the curtain that Apple's framework manages on our behalf. We never interact with it. We just hand it the view tree we want to see, and SwiftUI figures out how to render it.
    - The `body` property of a view is only recalculated when the properties of that particular view actually change.
    - The lifetime of a view is the lifetime of its ID, NOT the lifetime of the struct.
        - You can assign an explicit ID to a view via the `.id()` method, but you almost never have to. SwiftUI will generally synthesize one via the view's placement in the view tree.
        - DON'T implement a view's `init`
        - DON'T rely on the struct's lifetime.
    - SwiftUI makes sure that state like `@State` and `@StateObject` lives for the entire lifetime of the view ID. In other words, these states outlive the individual view struct instance lifetimes. View instances can be trashed and rebuilt, but the state instance remains the same between them.
    - There are lifecycle events like `onAppear` that are exposed via methods https://www.swiftbysundell.com/articles/the-lifecycle-and-semantics-of-a-swiftui-view/

## Combine

Swift's Reactive Signals framework. You can think of this as a stream. SwiftUI uses Combine under the hood to signal when `@ObservableObject` `@Published` mutate (and thus when views need recalculation. We also use Combine to model side-effects in ObservableStore.

- https://developer.apple.com/documentation/combine
- https://developer.apple.com/documentation/combine/receiving-and-handling-events-with-combine
- https://www.swiftbysundell.com/basics/combine/

## ObservableStore

Nearly all of the work you do will be with ObservableStore. It's an Elm/Redux-like store that handles deterministic state changes, as well as managing side-effects such as HTTP requests.

TLDR:

- A Store is an ObservableObject
- It deterministically updates state through Actions (messages) passed to its `.send()` method.
    - You can't update its state directly, only through messages. Same messages in same order = same state.
- Store requires a model struct that conforms to `ModelProtocol`. Conformance means implementing a static `update` function on the model type. This function describes how to take a model and and action, and produce a new model (plus any side-effects).

Going deeper:

- Read through the ObservableStore README https://github.com/subconsciousnetwork/ObservableStore
- Walk through the code of ObservableStore https://github.com/subconsciousnetwork/ObservableStore/blob/main/Sources/ObservableStore/ObservableStore.swift
    - What did you learn?
    - What questions did you have?
    - What surprised you?

## Subconscious App Structure

Subconscious uses [ObservableStore](https://github.com/subconsciousnetwork/ObservableStore/) to manage app state. The app has a single shared store for all shared state. Additionally, the app is divided into major views, each of which has its own local store.

- `Store<AppModel>` contains all shared state for the app, such as database state.
- `Store<NotebookModel>` manages state for the notes tab of the app
- `Store<DetailModel>` manages state for the detail view/editor. Each note in the navigation stack has its own instance.

In general, each major tab of the app will have its own local store. This is because in iOS tabs do not interact with each other and share minimal state, making them essentially like mini-apps.

Additionally, the editor (detail) manages its own internal state since this is one of the more complex parts of the app, and the state is invalidated with every keystroke. Isolating the editor this way is a big performance boost, since the other parts of the view tree do not get touched.

Other than that we avoid proliferating stores. The ideal is one source of truth per tab, plus one shared store for "meta" stuff.

## More Resources

- Point-Free Co creates excellent walkthroughs and videos https://www.pointfree.co/
- https://www.swiftbysundell.com/