_Updated with iOS 27, Xcode 27 and Swift 6.4_

## Overview

In a typical iOS project you will create one view controller for each "screen" in your application.  This means you need a way to coordinate the interaction of these view controllers and the presentation of their associated views.

In this lesson we will show you how to
- Take the user to another screen (view controllers) within your application
- Pass data between view controllers
- Create a navigation flow with or without a storyboard

<a href="https://imgur.com/7STmvxL"><img src="https://i.imgur.com/7STmvxL.gif" title="source: imgur.com" /></a>

## Navigation Controller

A common way to manage a group of view controllers that are associated
with a hierarchy of content is to use a
[`UINavigationController`][navigationcontroller].  Navigation
controllers maintain a [stack] of view controllers that are pushed onto and
popped off of the top of the stack as the user browses through the
hierarchy.  Their behavior is somewhat similar to that of a web
browser's history and "back button" functionality.

The navigation controller is one example of a built-in UIKit [container
view controller][containervc].  An in-depth guide by Apple covering
navigation controllers and all other built-in container view controllers
can be found [here][uikitcontainers].

[stack]: https://en.wikipedia.org/wiki/Stack_%28abstract_data_type%29
[containervc]: https://developer.apple.com/library/archive/featuredarticles/ViewControllerPGforiPhoneOS/ImplementingaContainerViewController.html
[navigationcontroller]: https://developer.apple.com/documentation/uikit/uinavigationcontroller
[uikitcontainers]: https://developer.apple.com/library/archive/documentation/WindowsViews/Conceptual/ViewControllerCatalog/Introduction.html#//apple_ref/doc/uid/TP40011313-CH1-SW1

## Basic use of the navigation controller

This guide covers the most common use cases for navigation controllers
and how to pass data between view controllers managed by a navigation
controller.  To demonstrate this functionality, we will build a demo
application that presents the user with a table of names.  When the user
selects a name in the table we will show a detail view controller that
allows the user to edit the name.

The process for using navigation controllers in storyboard applications
is actually quite different from when using them programmatically since the
concept of a _segue_ does not exist outside the storyboard.  We'll
create the example first with storyboards.  Then we'll show how the same
example would be built without using storyboards.

### Using navigation controllers in storyboards

First we'll set up our table to show the list of names.  Starting with
the Xcode `App` template.  We add a table view to
the initial view controller that Xcode has generated and add a single prototype cell that just uses the built-in `UITableViewCell`
class.  We hook up our Table View's `dataSource` property to finish the
initial setup.  If you are unfamiliar with table views please refer to 
the [[table view guide|Table View Guide]].

<img src="https://github.com/codepath/ios_guides/assets/74223402/98977446-de46-4189-8fd6-ec1f796c35de">

```swift
import UIKit

class ViewController: UIViewController, UITableViewDataSource {

    let names = ["Brent Berg", "Cody Preston", "Kareem Dixon", "Xander Clark",
        "Francis Frederick", "Carson Hopkins", "Anthony Nguyen", "Dean Franklin",
        "Jeremy Davenport", "Rigel Bradford", "John Ball", "Zachery Norman",
        "Valentine Lindsey", "Slade Thornton", "Jelani Dickson", "Vance Hurley",
        "Wayne Ellison", "Kasimir Mueller", "Emery Pruitt", "Lucius Lawrence",
        "Kenneth Mendez"]

    @IBOutlet weak var tableView: UITableView!

    override func viewDidLoad() {
        super.viewDidLoad()
        tableView.dataSource = self
    }

    func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
        return names.count
    }

    func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        let cell = tableView.dequeueReusableCell(withIdentifier: "NameCell", for: indexPath)
        cell.textLabel?.text = names[indexPath.row]
        return cell
    }
}

```

