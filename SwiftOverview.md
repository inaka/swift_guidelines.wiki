# Learning Swift

In many ways, coding in Swift can be extremely flexible. You can just use it as if it were an alien variant of Objective-C -- with a few gotchas. This is most likely the best way to get the basics of the language under your fingers.

#### Swift and Objective-C
* Many things are similar in the two languages. [Learn about doing ObjC things the Swift way](Overview_SwiftObjC_similarities).
* The way `nil` is handled is a big difference. [Learn about Optionals](Overview_Optionals).
* [Enums](Overview_Enums) are much more powerful in Swift.
* Implementing Swift's built-in [Protocols](Overview_Protocols) add powerful functionality to your [Structs](Overview_Structs) and [Classes](Overview_Classes).
* [Properties](Overview_Properties) -- especially **getters** and **setters**.
* [switch](Overview_Switch) the `switch` statement provides so much more in Swift.
* [Tuples](Overview_Tuples) are new to Swift.

#### Interesting links
* [Good argument for choosing Value Types (structs) over reference types (classes)](https://realm.io/news/andy-matuschak-controlling-complexity/)
* [State](http://2014.funswiftconf.com/speakers/justin.html)
* Interesting article on MVVM using Generics to bind values to UIViews [Bindings, Generics, Swift and MVVM](http://rasic.info/bindings-generics-swift-and-mvvm/)

## Coding Strategies

### 1. Aspirational

Oy, we're talking *functional programming*. Let's revisit this once the whole team comes up to speed. Specific built-in functions like map and reduce will be discussed in this document now, however.

### 2. Ideal

Especially for Models, **structs** are preferable to **classes**. **Structs** tend to have much greater performance over **classes**. **Classes** with no superclass are preferable to **classes** subclassed from `NSObject`, and are therefore preferable, when appropriate. Items that require infrastructure like [KVO](https://developer.apple.com/library/ios/documentation/Cocoa/Conceptual/KeyValueObserving/Articles/KVOCompliance.html) and [Notifications](https://developer.apple.com/library/mac/documentation/Cocoa/Reference/Foundation/Classes/NSNotification_Class/index.html#//apple_ref/occ/cl/NSNotification) need to subclass from `NSObject`. Any item that requires UIKit should also be based on NSObject (such as `UIViewController`, `UITableViewDataSource`, `UIView` ...)

The rational behind this is that one's objects should be as lightweight as possible. [Structs](Overview_Structs) are *value types*. [Classes](Overview_Classes) are *reference types*.

[Structs](Overview_Structs) will never magically have their underlying data changed from beneath you. **Structs** will never have threading issues. **Structs** are your friends. [Classes](Overview_Classes) are those friends who you're never sure if they will stab you in the back one day.

A **model** stores things. In the ideal world, a **model** is a *value type*. [Controllers](Overview_Controllers) and [View Models](Overview_MVVM) *do* things, and as such should be [Classes](Overview_Classes).

If your item hierarchy depends on subclassing, use [Classes](Overview_Classes). [Structs](Overview_Structs) cannot have any *superclass*.

> #### Structs vs. Classes
> Structs are *value types* and Classes are *reference types*.
> * **Value types** (Structs and Enums) are inherently thread-safe, since they are always passed by value, so the underlying properties will not be changed by a process on another thread.
> * [Structs](Overview_Structs) should be considered immutable (although you can mutate their properties via the *mutating* keyword).
> * [Classes](Overview_Classes) are inheritable (a class can have a superclass. A struct cannot).
> * Both [Classes](Overview_Classes) and [Structs](Overview_Structs), however, can conform to [Protocols](Overview_Protocols).
> * If you need to rely on **KVO** or respond to `NSNotifications`, you *must* use a [Class](Overview_Classes) and inherit from `NSObject`.
> * In the short term, *classes* are easier to deal with for model objects, especially when passing an item between, say, a `UITableViewRow` to a *detail view*. However, keep in mind that this specific example is really hiding a bigger issue, which is one's strategy regarding [Maintaining State](Overview_State) in an application.

### 3. Pragmatic

When porting code or in a pinch, use [Classes](Overview_Classes). But realize you should *feel guilty* for doing so by default, and be ready to back up your design decision with solid reasoning should the inevitable question comes up about it in your pull request.