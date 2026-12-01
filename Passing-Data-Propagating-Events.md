## Overview

While your application runs, as [events are triggered and
processed][maineventloop], you'll need a way for objects in your
application to propagate these events and to get the data they need from
each other in order to respond properly.

[maineventloop]: https://developer.apple.com/library/archive/documentation/General/Conceptual/Devpedia-CocoaApp/MainEventLoop.html

In iOS, there are quite a few standard ways to pass data and propagate
events between objects:

* Delegate pattern
* Passing blocks (closures) around
* Target-Action pattern
* Publish/Subscribe message bus with `NotificationCenter`

This guide gives a high-level overview of each of these mechanisms with
a focus on passing data and propagating events between two different
view controllers and between view controllers and views.  Generally when
working with view controllers and views, the following steps are typical:

1. A view controller `VC1` configures a view or another view controller
   `V2`.  This can be done by calling an initializer or by
obtaining a reference to and setting properties on `V2`.
2. The second view or view controller `V2` is loaded and shown on the
   screen.  Additionally `V2` may request more information from `VC1`
while it's on the screen.
3. The user triggers an event in `V2` that needs to be handled in `VC1`.
   This means that `V2` will need to propagate the event and possibly
send some information about its current state to `VC1`.

## Basic example

To demonstrate this basic use case, we'll use a standard example
throughout. We'll build a demo app that lets the user change the
background color of the main view controller by opening up a secondary
color picker view controller.

<a href="https://imgur.com/XgIWavY"><img src="https://i.imgur.com/XgIWavY.gif" title="source: imgur.com" /></a>

## Delegate Pattern