> **Note:** As of the iOS 27 SDK, `UITableViewCell`'s built-in
> [`textLabel`](https://developer.apple.com/documentation/uikit/uitableviewcell/textlabel)
> property (along with `detailTextLabel` and `imageView`) is deprecated. On
> iOS 14 and later, the replacement is a
> [list content configuration](https://developer.apple.com/documentation/uikit/uilistcontentconfiguration-swift.struct):
>
> ```swift
> var content = cell.defaultContentConfiguration()
> content.text = names[indexPath.row]
> cell.contentConfiguration = content
> ```

<img width=250 src="https://github.com/codepath/ios_guides/assets/74223402/50c0c811-edc9-4d9d-9d4b-8a848d40b3b9">

#### Adding the navigation controller and setting the root view controller

Next we'll need to add a navigation controller.  When we instantiate a
navigation controller, we must also set its [_root view
controller_][rootvc].  This is the first view controller that will be
shown when the navigation controller is loaded.  Think of it as the
"home page" in our web browser analogy.

One way to add a navigation controller is by dragging a `Navigation
Controller` from the object library into our storyboard.  You'll notice
that if you do this, Xcode will automatically create a separate view
controller to act as the root view controller.  We'll want to set the
root view controller to the one with our table and delete the other one.
This can be done by control dragging from the navigation controller to
our view controller and selecting the `root view controller`
Relationship Segue.  If you haven't worked with segues before, a segue
(pronounced "seg-way") is a storyboard's representation of a
relationship or transition between different view controllers.  We'll
also need to set the _initial view controller_ to the navigation
controller by dragging the arrow that was pointing to the view
controller with our table.

<img src="https://github.com/codepath/ios_guides/assets/74223402/7b803dce-44b1-4c75-8a6a-05c1158c14c8">

In most cases if we have a view controller already set up that we want
to act as our root view controller, we can accomplish all the above
steps simply by selecting the menu item `Editor -> Embed In ->
Navigation Controller`.  Running the app, we can see our navigation
controller's translucent grey navigation bar (or a gap of space above the first name in the list) at the top of the screen.

<img width=250 src="https://github.com/codepath/ios_guides/assets/74223402/b80ce889-ada1-4fde-9717-cee4bcf5d391">

[rootvc]: https://developer.apple.com/documentation/uikit/uinavigationcontroller/init(rootviewcontroller:)

#### Pushing a view controller onto the navigation stack
We'll need to create another view controller class to display and allow
the user to edit an individual name.  We do this by dragging another
view controller from the Object Library onto our storyboard.  We add two
text fields to this view controller to store the first and last parts of
the name the user will be editing.  We create a new subclass of
`UIViewController` called `NameController` and set the new view
controller's `Custom Class` property to be `NameController` in our
storyboard.  Once the custom class is set, we can go ahead and create
outlets in our `NameController` class corresponding to the two text
fields. **Note**: we recommend pressing Enter or Tab after entering
the class value since Xcode may not apply the change if you navigate
out of the text field otherwise.

<img src="https://github.com/codepath/ios_guides/assets/74223402/5c53221b-6138-4c8c-8dcd-4da2ec483ca5">

```swift
import UIKit

class NameController: UIViewController {

    @IBOutlet weak var firstNameTextField: UITextField!
    @IBOutlet weak var lastNameTextField: UITextField!
}
```

When the user selects a name by tapping on a row in the table, we want to
display the `NameController` by pushing it onto the navigation stack.
This can be done by control-dragging from the prototype cell to our name
controller and selecting `show` under `Selection Segue`.  Once this is
done, notice how our name controller now also shows the grey navigation
bar to indicate that it will be shown as part of the navigation stack.

<img src="https://github.com/codepath/ios_guides/assets/74223402/77912b1f-f87e-4198-a5f2-70f04f642290">

It is important that we select the `show` segue since this corresponds
to the navigation controller pushing a new view controller onto the
stack.  The other segues correspond to other ways of transitioning to a
new view controller including presenting it modally.

Since we initiated our control-drag from the prototype cell, the
`Selection Segue` group was available.  Selecting a segue under this
group means "respond to the selection event with this transition." Other
events could be available depending on the control that initiates the segue.
For example control-dragging from a button will show possible `Action
Segues`.  Running our application right now shows the following.

<img src="https://github.com/codepath/ios_guides/assets/74223402/af1b3ca6-779a-4c36-8a2e-cceffb537c57">

#### Configuring a view controller before it is pushed
You'll notice at least one problem immediately with the current behavior:
the name we selected is not populated in first and last name fields of
our `NameController`.  We'll need to configure the name controller
before it gets displayed on the screen.  We do this by first providing
an identifier to our selection segue.  Next we write some code in our
_root view controller_'s [`prepare(for:sender:)`][prepareforsegue] method to
respond should a segue with this identifier be triggered.

[prepareforsegue]: https://developer.apple.com/documentation/uikit/uiviewcontroller/prepare(for:sender:)

We give the segue an identifier by selecting the storyboard and using
the Attributes Inspector.  Notice that our prototype cell is also
highlighted to indicate that segue will be triggered by selecting a cell.

<img src="https://github.com/codepath/ios_guides/assets/74223402/ffa04866-6728-441d-8e7c-fc58d239611b">

In our root view controller's `prepare(for:sender:)` method, we check to see
if the segue that was triggered matches the identifier we gave our segue
in the storyboard.  If it does we know that the segue was triggered in
response to a user selecting a cell, and thus the `sender` parameter will
be the cell.  If for example the segue had been triggered by a button
tap, the `sender` would be the button.

The `segue` parameter of `prepare(for:sender:)` gives us access to the
`destination` view controller so that we can configure the new view
controller before it is displayed.  In this case we know that for this
particular segue the `destination` will be a
`NameController`.  We'll have to update our `NameController` to have the
ability to set the name and have it displayed properly when the view is
loaded.  Finally, we also deselect the row since we won't want it to be
selected once we go back from the name controller.


```swift
class ViewController: UIViewController, UITableViewDataSource {
    ...
    override func prepare(for segue: UIStoryboardSegue, sender: Any?) {
        if segue.identifier == "showNameControllerSegue" {
            guard let cell = sender as? UITableViewCell,
                  let indexPath = tableView.indexPath(for: cell),
                  let nameController = segue.destination as? NameController else {
                return
            }
            nameController.fullName = names[indexPath.row]
            tableView.deselectRow(at: indexPath, animated: true)
        }
    }
 }
```

```swift
class NameController: UIViewController {
    @IBOutlet weak var firstNameTextField: UITextField!
    @IBOutlet weak var lastNameTextField: UITextField!

    var fullName: String?

    override func viewDidLoad() {
        super.viewDidLoad()
        if let fullName = self.fullName {
            let firstLast = fullName.components(separatedBy: " ")
            firstNameTextField.text = firstLast[0]
            lastNameTextField.text = firstLast[1]
        }
    }
}

```

<img src="https://github.com/codepath/ios_guides/assets/74223402/a5fd99af-c341-4f8f-8076-262445bf5d49">

#### Unwind segues and passing information back up the hierarchy
Next we'll need a way for the user to save any changes to a name back to
our table.  We'll do this by making use of an _unwind segue_.  An unwind
segue is a way for a view controller to respond to an event by
navigating back to the view controller that caused it to be loaded.  In
the context of navigation controllers, this means the view
controller that is one below the current view controller on the
navigation stack. You can read more on Apple Developer about [Dismissing a view controller with an unwind segue](https://developer.apple.com/documentation/uikit/dismissing-a-view-controller-with-an-unwind-segue) and [Using Unwind Segues](https://developer.apple.com/library/archive/technotes/tn2298/_index.html).

First off, we'll need a way for the user to indicate they want to save
the change.  We can add a button to the right side of the navigation bar
in our name controller by dragging a `Navigation Item` and then a `Bar
Button Item` from the Object Library.

<img src="https://github.com/codepath/ios_guides/assets/74223402/64762b1d-957a-4e07-86c5-3ac04f39c358">

To implement an unwind segue we create an `@IBAction` method in the view
controller that will be _unwound to_ taking a single `UIStoryboardSegue`
parameter.  In our case this means we added the below `saveName` method
to our _root view controller_.


```swift
class ViewController: UIViewController, UITableViewDataSource {
    ...
    override func prepare(for segue: UIStoryboardSegue, sender: Any?) {
        if segue.identifier == "showNameControllerSegue" {
            guard let cell = sender as? UITableViewCell,
                  let indexPath = tableView.indexPath(for: cell),
                  let nameController = segue.destination as? NameController else {
                return
            }
            nameController.fullName = names[indexPath.row]
            tableView.deselectRow(at: indexPath, animated: true)
        }
    }

    @IBAction func saveName(segue: UIStoryboardSegue) {
        // add logic here to handle a transition back from the
        // name controller resulting from a user tapping on Save
    }
}
```

Next, we'll add an unwind segue by control-dragging our `Save Name` scene icon to the `Exit` icon, and selecting the `saveName:` @IBAction we just created. Afterwards we'll have to hook up our `Save` button to this segue by control-dragging from the button to the `Exit` outlet and selecting the same `@IBAction` we just created. The `Exit` outlet is the red exit door that appears above your active view controller in the storyboard.

<img src="https://github.com/codepath/ios_guides/assets/74223402/400e1d42-3a9d-412a-a19e-40347eb72923">

Finally we'll need to write the code in our root view controller to
handle updating the name once the `saveName` method is called.

```swift
class ViewController: UIViewController, UITableViewDataSource {

    var names = ["Brent Berg", "Cody Preston", "Kareem Dixon", "Xander Clark",
        "Francis Frederick", "Carson Hopkins", "Anthony Nguyen", "Dean Franklin",
        "Jeremy Davenport", "Rigel Bradford", "John Ball", "Zachery Norman",
        "Valentine Lindsey", "Slade Thornton", "Jelani Dickson", "Vance Hurley",
        "Wayne Ellison", "Kasimir Mueller", "Emery Pruitt", "Lucius Lawrence",
        "Kenneth Mendez"]

    var selectedIndexPath: IndexPath?

    @IBOutlet weak var tableView: UITableView!

    ...

    override func prepare(for segue: UIStoryboardSegue, sender: Any?) {
        if segue.identifier == "showNameControllerSegue" {
            guard let cell = sender as? UITableViewCell,
                  let indexPath = tableView.indexPath(for: cell),
                  let namesController = segue.destination as? NameController else {
                return
            }
            namesController.fullName = names[indexPath.row]
            tableView.deselectRow(at: indexPath, animated: true)
            selectedIndexPath = indexPath
        }
    }

    @IBAction func saveName(segue: UIStoryboardSegue) {
        guard let nameController = segue.source as? NameController else { return }
        let name = (nameController.firstNameTextField.text ?? "") + " " + (nameController.lastNameTextField.text ?? "")

        if let indexPath = selectedIndexPath {
            names[indexPath.row] = name
            tableView.reloadRows(at: [indexPath], with: .automatic)
            selectedIndexPath = nil
        }
    }
}
```

Notice that we were able to obtain a reference to the name controller in
`saveName` by using `segue.source`.  This makes sense
because the name controller is the source of the _unwind segue_, whereas
the destination controller is the root view controller.  The other thing
to note is that we had to maintain an additional state variable
`selectedIndexPath` to help us remember which name it was we were
editing.  Putting everything together we get the following
functionality:

<img width=250 src="https://github.com/codepath/ios_guides/assets/74223402/516c63f2-1771-43d7-a315-f089d557df9a">

### Using navigation controllers without storyboards

We will now show how the same example would be built in a non-storyboard
application.  Conceptually, some of the steps will be the same.
However, since segues do not exist outside a storyboard, we will have to
set up more code ourselves to handle events and interface between view
controllers.

As above we'll first set up our table to show the list of names.  We'll
start again with the Xcode `App` template.  Xcode
will automatically create a `Main.storyboard` file and reference it from
the project's scene configuration.  We will go ahead and remove this
file and delete the reference to it — the `Storyboard Name`
(`UISceneStoryboardFile`) entry under `Application Scene Manifest` in
the `Info.plist`.

Without the storyboard, we'll have to set up our window and root view
controller manually.  Projects created with current versions of Xcode
use the
[scene-based lifecycle](https://developer.apple.com/documentation/uikit/specifying-the-scenes-your-app-supports),
and as of the iOS 27 SDK adopting it is mandatory — per the
[iOS & iPadOS 27 release notes](https://developer.apple.com/documentation/ios-ipados-release-notes/ios-ipados-27-release-notes),
apps built with the latest SDK must adopt the scene-based life cycle or
they fail to launch.  This means the window setup belongs in the
`SceneDelegate`'s `scene(_:willConnectTo:options:)` method, where we
create the window with
[`UIWindow(windowScene:)`](https://developer.apple.com/documentation/uikit/uiwindow/init(windowscene:)).
(You may still see older tutorials create a `UIWindow(frame:
UIScreen.main.bounds)` in the `AppDelegate` — besides the lifecycle
requirement, `UIScreen.main` is itself deprecated as of iOS 26.)
Apple's
[migration technote](https://developer.apple.com/documentation/technotes/tn3187-migrating-to-the-uikit-scene-based-life-cycle)
covers moving older projects onto scenes.  More on the `AppDelegate` can
be found in the [[basic application architecture guide|Application Architecture]].

```swift
import UIKit

class SceneDelegate: UIResponder, UIWindowSceneDelegate {

    var window: UIWindow?

    func scene(_ scene: UIScene, willConnectTo session: UISceneSession, options connectionOptions: UIScene.ConnectionOptions) {
        guard let windowScene = scene as? UIWindowScene else { return }
        window = UIWindow(windowScene: windowScene)
        window?.rootViewController = ViewController()
        window?.makeKeyAndVisible()
    }
    ...
}
```
Notice that we made use of the main `ViewController` class that Xcode
generated for us.  Now we can add our table of names to this view
controller.  We do everything programmatically here, but we could have
just as easily set up a separate `.xib` file for this view controller.
If you are unfamiliar with table views please refer to
the [[table view guide|Table View Guide]].


```swift
import UIKit

class ViewController: UIViewController, UITableViewDataSource {
    let names = ["Brent Berg", "Cody Preston", "Kareem Dixon", "Xander Clark",
        "Francis Frederick", "Carson Hopkins", "Anthony Nguyen", "Dean Franklin",
        "Jeremy Davenport", "Rigel Bradford", "John Ball", "Zachery Norman",
        "Valentine Lindsey", "Slade Thornton", "Jelani Dickson", "Vance Hurley",
        "Wayne Ellison", "Kasimir Mueller", "Emery Pruitt", "Lucius Lawrence",
        "Kenneth Mendez"]

    var tableView: UITableView!

    override func viewDidLoad() {
        super.viewDidLoad()
        tableView = UITableView(frame: view.frame)
        tableView.dataSource = self
        tableView.register(UITableViewCell.self, forCellReuseIdentifier: "NameCell")
        view.addSubview(tableView)
    }

    func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
        return names.count
    }

    func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        let cell = tableView.dequeueReusableCell(withIdentifier: "NameCell", for: indexPath)
        cell.textLabel?.text = names[indexPath.row]
        return cell
    }
}
```

> **Note:** As with the storyboard example above, `textLabel` is
> deprecated as of the iOS 27 SDK — on iOS 14 and later, prefer
> configuring the cell with `defaultContentConfiguration()` as shown
> in the earlier note.

Running the app at this point gives us:

<a href="https://imgur.com/OuawCqi"><img src="https://i.imgur.com/OuawCqil.png" title="source: imgur.com" /></a>

#### Adding the navigation controller and setting its root view controller
Next we'll need to add a navigation controller and set its [_root view
controller_][rootvc]&mdash;the first view controller that will be shown
when the navigation controller is loaded&mdash;to be our main view
controller with the table.

We can do this all in code by simply instantiating a
`UINavigationController` and setting its properties.  Since we want the
navigation controller to be the first view controller shown when the app is
loaded, we can do this in our `SceneDelegate`'s
`scene(_:willConnectTo:options:)` method where we also set the
_window_'s root view controller to be the navigation
controller.

```swift
class SceneDelegate: UIResponder, UIWindowSceneDelegate {

    var window: UIWindow?

    func scene(_ scene: UIScene, willConnectTo session: UISceneSession, options connectionOptions: UIScene.ConnectionOptions) {
        guard let windowScene = scene as? UIWindowScene else { return }
        window = UIWindow(windowScene: windowScene)
        let mainVC = ViewController()
        let navigationVC = UINavigationController(rootViewController: mainVC)
        window?.rootViewController = navigationVC
        window?.makeKeyAndVisible()
    }
    ...
}
```

Running the application at this point will show the same table with a
grey navigation bar at the top.

<a href="https://imgur.com/5WtqwmM"><img src="https://i.imgur.com/5WtqwmMl.png" title="source: imgur.com" /></a>

#### Initializing and pushing a view controller onto the stack
As in our storyboard example, we'll need to create another view
controller class to display and allow the user to edit an individual
name.  Instead of laying out our view programmatically as we did in the
main `ViewController` class, we'll create new class `NameController` and
associated `.xib` by selecting `File -> New -> File... -> iOS -> Source
-> Cocoa Touch Class`.  Be sure to tick the `Also create XIB file` checkbox.

<a href="https://imgur.com/2LNtYpi"><img src="https://i.imgur.com/2LNtYpi.png" title="source: imgur.com" /></a>

_NB: Most of the time you'll want to be consistent and use only one
method of laying out your views (programmatic, separate `.xib`s, or have
your app entirely within storyboards).  Here we use both `.xib` and
programmatic layout to emphasize the point that anything outside a
storyboard cannot use segues and thus must programmatically manipulate
the navigation view controller._

We can now open up `NameController.xib` in Interface Builder. As before,
we'll add two text fields to this view controller to store the first and
last parts of the name the user will be editing. Using the Assistant
Editor (tuxedo) view we also create outlets in our `NameController`
class corresponding to the two text fields by controlling dragging the
fields into the code view.

<a href="https://imgur.com/bEH8mLO"><img src="https://i.imgur.com/bEH8mLO.gif" title="source: imgur.com" /></a>

We'll go ahead and add the code that will allow us to configure the
`NameController` with the `fullName` that it will display when
loaded.

```swift
import UIKit

class NameController: UIViewController {

    @IBOutlet weak var lastNameTextField: UITextField!
    @IBOutlet weak var firstNameTextField: UITextField!

    var fullName: String?

    override func viewDidLoad() {
        super.viewDidLoad()
        if let fullName = self.fullName {
            let firstLast = fullName.components(separatedBy: " ")
            firstNameTextField.text = firstLast[0]
            lastNameTextField.text = firstLast[1]
        }
    }
}
```

Remember that we want to show the `NameController` and add it to the
navigation stack when the user selects a name in our main
`ViewController` containing the table of names.  By having our main
`ViewController` implement the `UITableViewDelegate` protocol we have a
convenient hook to respond to the row selection event by implementing the
[`tableView(_:didSelectRowAt:)`][didselectrow] method.  Again, you should
refer to the [[table view guide|Table View Guide]] if you are unfamiliar with this aspect of
table views.

[didselectrow]: https://developer.apple.com/documentation/uikit/uitableviewdelegate/tableview(_:didselectrowat:)

```swift
class ViewController: UIViewController, UITableViewDataSource, UITableViewDelegate {
    ...

    override func viewDidLoad() {
        super.viewDidLoad()
        tableView = UITableView(frame: view.frame)
        tableView.dataSource = self
        tableView.delegate = self
        tableView.register(UITableViewCell.self, forCellReuseIdentifier: "NameCell")
        view.addSubview(tableView)
    }

    ...

    func tableView(_ tableView: UITableView, didSelectRowAt indexPath: IndexPath) {
        let nameVC = NameController()
        nameVC.fullName = names[indexPath.row]

        tableView.deselectRow(at: indexPath, animated: true)
        self.navigationController?.pushViewController(nameVC, animated: true)
    }
}
```

Notice that we are able to obtain a reference to the navigation
controller via `self.navigationController`.  This is set automatically
for us by UIKit when any view controller comes onto the navigation
stack.  In this case, it happened when we set this view controller as
our navigation controller's root view controller in the `SceneDelegate`
above.

We push `nameVC` onto the navigation stack and display it as the top
view controller with `pushViewController`.  After this call is made, the
`nameVC.navigationController` property will also be automatically set to
the same navigation controller.

_NB: Technically in Swift, prefixing a property with `self.` is not
required and is specifically recommended against by both
[GitHub's][githubstyleguide] and [Kodeco's (formerly Ray
Wenderlich)][raywenderlichstyleguide] style guides.  We include it here
to emphasize that this is a built-in property on the view controller._

[githubstyleguide]: https://github.com/github/swift-style-guide#only-explicitly-refer-to-self-when-required
[raywenderlichstyleguide]: https://github.com/kodecocodes/swift-style-guide#use-of-self

#### Passing information back up the stack with a delegate

We still need to implement the ability to save changes to a name in
`NameController` back to the table view in the main `ViewController`.
Since there's no such thing as an _unwind segue_ without a storyboard,
we'll have to implement our own mechanism for sending the new name back
to the main `ViewController`.

The typical pattern to accomplish this in iOS programmatically is to use a
[delegate][delegatepattern].  What this means in this case is that the
`NameController` needs to keep a reference to the main `ViewController`
so that it can inform the main `ViewController` when the user has saved
changes to a name and what the new name is.

[delegatepattern]: https://developer.apple.com/library/archive/documentation/General/Conceptual/DevPedia-CocoaCore/Delegation.html

However, since we defined our `NameController` outside of a storyboard,
there is no way in general, to tell what view controller has
instantiated it and pushed it onto the navigation stack (if there is
even a navigation stack).  For example, later on, we might want to reuse
`NameController` to edit names in a different situation where we
instantiated it and presented it from a view controller class we haven't
even created at this time.

Thus maintaining a reference to something of type `ViewController` would
unnecessarily couple the `ViewController` and `NameController` classes.
To solve this problem we can introduce a protocol (sometimes called
interface in other programming environments) `NameControllerDelegate` to
represent something that is able to respond to events from
`NameController`.   We'll make our main `ViewController` implement
`NameControllerDelegate` similar to how it implemented
`UITableViewDelegate` in order to respond to events from the
`UITableView`.

Our `NameControllerDelegate` protocol defines a single method
`didSaveName` that will be called when the user has initiated a save
action in our `NameController`.  In order to call this method, we'll need
to keep a reference to the `delegate` in our `NameController`.

Lastly, we need to add a save button to our navigation bar and set its
action to call a method `saveButtonTapped` in our `NameController` that
will propagate the event to our `NameControllerDelegate`.

After putting everything together the code looks like this:

```swift
import UIKit

protocol NameControllerDelegate: AnyObject {
    func nameController(_ nameVC: NameController, didSaveName name: String)
}

class NameController: UIViewController {

    @IBOutlet weak var lastNameTextField: UITextField!
    @IBOutlet weak var firstNameTextField: UITextField!

    weak var delegate: NameControllerDelegate?
    var fullName: String?

    override func viewDidLoad() {
        super.viewDidLoad()
        self.navigationItem.rightBarButtonItem = UIBarButtonItem(title: "Save", style: .plain, target: self, action: #selector(NameController.saveButtonTapped))
        self.navigationItem.title = "Edit Name"

        if let fullName = self.fullName {
            let firstLast = fullName.components(separatedBy: " ")
            firstNameTextField.text = firstLast[0]
            lastNameTextField.text = firstLast[1]
        }
    }

    @objc func saveButtonTapped() {
        let name = (firstNameTextField.text ?? "") + " " + (lastNameTextField.text ?? "")
        delegate?.nameController(self, didSaveName: name)
    }
}
```

```swift
import UIKit

class ViewController: UIViewController, UITableViewDataSource, UITableViewDelegate, NameControllerDelegate {
    var names = ["Brent Berg", "Cody Preston", "Kareem Dixon", "Xander Clark",
        "Francis Frederick", "Carson Hopkins", "Anthony Nguyen", "Dean Franklin",
        "Jeremy Davenport", "Rigel Bradford", "John Ball", "Zachery Norman",
        "Valentine Lindsey", "Slade Thornton", "Jelani Dickson", "Vance Hurley",
        "Wayne Ellison", "Kasimir Mueller", "Emery Pruitt", "Lucius Lawrence",
        "Kenneth Mendez"]

    var tableView: UITableView!
    var selectedIndexPath: IndexPath?

    ...

    func tableView(_ tableView: UITableView, didSelectRowAt indexPath: IndexPath) {
        let nameVC = NameController()
        nameVC.fullName = names[indexPath.row]
        nameVC.delegate = self

        selectedIndexPath = indexPath
        tableView.deselectRow(at: indexPath, animated: true)
        self.navigationController?.pushViewController(nameVC, animated: true)
    }

    func nameController(_ nameVC: NameController, didSaveName name: String) {
        if let indexPath = selectedIndexPath {
            names[indexPath.row] = name
            tableView.reloadRows(at: [indexPath], with: .automatic)
        }
        self.navigationController?.popViewController(animated: true)
    }
}
```

<a href="https://imgur.com/t1krDPG"><img src="https://i.imgur.com/t1krDPG.gif" title="source: imgur.com" /></a>

There are quite a few things to note in the above code.

* We restrict that only class types (as opposed to structs) can
  implement our `NameControllerDelegate` protocol by including
`AnyObject` in the inherited protocols list after
the colon.  This is so we can declare our `delegate` property as a
`weak` reference (since structs cannot be weak references).  This point
is language specific to Swift.

* The reason we need our `delegate` property to be a `weak` reference is
  due to the fact that iOS manages (and frees) memory by using a
technique called [automatic reference counting][arc1] (ARC).  Since
delegates commonly refer back to objects that instantiated them (or
objects referred to by these objects), **we'll always want to declare
our delegate properties as `weak`** in order to avoid strong reference
cycles that lead to memory leaks.  An extensive discussion of ARC can be
found [here][arc2].

* The `navigationItem` property of `NameController` is used by the
  navigation controller to determine what to display in the
navigation bar when `NameController` is on top of the navigation stack.
This provides us with a convenient hook to customize the content of the
navigation bar.  More on this can be found below in discussion of
customizing the navigation bar's appearance
[below](#customizing-the-appearance-of-navigation-bar).

* When creating the `Save` button by instantiating a `UIBarButtonItem`
  we specified how to respond to the button being tapped with the
`target` and `action` parameters.  This is an example of [target-action
pattern][targetaction] (sometimes called target-selector).  This
invocation basically means "call the method identified by `action` on
the `target` object when the button is tapped".

_NB:  In Objective-C the `action` parameter has to be a
[`selector`][selector].  In Swift, you create a selector with the
`#selector` expression, which is why `saveButtonTapped` is marked
`@objc` — the method must be visible to the Objective-C runtime._

* As before in our storyboard example, we need to maintain an additional
  state variable `selectedIndexPath` so that when the delegate method
`didSaveName` is called, we can know which name to update.

* Notice that we set `nameVC.delegate = self` when configuring the
  `NameController` in `tableView(_:didSelectRowAt:)` since we implement
`NameControllerDelegate` in `ViewController`.  It is a common mistake
to forget to set the delegate.

* We deselect the row in `tableView(_:didSelectRowAt:)` since we won't want
  it to be selected once we go back from the `NameController`.

* We follow delegate method [naming conventions][namingconventions] by
  passing the delegating object (`NameController`) back as the first
argument in our `didSaveName` method.

* Without an _unwind segue_ we have to manually pop the top view
  controller in `didSaveName`.  When this method is called, this will be
the `NameController`.  Notice that we didn't have to set up this action
for the `Back` button due to a built-in behavior.

[arc1]: https://en.wikipedia.org/wiki/Automatic_Reference_Counting
[arc2]: https://docs.swift.org/swift-book/documentation/the-swift-programming-language/automaticreferencecounting/
[targetaction]: https://developer.apple.com/library/archive/documentation/General/Conceptual/Devpedia-CocoaApp/TargetAction.html
[selector]: https://developer.apple.com/library/archive/documentation/General/Conceptual/DevPedia-CocoaCore/Selector.html
[namingconventions]: https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/CodingGuidelines/Articles/NamingMethods.html#//apple_ref/doc/uid/20001282-1001803-BCIDAIJE

## Customizing the appearance of navigation bar
There are several ways to customize the appearance of the navigation bar
and control what items appear in it.

### Understanding navigation bars and navigation items
In order to know which object's properties we need to change to get the
desired appearance, we first need to understand a bit about how
navigation bars and navigation items work.

Each `UINavigationController` has a [`navigationBar`][navbarproperty] of
type [`UINavigationBar`][uinavigationbar].  Each `UIViewController` has
an associated [`navigationItem`][navitemproperty] of type
[`UINavigationItem`][uinavigationitem].

The navigation bar associated with a navigation controller maintains a
[stack of `UINavigationItems`][navitems] that is parallel to the
navigation stack of view controllers.  When a view controller is pushed
onto the navigation stack its `navigationItem` gets pushed onto the
navigation bar's stack of navigation items.

The [top][topitem] and [second from top][backitem] `UINavigationItems`
in the navigation bar's item stack are used to determine which
components are added to navigation bar.  Specifically the top navigation
item determines the title view and button(s) on the right hand side of
the nav bar.  It can also determine the button(s) on the left hand side
of the nav bar, but if no left-side button is set, the navigation bar
will use the _second from top navigation item_ in order to determine
what "Back" button to show.

In some rarer cases you may want to use a `UINavigationBar` without the
backing of a `UINavigationController`.  In these instances, you may have
to manually manage the `UINavigationBar`'s navigation item stack by
[pushing][pushnavitem]/[popping][popnavitem] navigation items in order
to achieve the appearance you want.

[navitems]: https://developer.apple.com/documentation/uikit/uinavigationbar/items
[topitem]: https://developer.apple.com/documentation/uikit/uinavigationbar/topitem
[backitem]: https://developer.apple.com/documentation/uikit/uinavigationbar/backitem
[navbarproperty]: https://developer.apple.com/documentation/uikit/uinavigationcontroller/navigationbar
[navitemproperty]: https://developer.apple.com/documentation/uikit/uiviewcontroller/navigationitem
[uinavigationbar]: https://developer.apple.com/documentation/uikit/uinavigationbar
[uinavigationitem]: https://developer.apple.com/documentation/uikit/uinavigationitem
[pushnavitem]: https://developer.apple.com/documentation/uikit/uinavigationbar/pushitem(_:animated:)
[popnavitem]: https://developer.apple.com/documentation/uikit/uinavigationbar/popitem(animated:)

### Customization inside a storyboard
When working in a project with storyboards, many of the things you might
want to change about a navigation bar's appearance can be edited in the
Attributes Inspector by selecting the navigation bar associated with
your navigation controller.

<a href="https://imgur.com/judIATc"><img src="https://i.imgur.com/judIATc.png" title="source: imgur.com" /></a>

The navigation item with your view controller can also be edited
directly in the storyboard.  For example, to add more buttons to the
navigation item, you can simply drag buttons from the Object Library as
we did in our storyboard example
[above](#unwind-segues-and-passing-information-back-up-the-hierarchy).
Note that a view controller's navigation item will not be an element
in your storyboard by default.  You must drag a navigation item from the
Object Library to your view controller (as we did in our storyboard
example above) in order to have access to it&mdash;although, embedding
your view controller in a navigation controller will automatically add
the navigation item.


### Navigation bar colors, background image, and text attributes
There are a [few properties][navbarproperites] that you can manipulate in
order to control the appearance of a navigation bar.  Since a navigation
controller is associated with a single navigation bar, __any change here
will be visible across all view controllers in a navigation controller's
stack.__  Apple has been changing the behavior of these properties
somewhat frequently in recent iOS versions, so you may have to
experiment a bit to achieve the effect you want.

[navbarproperites]: https://developer.apple.com/documentation/uikit/uinavigationbar

> **Note:** The `setBackgroundImage(_:for:)`, `tintColor` and
> `titleTextAttributes` members used below are what Apple now groups as the
> navigation bar's
> [legacy customizations](https://developer.apple.com/documentation/uikit/uinavigationbar-legacy-customizations).
> They still work, but in iOS 13 and later Apple recommends configuring a
> [`UINavigationBarAppearance`](https://developer.apple.com/documentation/uikit/uinavigationbarappearance)
> and assigning it to the bar's `standardAppearance`, `compactAppearance` and
> `scrollEdgeAppearance` properties. With the legacy accessors you must update
> the appearance for different bar configurations yourself. Apple's current
> [`UINavigationBar`](https://developer.apple.com/documentation/uikit/uinavigationbar)
> reference also describes navigation bars as transparent with Liquid Glass bar
> button items, and advises against adding a background or applying a tint
> color to the bar, since that may interfere with the Liquid Glass
> presentation. To color a button, set that `UIBarButtonItem`'s `tintColor`
> instead.

Continuing with our example from above we can customize our navigation
bar as follows.

```swift
class ViewController: UIViewController, UITableViewDataSource, UITableViewDelegate, NameControllerDelegate {
    ...

    override func viewDidLoad() {
        ...

        self.navigationItem.title = "Names"
        if let navigationBar = navigationController?.navigationBar {
            navigationBar.setBackgroundImage(UIImage(named: "codepath-logo"), for: .default)
            navigationBar.tintColor = UIColor(red: 1.0, green: 0.25, blue: 0.25, alpha: 0.8)

            let shadow = NSShadow()
            shadow.shadowColor = UIColor.gray.withAlphaComponent(0.5)
            shadow.shadowOffset = CGSize(width: 2, height: 2)
            shadow.shadowBlurRadius = 4
            navigationBar.titleTextAttributes = [
                .font: UIFont.boldSystemFont(ofSize: 22),
                .foregroundColor: UIColor(red: 0.5, green: 0.15, blue: 0.15, alpha: 0.8),
                .shadow: shadow
            ]
        }
    }
}
```

```objc
@implementation ViewController

- (void)viewDidLoad {
    ...

    self.navigationItem.title = @"Names";
    UINavigationBar *navigationBar = self.navigationController.navigationBar;
    [navigationBar setBackgroundImage:[UIImage imageNamed:@"codepath-logo"] forBarMetrics:UIBarMetricsDefault];
    navigationBar.tintColor = [UIColor colorWithRed:1.0 green:0.25 blue:0.25 alpha:0.8];
    
    NSShadow *shadow = [NSShadow new];
    shadow.shadowColor = [[UIColor grayColor] colorWithAlphaComponent:0.5];
    shadow.shadowOffset = CGSizeMake(2, 2);
    shadow.shadowBlurRadius = 4;
    navigationBar.titleTextAttributes = @{NSFontAttributeName : [UIFont boldSystemFontOfSize:22],
                                          NSForegroundColorAttributeName : [UIColor colorWithRed:0.5 green:0.15 blue:0.15 alpha:0.8],
                                          NSShadowAttributeName : shadow};

}

@end
```

<a href="https://imgur.com/AJjy8Nq"><img src="https://i.imgur.com/AJjy8Nq.gif" title="source: imgur.com" /></a>

### Title text and view of a navigation item

Notice that above we were able to set the navigation bar's title text by
setting `navigationItem.title` on our _view controller_'s navigation
item.  Since the navigation item is distinct per view controller, we can
set separate titles for each view controller.

In rare cases you may wish to replace a navigation item's entire
[`titleView`][titleview].  This is useful for example if you need
customized styling of the title text only for a specific view
controller.  Continuing with our previous example

```swift
class NameController: UIViewController {
    ...

    override func viewDidLoad() {
        navigationItem.rightBarButtonItem = UIBarButtonItem(title: "Save", style: .plain, target: self, action: #selector(NameController.saveButtonTapped))

        let titleLabel = UILabel()

        let shadow = NSShadow()
        shadow.shadowColor = UIColor.red.withAlphaComponent(0.5)
        shadow.shadowOffset = CGSize(width: 2, height: 2)
        shadow.shadowBlurRadius = 4

        let titleText = NSAttributedString(string: "Edit Name", attributes: [
            .font: UIFont.boldSystemFont(ofSize: 28),
            .foregroundColor: UIColor(red: 0.5, green: 0.25, blue: 0.15, alpha: 0.8),
            .shadow: shadow
            ])

        titleLabel.attributedText = titleText
        titleLabel.sizeToFit()
        navigationItem.titleView = titleLabel

        ...
    }

}
```
```objc
@implementation NameController

- (void)viewDidLoad {
    ...

    self.navigationItem.rightBarButtonItem = [[UIBarButtonItem alloc] initWithTitle:@"Save"
                                                                              style:UIBarButtonItemStylePlain
                                                                             target:self action:@selector(saveButtonTapped)];
    UILabel *titleLabel = [UILabel new];
    
    NSShadow *shadow = [NSShadow new];
    shadow.shadowColor = [[UIColor redColor] colorWithAlphaComponent:0.5];
    shadow.shadowOffset = CGSizeMake(2, 2);
    shadow.shadowBlurRadius = 4;
    
    NSAttributedString *titleText = [[NSAttributedString alloc] initWithString:@"Edit Name"
                                                                    attributes:@{NSFontAttributeName : [UIFont boldSystemFontOfSize:28],
                                                                                 NSForegroundColorAttributeName : [UIColor colorWithRed:0.5 green:0.25 blue:0.15 alpha:0.8],
                                                                                 NSShadowAttributeName : shadow}];
    
    titleLabel.attributedText = titleText;
    [titleLabel sizeToFit];
    self.navigationItem.titleView = titleLabel;

}

@end
```
<a href="https://imgur.com/BYV6p9s"><img src="https://i.imgur.com/BYV6p9s.gif" title="source: imgur.com" /></a>

[titleview]: https://developer.apple.com/documentation/uikit/uinavigationitem/titleview

### Setting bar button items for a navigation item
You can also configure the button(s) that appear to the
[left][leftbutton] and [right][rightbutton] of the title in a navigation
item by providing your own `UIBarButtonItem` or array of
`UIBarButtonItems`.  The [`UIBarButtonItem`][uibarbuttonitem] also has a
number of properties you can use to customize it.  Of particular note is
the fact that you can provide an arbitrary `UIView` as a custom view.

[leftbutton]: https://developer.apple.com/documentation/uikit/uinavigationitem/leftbarbuttonitems
[rightbutton]: https://developer.apple.com/documentation/uikit/uinavigationitem/rightbarbuttonitems
[uibarbuttonitem]: https://developer.apple.com/documentation/uikit/uibarbuttonitem

```swift
class NameController: UIViewController {
    ...

    override func viewDidLoad() {
        let saveButton = UIBarButtonItem(title: "Save", style: .plain, target: self, action: #selector(NameController.saveButtonTapped))

        let segmentedControl = UISegmentedControl(items: ["Foo", "Bar"])
        segmentedControl.sizeToFit()
        let segmentedButton = UIBarButtonItem(customView: segmentedControl)

        let dummyButton = UIBarButtonItem(title: "Dummy", style: .plain, target: nil, action: nil)

        navigationItem.rightBarButtonItems = [saveButton, segmentedButton]
        navigationItem.leftBarButtonItem = dummyButton
        ...
   }
   ...
}
```
```objc
@implementation NameController

- (void)viewDidLoad {
    ...
    UIBarButtonItem *saveButton = [[UIBarButtonItem alloc] initWithTitle:@"Save"
                                                                              style:UIBarButtonItemStylePlain
                                                                             target:self action:@selector(saveButtonTapped)];
    
    UISegmentedControl *segmentedControl = [[UISegmentedControl alloc] initWithItems:@[@"Foo", @"Bar"]];
    [segmentedControl sizeToFit];
    UIBarButtonItem *segmentedButton = [[UIBarButtonItem alloc] initWithCustomView:segmentedControl];
    
    UIBarButtonItem *dummyButton = [[UIBarButtonItem alloc] initWithTitle:@"Dummy" style:UIBarButtonItemStylePlain target:nil action:nil];
    
    self.navigationItem.rightBarButtonItems = @[saveButton, segmentedButton];
    self.navigationItem.leftBarButtonItem = dummyButton;
}

@end
```
<a href="https://imgur.com/FptSf6y"><img src="https://i.imgur.com/FptSf6yl.png" title="source: imgur.com" /></a>

#### The Back button
Notice that above when we set the top navigation item's
`leftBarButtonItem`, the "Back" button no longer appeared.  In order to
customize the back button we have the `leftBarButtonItem` and
`leftBarButtonItems` properties set to `nil` for top navigation item.
We must manipulate the navigation item that is _second from the top_ in
the stack.  This will generally be the navigation item associated with
the view controller that just pushed the current view controller on top
of the stack.

By default the navigation bar will use the second from top navigation
item's title text as the back button text for the top view controller.
We can customize this, for example, by having the back button say "Cancel"
instead.

```swift
class ViewController: UIViewController, UITableViewDataSource, UITableViewDelegate, NameControllerDelegate {
     ...
     override func viewDidLoad() {
        ...

        self.navigationItem.title = "Names"
        self.navigationItem.backBarButtonItem = UIBarButtonItem(title: "Cancel", style: .plain, target: nil, action: nil)
        ...
    }

    func tableView(_ tableView: UITableView, didSelectRowAt indexPath: IndexPath) {
        let nameVC = NameController()
        nameVC.fullName = names[indexPath.row]
        nameVC.delegate = self

        selectedIndexPath = indexPath
        tableView.deselectRow(at: indexPath, animated: true)
        self.navigationController?.pushViewController(nameVC, animated: true)

    }
    ...
}
```
```objc
@implementation ViewController

- (void)viewDidLoad {
    ...
    self.navigationItem.backBarButtonItem = [[UIBarButtonItem alloc] initWithTitle:@"Cancel" style:UIBarButtonItemStylePlain target:nil action:nil];
}

@end
```
<a href="https://imgur.com/W4XwDwF"><img src="https://i.imgur.com/W4XwDwF.gif" title="source: imgur.com" /></a>

<!-- TODO: ## Example: implementing a search bar in the navigation bar -->
