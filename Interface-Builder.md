## Overview

Interface Builder (IB) is a WYSIWYG editor for building user interfaces. You add GUI components-- such as buttons, labels, and images-- through a drag-and-drop interface. You then "wire" these controls to your view controller's source code. The editor creates a file you can load at runtime to recreate the GUI you've designed.

IB is immensely useful when working with [[Auto Layout|Auto Layout]]. It can immediately validate layouts, and warn you if a view has ambiguous constraints. This avoids some trial-and-error when working programmatically.

IB can create two types of files: `.xib` and `.storyboard`.

### Xib

Xibs store sets of views and objects. To load the content of a xib:

```swift
let cameraControlViews = UINib(nibName: "CameraControls", bundle: nil).instantiate(withOwner: self, options: nil)
guard let myFirstView = cameraControlViews.first as? UIView else {
  fatalError("CameraControls.xib did not contain a UIView at the top level")
}
```

"nib" is not a typo. IB files used to end in `.nib`.

### Storyboard

*Storyboards* are a newer technology than xibs. Storyboards focus on entire screens and user flows. You may be able to do similar things with a `xib` (with some heavy lifting), but since storyboards understand how view controllers and navigation fit together, they have more features.

For instance, creating a settings screen programmatically results in a lot of boilerplate. You write a long `switch` statement to track each row in your list, and coordinate with cell dequeuing to show the right row. Storyboards have a "Static Cells" feature, cutting this work down to minutes.

To load the view controller in your storyboard:

```swift
guard let settings = UIStoryboard(name: "Settings", bundle: nil).instantiateInitialViewController() as? UITableViewController else {
  fatalError("Settings.storyboard's initial view controller is not a UITableViewController")
}
```

## Concepts

### Outlets

In your objects, you mark certain properties as *outlets*. They're placeholders. When you load a xib/storyboard, they will be filled in with objects you've wired up in the xib/storyboard.

To setup an outlet, prefix a property with `@IBOutlet`. It will then be available in the editor.

```swift
@IBOutlet weak var avatarView: UIImageView!
```

The property is marked as an implicitly unwrapped optional because the value may be `nil` until you've loaded up the xib/storyboard.

While the "IB" in `IBOutlet` stands for Interface Builder, you will see it in Storyboards, since it serves the same purpose.

<img src="https://i.imgur.com/MKFzvh8.gif" width="678" height="340" />

Read more: [Outlet (Cocoa Application Competencies for iOS, archived)](https://developer.apple.com/library/archive/documentation/General/Conceptual/Devpedia-CocoaApp/Outlet.html)

### Actions

You can mark methods in your code as *actions*. You can then wire controls in your xib/storyboard to trigger them.

```swift
@IBAction func tappedNext(_ sender: Any) {
  NSLog("Tapped next")
}
```

Like `IBOutlet`, you will see `IBAction` in Storyboards.

More: [Target-Action (Cocoa Application Competencies for iOS, archived)](https://developer.apple.com/library/archive/documentation/General/Conceptual/Devpedia-CocoaApp/TargetAction.html)

### File's Owner

xibs contain a placeholder object called the *File's Owner.* When your xib is loaded, it will be filled with the owner you specified in `instantiate(withOwner:options:)`. This object is the "hook" for connecting objects in the xib to the rest of your application.

### awakeFromNib

If you need to perform additional setup after your view is loaded from a file, don't do it in your initializer; there is no guarantee all views in your file have been instanced, yet. Instead, implement [`awakeFromNib()`](https://developer.apple.com/documentation/objectivec/nsobject-swift.class/awakefromnib()) in the class of an object inside the xib (for example, your custom view) — it is called only after every object in the file has been loaded and all outlet and action connections are established. Note that on iOS, the nib-loading code calls `awakeFromNib()` only on the objects it instantiated from the file; it is never called on the File's Owner or other placeholder objects.

### Scenes and Segues

Each screen in a storyboard is known as a *scene*. A storyboard will often contain multiple scenes, covering a user flow. For instance, you may have a `Signup.storyboard`, which covers four screens that make up your signup flow.

You move from one screen to another through a *segue*. You can wire them in your storyboard, or you can call `performSegue(withIdentifier:sender:)`.

```swift
func userDidTapOnNextButton(_ sender: Any) {
  performSegue(withIdentifier: "NameOfSegue", sender: self)
}
```

More: [Customizing the behavior of segue-based presentations](https://developer.apple.com/documentation/uikit/customizing-the-behavior-of-segue-based-presentations) and [Using Segues (View Controller Programming Guide, archived)](https://developer.apple.com/library/archive/featuredarticles/ViewControllerPGforiPhoneOS/UsingSegues.html)

## Disadvantages

As with any productivity tool, IB has tradeoffs.

As they emit a large XML file, it can be difficult for a large team to work on a single file. Even if you avoid merge conflicts, you can't visually inspect a diff to see changes.

Localization can be difficult. You'll probably have to write import/export glue code to work with your existing localization system.

One criticism of Storyboards is that a single `.storyboard` file can sprawl out to include dozens of screens, making editing unwieldy. As with code, you expect to refactor your storyboards, splitting them into smaller files that cover specific user stories, such as a single "Login" flow.

Even if you reduce a Storyboard down to a single screen, complex screens may push you to a point where you spend too much time wrestling with tools. Sometimes it's clearer to express intention through code.

Interface Builder and Storyboards are analogous to an agile web framework like Ruby on Rails. They simplify extremely common design patterns, but they are not a panacea. Every website having to scale finds itself removing the productivity "magic" of agile frameworks.

## Troubleshooting

If you rename an outlet in your source code, you must update your xib/storyboard. It is pointing at the old name, and it will fail to load if it isn't available. Delete the connection, and reconnect it.

## References

* [Xcode documentation](https://developer.apple.com/documentation/xcode)
* [Storyboard (Cocoa Application Competencies for iOS, archived)](https://developer.apple.com/library/archive/documentation/General/Conceptual/Devpedia-CocoaApp/Storyboard.html)