The [delegate pattern](https://developer.apple.com/library/archive/documentation/General/Conceptual/DevPedia-CocoaCore/Delegation.html) is a common pattern in iOS. It can be used to communicate events between multiple
view controllers, between view controllers and views, etc. If you've implemented a TableView, then you've used the delegate pattern when you implemented [UITableViewDataSource](https://developer.apple.com/documentation/uikit/uitableviewdatasource) and [UITableViewDelegate](https://developer.apple.com/documentation/uikit/uitableviewdelegate).

It can be really useful to create your own delegate. Doing so requires the following 4 steps:

1. Create a [protocol](https://guides.codepath.org/ios/Understanding-Swift#protocols) that has methods for each event:

    ```swift
    protocol ColorPickerDelegate: AnyObject {
        func colorPicker(_ picker: ColorPickerViewController, didPickColor color: UIColor?)
    }
    ```
2. In the source class, create a property to hold a reference to the listener.

    ```swift
    class ColorPickerViewController: UIViewController {
        weak var delegate: ColorPickerDelegate?

        // ... Rest of class ...
    }
    ```
3. In the source class, call the appropriate delegate method when an event occurs.

    ```swift
    class ColorPickerViewController: UIViewController {

        weak var delegate: ColorPickerDelegate?

        @IBOutlet weak var colorsSegmentedControl: UISegmentedControl!

        let colors: [(String, UIColor)] = [("Cyan", .cyan), ("Magenta", .magenta), ("Yellow", .yellow)]
        var initialColor: UIColor?

        override func viewDidLoad() {
            super.viewDidLoad()

            // initialize segmented control and select the starting color if it is one of our segments
            colorsSegmentedControl.removeAllSegments()
            var selectedIndex = UISegmentedControl.noSegment

            for (index, color) in colors.enumerated() {
                if color.1.isEqual(initialColor) {
                    selectedIndex = index
                }
                colorsSegmentedControl.insertSegment(withTitle: color.0, at: index, animated: false)
            }
            colorsSegmentedControl.selectedSegmentIndex = selectedIndex
        }

        func colorFromSelection() -> UIColor? {
            let selectedIndex = colorsSegmentedControl.selectedSegmentIndex
            if selectedIndex != UISegmentedControl.noSegment {
                return colors[selectedIndex].1
            }
            return nil
        }

        @IBAction func doneButtonTapped(_ sender: Any) {
            delegate?.colorPicker(self, didPickColor: colorFromSelection())
        }
    }
    ```
4. In the listening class, implement the protocol.

    ```swift
    class ViewController: UIViewController, ColorPickerDelegate {
        @IBAction func openColorPickerTapped(_ sender: Any) {
            let storyboard = UIStoryboard(name: "Main", bundle: nil)
            guard let colorPickerVC = storyboard.instantiateViewController(withIdentifier: "ColorPicker") as? ColorPickerViewController else { return }
            colorPickerVC.delegate = self
            present(colorPickerVC, animated: true, completion: nil)
        }

        func colorPicker(_ picker: ColorPickerViewController, didPickColor color: UIColor?) {
            if let selectedColor = color {
                view.backgroundColor = selectedColor
            }
            dismiss(animated: true, completion: nil)
        }
    }
    ```

## Passing blocks

[Closures in Swift][swiftclosures] and [blocks in
Objective-C][objectivecblocks] are first class concepts.  This means
that you can pass closures as parameters and assign them to variables to
be executed later.  These concepts allow you to implement a basic
callback mechanism that can be used to propagate and pass on the
responsibility of handling an event.

[swiftclosures]: https://docs.swift.org/swift-book/documentation/the-swift-programming-language/closures/
[objectivecblocks]: https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/ProgrammingWithObjectiveC/WorkingwithBlocks/WorkingwithBlocks.html

Passing blocks is common in iOS frameworks and libraries where a single
callback (as opposed to a protocol containing many methods used with
delegates) is required.  It also provides the advantage of being able to
define the closure inline so that it [closes over][closurewikipedia] the
current environment and hence you will have access to any variables that
are currently in scope.

An example of an iOS library that uses blocks is
[`URLSession`](https://developer.apple.com/documentation/foundation/urlsession).  Its
data-task convenience methods take a completion handler that is invoked
asynchronously when the network request finishes.  Another example is the
[`NotificationCenter.addObserver(forName:object:queue:using:)`][notificationaddobserverforname]
method, the block-based alternative to the observer registration shown
[below](#broadcasting-messages-with-notificationcenter).

[closurewikipedia]: https://en.wikipedia.org/wiki/Closure_%28computer_programming%29
[notificationaddobserverforname]: https://developer.apple.com/documentation/foundation/notificationcenter/addobserver(forname:object:queue:using:)

One downside to using blocks is that it may be difficult to get
the type definitions correct for complicated closures having optionals,
collection types, or other closures as parameters or return values.

We can see block callbacks in action continuing with our [running
example](#basic-example).  We still have our `ViewController`
instantiate and configure the `ColorPickerViewController`.  The
`ColorPickerViewController` now has a `doneHandler` which we set to be a
block that calls our method `didPickColor`.  We present the
`ColorPickerViewController` to the user after finishing our
configuration.

As before, the method `didPickColor` updates our background color and
dismisses the `ColorPickerViewController`.

```swift
class ViewController: UIViewController {
    @IBAction func openColorPickerTapped(_ sender: Any) {
        let storyboard = UIStoryboard(name: "Main", bundle: nil)
        guard let colorPickerVC = storyboard.instantiateViewController(withIdentifier: "ColorPicker") as? ColorPickerViewController else { return }
        colorPickerVC.doneHandler = { [weak self] color in
            self?.didPickColor(color)
        }

        present(colorPickerVC, animated: true, completion: nil)
    }

    func didPickColor(_ color: UIColor?) {
        if let selectedColor = color {
            view.backgroundColor = selectedColor
        }
        dismiss(animated: true, completion: nil)
    }
}
```

In `ColorPickerViewController` we propagate the action of the user
clicking on the "Done" button to `ViewController` by executing the
`doneHandler` that was set.

```swift
class ColorPickerViewController: UIViewController {
    @IBOutlet weak var colorsSegmentedControl: UISegmentedControl!

    let colors: [(String, UIColor)] = [("Cyan", .cyan), ("Magenta", .magenta), ("Yellow", .yellow)]
    var initialColor: UIColor?
    var doneHandler: ((UIColor?) -> Void)?

    override func viewDidLoad() {
        super.viewDidLoad()

        // initialize segmented control and select the starting color if it is one of our segments
        colorsSegmentedControl.removeAllSegments()
        var selectedIndex = UISegmentedControl.noSegment

        for (index, color) in colors.enumerated() {
            if color.1.isEqual(initialColor) {
                selectedIndex = index
            }
            colorsSegmentedControl.insertSegment(withTitle: color.0, at: index, animated: false)
        }
        colorsSegmentedControl.selectedSegmentIndex = selectedIndex
    }

    func colorFromSelection() -> UIColor? {
        let selectedIndex = colorsSegmentedControl.selectedSegmentIndex
        if selectedIndex != UISegmentedControl.noSegment {
            return colors[selectedIndex].1
        }
        return nil
    }

    @IBAction func doneButtonTapped(_ sender: Any) {
        doneHandler?(colorFromSelection())
    }
}
```

## The target-action pattern

Another construct used to propagate events in iOS is the
[target-action][targetaction] pattern.  This is an older Objective-C
pattern that allows a class to register a method (_action_ or
_selector_) to be executed on some object (_target_) at some point
later.  This pattern is used throughout many iOS libraries for example
the following code tells the `button` to call `self.onButtonTap()` when
it is tapped.

This pattern is pretty much the same as creating an `@IBAction`
from the interface builder in Xcode; however, this is done in code. 
It's used when you have to dynamically create view objects in code 
and add actions to it based on control events.

In the following example, you're creating a button dynamically in
code.

```swift
class CodePathViewController: UIViewController {

    override func viewDidLoad() {
        super.viewDidLoad()

        let button = UIButton()
        button.addTarget(self, action: #selector(onButtonTap), for: .touchUpInside)
        button.frame = CGRect(x: 0, y: 0, width: 300, height: 500)

        //Add button to the view
        self.view.addSubview(button)
    }

    @objc func onButtonTap() {
        print("Button Tapped!")
    }
}
```

Let's take a look at the parameters of `addTarget` method:
* target - (**Who to tell**) The target parameter is the object that is going to respond to the control event.
           In this case, the event is `.touchUpInside` (Tap). Usually, the target is the
           object of the ViewController class in which the button was created.
           In the example, we reference the object of the ViewController class with the
           keyword `self`. 

* action - (**What to tell them**) The action parameter is simply the name of the method that needs to be invoked in
           the target object.

* for - (**When to tell them**) This is where you pass the type of event for your button.
        Here's a list of [events][events] you can use for UIButton.

To simplify, in the above example, we let the button know that it has to call the instance
method `onButtonTap` of the class `CodePathViewController` when it is tapped.

One downside is that it is not easy to use the target-action pattern to invoke methods 
that require two or more parameters.

[targetaction]: https://developer.apple.com/library/archive/documentation/General/Conceptual/Devpedia-CocoaApp/TargetAction.html
[events]: https://developer.apple.com/documentation/uikit/uicontrol/event

## Broadcasting messages with `NotificationCenter`
Finally, iOS provides a mechanism for implementing a basic
subscribe/publish message queue via [notification
centers][notificationcenters].  The basic usage is

1. Define an identifier to name this particular type of notification.
   The modern Swift convention is to declare it as a static property on
   an extension of `Notification.Name`.
2. Subscribe to this kind of notification by adding an observer to a
   notification center for notifications with the given name.  You can
instantiate new notification centers, but it is common to use
`NotificationCenter.default`.
3. Publish notifications to the notification center.  You might include
   additional data in a `userInfo` dictionary.

[notificationcenters]: https://developer.apple.com/documentation/foundation/notificationcenter

The `NotificationCenter` API is normally used to handle app-wide
events that may be relevant to multiple interested&mdash;possibly
unrelated&mdash;view controllers (e.g. the logged in state of a user).
It is not normally used to pass information between two specific view
controllers.  Nevertheless, we can adapt it to our [running
example](#basic-example) as follows.

We define `colorPickerDidPickColor` as a static property on an
extension of `Notification.Name`.  It is the name for notifications
from our `ColorPickerViewController`.

In `ViewController`, we register an observer for notifications with
this name in `viewDidLoad` (so we only subscribe once, not on every
button tap) by calling
[`addObserver(_:selector:name:object:)`][notificationaddobserverselector].
The notification center calls the `@objc` method named by the selector,
which must take exactly one argument: the notification.  A notification
center delivers each notification on the thread that posted it, and
`ColorPickerViewController` posts from its "Done" button action on the
main thread, so the handler can update the UI directly.  Apps that
target iOS 9 or later don't need to remove an observer registered this
way.  In the handler, we extract the selected color from the `userInfo`
dictionary and call `didPickColor`.  The `didPickColor` method sets the
background color and dismisses the `ColorPickerViewController`.

```swift
class ViewController: UIViewController {

    override func viewDidLoad() {
        super.viewDidLoad()

        NotificationCenter.default.addObserver(
            self,
            selector: #selector(handleColorPicked(_:)),
            name: .colorPickerDidPickColor,
            object: nil
        )
    }

    @objc func handleColorPicked(_ notification: Notification) {
        let selectedColor = notification.userInfo?[ColorPickerSelectedColorKey] as? UIColor
        didPickColor(selectedColor)
    }

    @IBAction func openColorPickerTapped(_ sender: Any) {
        let storyboard = UIStoryboard(name: "Main", bundle: nil)
        guard let colorPickerVC = storyboard.instantiateViewController(withIdentifier: "ColorPicker") as? ColorPickerViewController else { return }
        colorPickerVC.initialColor = view.backgroundColor

        present(colorPickerVC, animated: true, completion: nil)
    }

    func didPickColor(_ color: UIColor?) {
        if let selectedColor = color {
            view.backgroundColor = selectedColor
        }
        dismiss(animated: true, completion: nil)
    }
}
```

In `ColorPickerViewController`, when the "Done" button is tapped we
construct a `userInfo` dictionary containing the currently selected
color.  Then we fire a notification with the name
`.colorPickerDidPickColor` to let all subscribers know that a color has
been picked by the user.

```swift
extension Notification.Name {
    static let colorPickerDidPickColor = Notification.Name("com.codepath.ColorPickerViewController.didPickColor")
}

let ColorPickerSelectedColorKey = "com.codepath.ColorPickerViewController.selectedColor"

class ColorPickerViewController: UIViewController {
    @IBOutlet weak var colorsSegmentedControl: UISegmentedControl!

    let colors: [(String, UIColor)] = [("Cyan", .cyan), ("Magenta", .magenta), ("Yellow", .yellow)]
    var initialColor: UIColor?

    override func viewDidLoad() {
        super.viewDidLoad()

        // initialize segmented control and select the starting color if it is one of our segments
        colorsSegmentedControl.removeAllSegments()
        var selectedIndex = UISegmentedControl.noSegment

        for (index, color) in colors.enumerated() {
            if color.1.isEqual(initialColor) {
                selectedIndex = index
            }
            colorsSegmentedControl.insertSegment(withTitle: color.0, at: index, animated: false)
        }
        colorsSegmentedControl.selectedSegmentIndex = selectedIndex
    }

    func colorFromSelection() -> UIColor? {
        let selectedIndex = colorsSegmentedControl.selectedSegmentIndex
        if selectedIndex != UISegmentedControl.noSegment {
            return colors[selectedIndex].1
        }
        return nil
    }

    @IBAction func doneButtonTapped(_ sender: Any) {
        var selectionInfo: [String: Any] = [:]
        if let selectedColor = colorFromSelection() {
            selectionInfo[ColorPickerSelectedColorKey] = selectedColor
        }
        NotificationCenter.default.post(name: .colorPickerDidPickColor, object: self, userInfo: selectionInfo)
    }
}
```

> **Note:** The block-based alternative,
> [`addObserver(forName:object:queue:using:)`][notificationaddobserverforname],
> returns an observer token that the notification center holds until you
> pass it to `removeObserver(_:)`, so you have to keep the token and
> remove it yourself.  Its block is declared `@escaping @Sendable` and
> isn't isolated to the main actor, while `UIViewController` is
> `@MainActor`.  Under Swift 6 strict concurrency checking, the block
> can't synchronously call the view controller's main-actor-isolated
> methods.  If you register
> with `queue: .main`, wrap those calls in
> [`MainActor.assumeIsolated { ... }`](https://developer.apple.com/documentation/swift/mainactor/assumeisolated(_:file:line:)),
> which checks at run time that the code is running on the main actor.

[notificationaddobserverselector]: https://developer.apple.com/documentation/foundation/notificationcenter/addobserver(_:selector:name:object:)
