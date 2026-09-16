Most iOS apps follow the same basic structure and patterns.

# Model-View-Controller

Most of your code can be broken into three categories: model, view, controller.

## Model

The model layer handles the important logic of your app. In a photo-sharing social network, it would include entities like "Users" and "Photos." Often, the model handles storing data.

The model should be presentation agnostic. A well designed model could be reused between iPhone, iPad, and Mac.

## View

Everything involving UI and presentation falls into the view. UIKit provides the base classes, such as `UIView`, `UIButton`, and `UIImageView`. You can subclass and create your own views, but the views provided by UIKit are highly customizable, and you should stick to them whenever possible.

## Controller

The controller sits between your model and view. When you tap a button, the view controller should handle the event and update the model. If the model updates, the view controller reflects this by updating the view.

Each view controller usually correlates to one screen within your app. For instance, an email client would probably have an `AccountsListViewController`. If you clicked on an account, it would push in to an `InboxViewController`, which displays a list of emails. If you tapped an email, it would display the full email within an `EmailDetailsViewController`.

Your view controllers will always subclass from `UIViewController`, provided by UIKit. You can handle common events by overriding methods. For instance, if you want to start polling an endpoint when your view appears on screen, you could override `viewDidAppear(animated: Bool)`

# The App Delegate

If you want to hook into important events in the application lifecycle, you implement delegate methods in your app delegate. Events could include application launch, entering the background, and receiving incoming push notifications.

For instance, if you want to execute code after the application launches, you override:

```swift
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
  // Your code here
}
```

# Services and Extensions

Your app may provide services to the OS, and other apps. For instance, you can register a custom URL scheme, so when someone launches, `myApp://home`, it opens your app, and you present the user with their home screen. You can add this support by adding a few keys to your `Info.plist`.

iOS also supports a wide range of app extensions — separate bundles that ship inside your app and vend its services to other parts of the system. For example, you can show glanceable content in a Home Screen or Lock Screen widget, provide a custom keyboard, or add an action to the share sheet. The system runs extensions as separate processes, but they are bundled within your main app.

More: [App and system extensions](https://developer.apple.com/documentation/technologyoverviews/app-extensions) (Apple's current overview, which supersedes the archived [App Extension Programming Guide](https://developer.apple.com/library/archive/documentation/General/Conceptual/ExtensibilityPG/ExtensionOverview.html))

# System Frameworks

The more interesting functionality of the device is exposed to you via system frameworks. For instance, if you want to get the user's current location, you only need to import the *Core Location* framework, and write a few lines of code.

You spend most of your time working with UIKit, which provides all the view classes. You'll often work with Foundation, which provides the basic building blocks of the language, such as strings, numbers, arrays, dictionaries.

Other interesting frameworks include:

* Contacts - Accessing the user's contacts (Apple's replacement for the AddressBook framework, which has been deprecated since iOS 9)
* Map Kit - Displaying maps
* EventKit - Working with the user's calendar
* Core Graphics - Drawing
* AVFoundation - Displaying audio and video
* Core Motion - Accessing accelerometer and gyroscope data

The higher level frameworks are usually exposed in Objective-C or Swift, higher level languages. Lower level APIs, such as Core Graphics, follow a C API.

* [Technology Overviews](https://developer.apple.com/documentation/technologyoverviews/) (Apple's current successor to the archived "iOS Technologies Overview" and "iOS Frameworks" reference)
* [What are Frameworks? (archived)](https://developer.apple.com/library/archive/documentation/MacOSX/Conceptual/BPFrameworks/Concepts/WhatAreFrameworks.html)

# External Frameworks

If you're coming from web or backend development, you'll find yourself using fewer external libraries than you're used to. You'll find yourself getting surprisingly far with only the frameworks Apple provides. However, you will likely integrate an external library here and there to fill in gaps. It may be an open source library, or an internal library used by your company.


Libraries are commonly packaged as dynamic frameworks. Dynamic frameworks behave similar to system frameworks, but you can bundle them alongside your app.

The integration path built into Xcode is [Swift Package Manager](https://developer.apple.com/documentation/xcode/adding-package-dependencies-to-your-app): choose File > Add Package Dependencies and enter the package's source control repository URL, and Xcode fetches it and manages its version for you. Another widely used tool is the [CocoaPods](https://cocoapods.org) open source project, which acts similar to Ruby's *Bundler*, allowing you to specify external dependencies in a `Podfile` and run a single command to load them into your project.

More: [Framing Your Work](https://apontious.com/2014/06/21/framing-your-work/) - Bundling your work in a dynamic framework

# References

* [SwiftUI tutorials](https://developer.apple.com/tutorials/swiftui) (Apple's current getting-started path, which superseded the archived "Start Developing iOS Apps Today" Swift tutorial)